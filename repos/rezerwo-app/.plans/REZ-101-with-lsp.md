# REZ-101: Tygodniowa liczba rezerwacji sal (plan zweryfikowany przez LSP)

Status: szkic zweryfikowany z kodem. Reguła tygodnia bez zmian. Sprzeczności S1–S4 nadal czekają na decyzję.
Podstawa: `.plans/REZ-101.md` i `.plans/REZ-101-changes.md`, porównane z kodem w `api/` oraz z wynikami `csharp-definition` (Docker, `csharp-ls`).

## Wyniki weryfikacji symboli C#

| Symbol | Co zakładał plan | Wynik `csharp-definition` / kod | Wniosek |
|---|---|---|---|
| `FinanceWeek.LocalDay` | „najpewniej” lokalna data (`DateOnly`) | `public static DateOnly LocalDay(DateTimeOffset instant, TimeZoneInfo zone)` | Potwierdzone. Metoda zwraca **samą datę**, bez godziny. Nie wystarcza, żeby rozpoznać „poniedziałek przed 06:00” (patrz krok 3). |
| `FinanceWeek.FollowingMidnightUtc` | używane w `Availability` | `public static DateTimeOffset FollowingMidnightUtc(DateOnly day, TimeZoneInfo zone)` | Zwraca północ, czyli granicę 00:00. Nie nadaje się do tygodnia od 06:00. Nie używać w REZ-101. |
| `FinanceWeek.Bounds` | plan go nie wymienia | Na liście metod klasy jest `Bounds(DateOnly date, TimeZoneInfo zone)`. Wywołanie z kodu API i testów nie daje się rozwiązać: LSP nie znalazł definicji (próba w tymczasowym pliku, potem usuniętym). | Typ zwracany i semantyka (doba? tydzień od 00:00?) są nieznane, a metoda jest prawdopodobnie niepubliczna. Nie używać. Granice liczyć samodzielnie. |
| Biblioteka `Rezerwo.Finance.Weeks` | — | Skompilowany plik `api/lib/Rezerwo.Finance.Weeks.dll` (`<Reference>` w `Rezerwo.Api.csproj`), bez źródeł w repo | Sygnatury znamy tylko z LSP (dekompilacja). |
| `FakeTimeProvider.AdjustTime` | `Clock.AdjustTime` cofa zegar | `public void AdjustTime(DateTimeOffset value)` | Potwierdzone. Dokumentacja Microsoft Learn: `SetUtcNow` rzuca `ArgumentOutOfRangeException` przy cofaniu czasu, `AdjustTime` nie. Cofnięcie z 2026-12-01T09:00Z na 2026-11-30T05:30Z wymaga `AdjustTime`. |
| `ApiFactory.Clock` | stały zegar testu | `public FakeTimeProvider Clock { get; } = new(DateTimeOffset.Parse("2026-12-01T09:00:00Z"))`, rejestrowany jako singleton `TimeProvider` | Potwierdzone. |
| `TimeProvider` w API | wstrzyknąć do kontrolera | `Program.cs:10` rejestruje `TimeProvider.System` jako singleton | Można dodać do konstruktora głównego: `RoomsController(Db db, TimeProvider time)`. |
| `Room` | rozszerzyć typ odpowiedzi | `RoomModels.cs:3`. Jedyne użycie to `RoomsController.List` (`AdminRoomsController` zwraca typy anonimowe, `OfficesController` zwraca `Office`). | Dodanie pola do `Room` zmienia tylko `GET /rooms`. Wymaganie „tylko `GET /rooms` zwraca nowe pole” jest spełnione bez nowego typu. |
| `RoomRow` | rozszerzyć o strefę biura | `file sealed record RoomRow` w `RoomsController.cs:78`. Dziś bez `time_zone`. | Dodać `time_zone` i złączenie z `offices` w SQL `List`. |
| `Db.Open()` | wstawianie danych testowych do SQLite | `public SqliteConnection Open()`, `Db` jest publicznym singletonem | W teście: `app.Services.GetRequiredService<Db>().Open()`. |

## Inne ustalenia z kodu

- Format czasu w bazie. `starts_at_utc` to `TEXT`. Seed (`SqliteExtensions.InsertBooking`) i `BookingService` zapisują go przez parametr `DateTime` (Kind `Utc`). Zapytania porównują tekst (`starts_at_utc < @end`) z parametrem `DateTime`. Rezerwacje testowe trzeba wstawiać **tak samo**, parametrem `DateTime` z `DateTimeKind.Utc`, nie literałem ISO `"2026-11-30T05:00:00Z"`. Inny zapis tekstowy psuje porównanie leksykalne na granicach.
- Seed zależy od chwili startu hosta, nie od domyślnej daty. `Program.cs:34` wywołuje `db.SeedAsync(TimeProvider)` przy starcie hosta, czyli przy pierwszym `CreateClient()`. Jeśli test wywoła `Clock.AdjustTime` przed `CreateClient()`, seed powstanie dla 2026-11-30T05:30Z. Oryginalny plan zakładał zawsze 2026-12-01T09:00Z. Kolejność w teście: najpierw `CreateClient()`, potem `Clock.AdjustTime(...)`.
- Seed przy 2026-12-01T09:00Z:
  - 20 nadchodzących potwierdzonych rezerwacji w dniach 2–6.12, o 09/11/13/15 UTC, w salach 1–5 (`i % 5 + 1`). To po 4 na salę i wszystkie mieszczą się w tygodniu Warszawy [2026-11-30T05:00Z, 2026-12-07T05:00Z).
  - Historyczne rezerwacje z 1–14.11 (sale 1–4) i rezerwacje nieaktywnej sali 6 z 17–20.11 leżą poza oboma tygodniami.
  - Sale lizbońskie (7 Tejo, 8 Douro, 9 Sado) nie mają rezerwacji z seeda.
  - Wniosek: test usuwa rezerwacje sal, które sprawdza, albo oczekuje dla sal 1–5 o 4 więcej.
- Sala 6 (Bzura) jest nieaktywna. `List` filtruje `is_active=1`, więc nie pojawi się na liście. Bez zmian.
- Nazwy pól JSON. `Room` używa nazw w snake_case. Domyślna polityka camelCase w ASP.NET zmienia tylko pierwszą literę, więc `weekly_booking_count` (albo `bookings_in_week`) przejdzie bez zmian. Nie ma własnej konfiguracji `JsonOptions`.
- Strefy `Europe/Warsaw` i `Europe/Lisbon` są w seedzie (`offices.time_zone`). Kod już je rozwiązuje przez `TimeZoneInfo.FindSystemTimeZoneById` (`Availability`).

## Zakres

Zwracaj `weekly_booking_count` (nazwa sporna, S2) jako liczbę całkowitą dla każdej sali z `GET /rooms`, w rozszerzonym typie `Room`.
Zachowaj aktywne sale bez pasujących rezerwacji z wynikiem 0. Zachowaj filtr `officeId` i filtr `equipment` (bez rozróżniania wielkości liter, `StringComparer.OrdinalIgnoreCase`).
Nie zmieniaj tras administracyjnych, `availability`, `offices` ani innych. UI, wykresy i eksport są poza zakresem.

## Reguła tygodnia (bez zmian)

Źródło: OpenWiki, wiki `workshop`, `openwiki/week-policy.md`, sekcja `finance-week`.

- Od poniedziałku 06:00 czasu lokalnego biura (włącznie) do następnego poniedziałku 06:00 (wyłącznie).
- Strefa biura: `offices.time_zone`.
- Liczymy potwierdzone rezerwacje (`status='confirmed'`) według `starts_at_utc`. Rezerwacja zaczęta przed początkiem tygodnia nie jest liczona.
- Granice wyznaczaj w czasie lokalnym i każdą osobno przeliczaj na UTC. Nie dodawaj 7 × 24 h.

## Sprzeczności do rozstrzygnięcia (zweryfikowane, bez zmian merytorycznych)

- S1. Początek tygodnia 06:00 czy 00:00. Potwierdzone: `rezerwo-reports/definicje.md` („Week”, „Bookings in a week”) i `raport_tygodniowy.py` (`_week_bounds`, `time.min`) liczą od 00:00. Plan zostaje przy OpenWiki zgodnie z `AGENTS.md` („Week policy”). `FinanceWeek.FollowingMidnightUtc` też liczy od północy, więc również nie pasuje do reguły 06:00.
- S2. Nazwa pola. Potwierdzone: `definicje.md` („Field name in other systems”) wymaga `bookings_in_week`, a raport JSON zwraca ten klucz. Do decyzji.
- S3. Widoczność. Potwierdzone: `REZ-100.md`, reguła 9, mówi, że liczniki widzi tylko office manager biura sali i administrator, także przez API. `GET /rooms` nie ma dziś autoryzacji per rola, a `HttpSmokeTests` i e2e wołają je jako użytkownik 1 (`employee`). Do decyzji.
- S4. Kontrakt e2e. Potwierdzone: `rezerwo-e2e/tests/api-rooms.spec.ts` sprawdza dokładnie 7 kluczy. Nowe pole złamie test. Do decyzji.

## Kroki implementacji (poprawione)

1. `RoomsController`: zmień konstruktor na `RoomsController(Db db, TimeProvider time)`. Pobierz `var now = time.GetUtcNow();`.
2. SQL w `List`: dołącz `offices` (`JOIN offices o ON o.id = r.office_id`) i dodaj `o.time_zone` do `RoomRow`. Kwalifikuj kolumny aliasem, bo `id` i `name` są w obu tabelach. Zachowaj warunki `@officeId IS NULL OR r.office_id=@officeId` i `r.is_active=1`.
3. Dla każdej różnej strefy (w praktyce każdego biura) wyznacz granice:
   - `var local = TimeZoneInfo.ConvertTime(now, zone).DateTime;`. Potrzebna jest data **i godzina**. `FinanceWeek.LocalDay` zwraca tylko `DateOnly`, więc sam nie wystarczy.
   - Przesuń o 6 h wstecz i weź poniedziałek tej daty: `var d = DateOnly.FromDateTime(local.AddHours(-6)); var monday = d.AddDays(-(((int)d.DayOfWeek + 6) % 7));`. To samo załatwia przypadek „poniedziałek przed 06:00 należy do poprzedniego tygodnia”.
   - `startLocal = monday.ToDateTime(new TimeOnly(6, 0))`, `endLocal = monday.AddDays(7).ToDateTime(new TimeOnly(6, 0))` (Kind `Unspecified`).
   - `TimeZoneInfo.ConvertTimeToUtc(startLocal, zone)` i osobno dla `endLocal`. W strefach europejskich poniedziałek 06:00 nie wypada w luce ani na nakładce zmiany czasu (zmiany są w niedzielę), więc konwersja jest jednoznaczna.
   - Nie używaj `FinanceWeek.FollowingMidnightUtc` (00:00) ani `FinanceWeek.Bounds` (nierozwiązywalne, semantyka nieznana).
   - Logikę granic warto wydzielić do statycznej, czystej metody, np. `OfficeWeek.Bounds(DateTimeOffset now, TimeZoneInfo zone)` w `Rooms/`. Wtedy da się ją przetestować jednostkowo, tak jak `OccupancyWindowTests`.
4. Zlicz rezerwacje jednym zapytaniem dla widocznych sal, np. `SELECT room_id, COUNT(*) FROM bookings WHERE status='confirmed' AND room_id IN @ids AND starts_at_utc >= @start AND starts_at_utc < @end GROUP BY room_id`, osobno dla każdego biura. Albo jednym zapytaniem z warunkami per biuro. Granice przekaż jako `DateTime` z `DateTimeKind.Utc` (`.UtcDateTime`), tak jak w `Availability` i `BookingService`.
5. Sale bez wyniku w słowniku liczników dostają 0 (`counts.GetValueOrDefault(id)`).
6. Dodaj `int weekly_booking_count` jako ostatni parametr `Room` i zmapuj go w `List`. Filtr `equipment` zostaje w pamięci jak dziś.

## Testy i kryteria akceptacji (poprawione)

Plik: `api/tests/Rezerwo.Api.Tests/WeeklyRoomCountTests.cs` (NUnit, `ApiFactory`, odpowiedź czytana jako `JsonElement`, bez nowego typu C#).

Przygotowanie każdego testu:
1. `using var app = new ApiFactory(); using var client = app.CreateClient();`. Seed powstaje teraz, przy 2026-12-01T09:00Z.
2. `app.Clock.AdjustTime(DateTimeOffset.Parse("2026-11-30T05:30:00Z"));`. Musi być `AdjustTime`, nie `SetUtcNow`, bo to cofnięcie czasu.
3. Przez `app.Services.GetRequiredService<Db>().Open()` usuń rezerwacje sal objętych asercjami (albo uwzględnij +4 dla sal 1–5). Wstaw rezerwacje testowe parametrami `DateTime` (`DateTimeKind.Utc`), z poprawnymi `organizer_id`, `cost_center_id` i `created_at_utc` (kolumny `NOT NULL`).
4. Nagłówek `X-User-Id` ustaw zgodnie z decyzją S3. Bez decyzji użyj `1`, jak w istniejących testach.

Oczekiwane granice dla 2026-11-30T05:30Z:
- Warszawa (UTC+1, poniedziałek 06:30 lokalnie): [2026-11-30T05:00Z, 2026-12-07T05:00Z).
- Lizbona (UTC+0, poniedziałek 05:30 lokalnie, czyli jeszcze poprzedni tydzień): [2026-11-23T06:00Z, 2026-11-30T06:00Z).

Przypadki:
- Granice. Warszawa: start 2026-11-30T05:00Z jest liczony, 2026-12-07T05:00Z nie. Lizbona: 2026-11-23T06:00Z jest liczony, 2026-11-30T06:00Z nie. Te godziny łamią złotą regułę 3, więc wstawiaj je bezpośrednio do SQLite, nie przez API.
- Rezerwacja zaczęta przed początkiem tygodnia i trwająca w nim (np. Warszawa 2026-11-30T04:30Z–06:00Z) nie jest liczona.
- Rezerwacja `cancelled` w tygodniu nie jest liczona.
- Aktywna sala bez rezerwacji (np. 9 Sado) jest na liście z `0`. Nieaktywna sala 6 nie jest na liście.
- `?officeId=2` zwraca tylko sale 7–9 z licznikami Lizbony. `?equipment=TABLICA` zwraca sale z tablicą (1, 2, 3, 8) z poprawnymi licznikami.
- Asercje na dokładnych `id` sal i licznikach.
- Kontrakt: `GET /rooms/{id}/availability` i `GET /offices` nie zawierają nowego pola.
- Opcjonalnie test jednostkowy czystej metody granic: poniedziałek 05:59 lokalnie należy do poprzedniego tygodnia, 06:00 do bieżącego, a tydzień obejmujący zmianę czasu (np. 2026-03-23 lub 2026-10-19 w Warszawie) ma 167 lub 169 h.

Weryfikacja: `./check.sh api` z katalogu `repos/rezerwo-app`.

## Lista zmian w plikach (poprawiona)

- `api/src/Rezerwo.Api/Rooms/RoomsController.cs`: `TimeProvider` w konstruktorze, `JOIN offices` i `time_zone` w `RoomRow`, wyliczenie granic, zapytanie o liczniki, mapowanie na `Room`. `Availability` bez zmian.
- `api/src/Rezerwo.Api/Rooms/RoomModels.cs`: `Room` dostaje `int weekly_booking_count` (nazwa wg S2). `Office` i `RoomRequest` bez zmian.
- (Opcjonalnie) `api/src/Rezerwo.Api/Rooms/OfficeWeek.cs`: czysta funkcja granic tygodnia.
- `api/tests/Rezerwo.Api.Tests/WeeklyRoomCountTests.cs`: testy HTTP jak wyżej (i ewentualnie jednostkowe granic).
- Do decyzji (S4): `../rezerwo-e2e/tests/api-rooms.spec.ts`. Poza `rezerwo-app`.

## Poprawki względem oryginalnego planu

1. `LocalDay` zwraca tylko `DateOnly`. Krok 2 oryginału („lokalna data i godzina” przez `LocalDay`) jest nieprecyzyjny. Do rozpoznania 06:00 potrzebny jest `TimeZoneInfo.ConvertTime`.
2. Nie używać `FollowingMidnightUtc` ani `Bounds` z `Rezerwo.Finance.Weeks`. Pierwsza liczy od północy, druga nie daje się rozwiązać z kodu aplikacji.
3. Seed zależy od kolejności `CreateClient()` / `AdjustTime`. Oryginał zakładał zawsze 2026-12-01T09:00Z. Ustalono kolejność i wpływ seeda (sale 1–5: +4, Lizbona: 0).
4. Cofanie zegara musi iść przez `AdjustTime` (`SetUtcNow` rzuca wyjątek).
5. Rezerwacje testowe wstawiaj parametrami `DateTime` (Utc), żeby format tekstu w SQLite był zgodny z seedem i z porównaniami.
6. `JOIN offices` wymaga aliasów kolumn (`id`, `name` w obu tabelach).
7. Potwierdzono, że `Room` jest używany tylko przez `GET /rooms`, więc zmiana nie wycieka do innych tras.
