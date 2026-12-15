# REZ-101: analiza wpływu (jeden wątek, bez podagentów)

Podstawa: `.plans/REZ-101-with-lsp.md` (oraz `REZ-101.md`, `REZ-101-changes.md`), ticket `tickets/REZ-101.md`, epik `tickets/REZ-100.md`.
Kod przejrzany ręcznie w `rezerwo-app` (api, web), `rezerwo-e2e`, `rezerwo-reports` oraz `.github/workflows/rooms-ci.yml`.
Nie uruchamiałem testów ani LSP. Sygnatury z `Rezerwo.Finance.Weeks` przyjmuję za planem z LSP.
Nie czytałem `REZ-101-impact.md` ani `impact-parallel.md`, żeby ta analiza była niezależna.

## Podsumowanie

- Zmiana kodu jest lokalna: `RoomsController.List` + rekord `Room`. Rekord `Room` ma tylko jednego producenta (`GET /rooms`). Poza `rezerwo-app` nic nie kompiluje się względem tego typu.
- Zmiana kontraktu `GET /rooms` łamie jeden test: `rezerwo-e2e/tests/api-rooms.spec.ts` (S4). **Rooms CI tego nie wykryje**, bo projekt `api` w Playwright działa tylko z `REZERWO_API_URL`, a workflow tej zmiennej nie ustawia.
- **Rooms CI nie uruchamia testów .NET ani pytest.** Nowe `WeeklyRoomCountTests` będą działać tylko lokalnie przez `./check.sh api`. Zielony status na karcie Checks nie potwierdza REZ-101.
- `rezerwo-reports` nie wymaga zmian w kodzie, ale jest zależnością *semantyczną* (definicja tygodnia, nazwa pola). Rozbieżność S1 jest większa, niż zakłada plan: nie tylko przy rezerwacjach 00:00–06:00, ale co tydzień w poniedziałek 00:00–06:00 czasu biura dla **wszystkich** sal (szczegóły w sekcji 3.2).
- W kodzie są już trzy inne definicje „tygodnia”. Jedna z nich (`OccupancyWindow.ForOffice`) to gotowa implementacja tygodnia od 00:00 z testem. Plan jej nie wymienia. Pułapka przy implementacji reguły 06:00.

## 1. Mapa zależności

```
OpenWiki week-policy#finance-week (06:00) ──► reguła w planie
rezerwo-reports/definicje.md (00:00, bookings_in_week) ──► S1, S2, przyszła zgodność z raportem (REZ-100, Story 1)

offices.time_zone ─┐
rooms (is_active) ─┼─► RoomsController.List ──► Room (RoomModels.cs) ──► GET /rooms (JSON)
bookings (status,  │        ▲                                              │
  starts_at_utc) ──┘        │ TimeProvider (Program.cs / ApiFactory.Clock) │
                                                                           ├─► web/packages/api-client mapRoom → admin i booking (pole ignorowane)
                                                                           ├─► rezerwo-e2e/tests/api-rooms.spec.ts (dokładny zestaw kluczy) ✗
                                                                           └─► api/tests HttpSmokeTests (tylko status 200 i pole name) ✓
```

### 1.1 `rezerwo-app/api`

| Element | Rola w REZ-101 | Wpływ |
|---|---|---|
| `src/Rezerwo.Api/Rooms/RoomsController.cs` (`List`, `RoomRow`) | miejsce zmiany | Konstruktor `(Db db)` → `(Db db, TimeProvider time)`. SQL z `JOIN offices`, kolumny z aliasami. `file sealed record RoomRow` dostaje `time_zone`. `Availability` w tym samym kontrolerze używa `db` i `FinanceWeek`, nie zmieniamy go. |
| `src/Rezerwo.Api/Rooms/RoomModels.cs` (`Room`) | kontrakt | Nowy parametr pozycyjny. Jedyny konstruktor `Room` to `RoomsController.List:35`. `Office` i `RoomRequest` bez zmian. |
| `Program.cs:10` | DI | `TimeProvider.System` jest już singletonem. Wstrzyknięcie nie wymaga zmian w `Program.cs`. |
| `Infrastructure/SqliteExtensions.cs` (seed) | dane testowe | Seed bierze `now` z `TimeProvider` przy starcie hosta. Przy zegarze testowym 2026-12-01T09:00Z daje 4 nadchodzące rezerwacje na sale 1–5 (2–6.12), 0 dla sal 7–9. Plan to uwzględnia. |
| `Infrastructure/Db.cs` | format czasu | Parametry `DateTime` (Utc) są zapisywane jako TEXT, a porównania w SQL są leksykalne. Granice muszą iść jako `.UtcDateTime`, jak w `Availability` i `BookingService`. |
| `db/migrations/001_init.up.sql` | wydajność | Indeks `ix_bookings_room_time(room_id, starts_at_utc, ends_at_utc)` pokrywa zapytanie `room_id IN … AND starts_at_utc >= … AND < …`. **Nie trzeba migracji.** |
| `Rooms/OccupancyWindow.cs` + `OccupancyWindowTests` | **konkurencyjna definicja tygodnia** | `ForOffice(now, zone)` liczy tydzień od poniedziałku **00:00** lokalnie, z osobną konwersją granic. Nie ma użyć w kodzie produkcyjnym, jest tylko test. Pasuje do `definicje.md`, nie do OpenWiki. Przy regule 06:00 **nie używać ani nie „poprawiać”** (zmiana złamie `OccupancyWindowTests`). Jeśli S1 rozstrzygnie się na 00:00, to gotowy i przetestowany kandydat do użycia. |
| `Maintenance/OccupancyCacheKey.cs` | martwy kod | Klucz cache tygodnia (epoka 2025-01-06, poniedziałek 00:00). Nie ma użyć. Przypomina, że wymaganie 4 z REZ-100 (stan nie starszy niż minuta) wyklucza cache tygodniowy. Liczyć przy każdym żądaniu. |
| `Billing/BookingExportKey.cs` | inna definicja | Tydzień ISO (`ISOWeek`). Nie dotyczy REZ-101. Nie używać jako wzorca. |
| `lib/Rezerwo.Finance.Weeks.dll` (`FinanceWeek`) | biblioteka bez źródeł | `LocalDay` → `DateOnly`, `FollowingMidnightUtc` → północ, `Bounds` nierozwiązywalne. Zgodnie z planem nie używać w REZ-101. |
| `Rooms/AdminRoomsController.cs` | sąsiad | Zwraca typy anonimowe. Zmiana `Room` go nie dotyczy. Nowa sala utworzona przez `POST /admin/rooms` ma pojawić się w `GET /rooms` z licznikiem 0 (dobry przypadek testowy). |
| `Infrastructure/DevAuth/*` | autoryzacja (S3) | `RoomsController` **nie ma** `[Authorize]`, a `AddAuthorization()` nie ustawia `FallbackPolicy`. `GET /rooms` odpowiada 200 także **bez** nagłówka `X-User-Id`. Plan pisze „dla każdego zalogowanego użytkownika”, a w praktyce trasa jest anonimowa. To ważne dla S3. |

### 1.2 `rezerwo-app/web`

| Element | Wpływ |
|---|---|
| `packages/api-client/src/index.ts` (`ApiRoom`, `mapRoom`) | `mapRoom` buduje obiekt z wybranych pól i odrzuca resztę. Nowe pole nie psuje typów ani widoków. Brak zmian w REZ-101 (UI poza zakresem). |
| `packages/api-client/src/index.test.ts` | Mock odpowiedzi `/rooms` nie zawiera nowego pola, a asercja `toEqual` dotyczy wyniku `mapRoom`. Test przejdzie bez zmian. |
| `apps/admin`, `apps/booking` | Bez zmian. Klient domyślnie wysyła `X-User-Id: 1` (`employee`). Jeśli S3 ukryje pole przed pracownikiem, przyszłe zadanie UI (panel managera) będzie potrzebować użytkownika 7/8/9. |

Uwaga: w warstwie web nie diagnozuję usterek (zgodnie z `AGENTS.md`, nie przed W5).

### 1.3 `rezerwo-e2e`

| Element | Wpływ |
|---|---|
| `tests/api-rooms.spec.ts` | **Łamie się** (S4): `Object.keys(room).sort()` musi równać się dokładnie 7 kluczom. Wymaga dopisania nowego klucza (nazwa wg S2). Jeśli S3 = pole ukryte dla pracownika, test z `X-User-Id: 1` **nie zmienia się**. Wtedy trzeba dodać drugi przypadek z managerem lub adminem. |
| `playwright.config.ts` | Projekt `api` istnieje tylko przy `REZERWO_API_URL`. W Rooms CI zmienna nie jest ustawiona, a API nie jest uruchamiane. Złamanie S4 widać tylko lokalnie. |
| `tests/admin-rooms.spec.ts`, `tests/booking.spec.ts` | Działają na danych przykładowych (`sampleRooms`). Brak wpływu. |
| `tests/fixtures/occupancy-response.ts` | **Osierocony fixture** (żaden test go nie importuje) z `bookings_in_week` i granicą o **północy**: przy `occupancyAt = 2026-12-13T23:00Z` (pon. 00:00 Warszawa) oczekuje `bookings_in_week: 1`. Przy regule 06:00 ta chwila to jeszcze tydzień 7–14.12 i obie rezerwacje (23:59:59 i 00:00) byłyby liczone, czyli wynik 2. Nie używać jako wzorca bez rozstrzygnięcia S1. |
| `tests/fixtures/admin-kpi.json`, `finance-csv.ts`, `dashboard-calendar.ts`, `support/booking-summary.ts` | Osierocone. Inne definicje tygodnia (ISO `P53`, poniedziałek 00:00 w UTC). Brak wpływu. Ryzyko pomyłki przy pisaniu nowych testów. |
| `AGENTS.md` | „Do not implement domain changes in this repository”. Zmiana w e2e ogranicza się do kontraktu. Leży poza `rezerwo-app`, więc wymaga decyzji S4. |

### 1.4 `rezerwo-reports`

| Element | Wpływ |
|---|---|
| `definicje.md` | Źródło S1 (tydzień od 00:00) i S2 (`bookings_in_week`). Wymaga, żeby „inne systemy” dawały te same wyniki. REZ-100 Story 1 zapowiada zgodność licznika z raportem jako *późniejsze* zadanie. |
| `raport_tygodniowy.py` (`_week_bounds`, `rows_for_report`) | Te same filtry co plan: `status='confirmed'`, `is_active=1`, `starts_at_utc`, strefa biura, sale z 0. Różni się tylko początkiem tygodnia (00:00 vs 06:00). Brak zmian w REZ-101. |
| `tests/test_raport.py` | Testy **utrwalają regułę 00:00**: `test_report_shows_new_week_at_0030_on_monday_office_time` i `test_boundary_and_dst_week_end_are_local_boundaries`. Jeśli S1 przyjmie 06:00 dla całej organizacji, te testy i `definicje.md` trzeba zmienić w osobnym zadaniu w `rezerwo-reports`. |
| `sql/*.sql`, `exports/*` | Kolejne definicje okresów (`%W`, `date_trunc('week')`, epoka 7-dniowa, okno kroczące). Nie czytają API. Brak wpływu. |

## 2. Miejsca wymagające zmian

### W zakresie REZ-101 (`rezerwo-app`)

1. `api/src/Rezerwo.Api/Rooms/RoomsController.cs`: `TimeProvider`, `JOIN offices`, `time_zone` w `RoomRow`, granice per strefa, jedno zapytanie `GROUP BY room_id`, `GetValueOrDefault(id)` → 0.
2. `api/src/Rezerwo.Api/Rooms/RoomModels.cs`: nowe pole w `Room` (nazwa wg S2).
3. (Zalecane, nie opcjonalne) nowa czysta funkcja granic, np. `Rooms/OfficeWeek.cs`. Testy DST i 05:59/06:00 są tanie tylko jednostkowo (patrz 4.1). Nazwa nie może kolidować z `OccupancyWindow`.
4. `api/tests/Rezerwo.Api.Tests/WeeklyRoomCountTests.cs`: testy HTTP i jednostkowe.

### Zależne od decyzji

| Decyzja | Jeśli… | To zmiana w |
|---|---|---|
| S2 nazwa pola | `bookings_in_week` | tylko nazwa w `Room` i w testach. Zgodne z `definicje.md` i z osieroconym fixture'em e2e. |
| S3 widoczność | pole tylko dla managera biura sali i admina | `RoomsController.List` musi czytać `User` (rola, claim `office_id`) i obsłużyć żądanie anonimowe. Kształt odpowiedzi zależy wtedy od roli (pole `null`/pominięte albo osobny typ). Trzeba osobnych testów dla 1 (employee), 7 (manager WAW), 8 (manager LIS), 9 (admin) i braku nagłówka. Zmienia też S4. |
| S4 kontrakt e2e | aktualizacja w REZ-101 | `rezerwo-e2e/tests/api-rooms.spec.ts`: dopisać klucz. Przy S3 dodać przypadek dla managera. |
| S1 tydzień | 00:00 (raport) | Reguła w planie się zmienia. Można użyć `OccupancyWindow.ForOffice`. Testy granic przesuwają się o 6 h. |
| S1 tydzień | 06:00 (OpenWiki) i zgodność z raportem wymagana | Osobne zadanie w `rezerwo-reports` (`_week_bounds`, `definicje.md`, `test_raport.py`). |

### Bez zmian (potwierdzone)

`Program.cs`, migracje, `Availability`, `AdminRoomsController`, `OfficesController`, `web/**`, `rezerwo-e2e` poza `api-rooms.spec.ts`, cały `rezerwo-reports`.

## 3. Ryzyka i nieścisłości w planie

### 3.1 CI nie sprawdza zmiany

`.github/workflows/rooms-ci.yml` ma dwa joby: `Unit` (vitest w `web`) i `E2E` (Playwright bez `REZERWO_API_URL`). Nie ma `dotnet test` ani `pytest`. Wniosek:
- testy `WeeklyRoomCountTests` i istniejące `HttpSmokeTests` trzeba uruchomić lokalnie (`./check.sh api`) i dołączyć wynik do PR-a,
- złamanie `api-rooms.spec.ts` trzeba sprawdzić ręcznie: uruchomić API, potem `REZERWO_API_URL=http://localhost:5078 npm test -- --project api`,
- zmiana workflow jest poza zakresem („zmieniaj wyłącznie kod aplikacji”). Warto to tylko zgłosić prowadzącemu.

### 3.2 S1: rozbieżność z raportem jest systematyczna, nie brzegowa

Plan mówi, że przy złotej regule 3 obie definicje dają te same liczby. To prawda dla **przynależności rezerwacji** do tygodnia, ale nie dla **wyboru bieżącego tygodnia**. W każdy poniedziałek między 00:00 a 06:00 czasu biura:
- raport (`now` → `local_day` = poniedziałek) pokazuje **nowy** tydzień,
- API (reguła 06:00) pokazuje jeszcze **poprzedni** tydzień.

W tym 6-godzinnym oknie liczniki różnią się dla wszystkich sal obu biur (okna są przesunięte o 1 h między Warszawą a Lizboną). `test_report_shows_new_week_at_0030_on_monday_office_time` w `rezerwo-reports` pokazuje dokładnie ten przypadek. Warto to dopisać do S1, bo zmienia wagę decyzji.

### 3.3 S3: trasa jest anonimowa

`GET /rooms` nie ma `[Authorize]` ani polityki domyślnej. Bez nagłówka `X-User-Id` zwraca 200. Jeśli liczniki mają być widoczne tylko dla managera i admina (REZ-100 reguła 9), filtr musi obsłużyć `User.Identity.IsAuthenticated == false`. Nie wystarczy rozróżnić ról. Plan tego nie wymienia.

### 3.4 Pułapki implementacyjne

- `OccupancyWindow.ForOffice` wygląda na gotowe rozwiązanie („tydzień biura”), ale liczy od 00:00. Nie używać przy regule 06:00. Nie modyfikować, bo ma własny test.
- Zegar: `AdjustTime` (nie `SetUtcNow`) przy cofaniu. `CreateClient()` przed `AdjustTime`, bo seed powstaje przy starcie hosta. Oba punkty potwierdza plan z LSP.
- Rezerwacje testowe wstawiać parametrem `DateTime` (`Kind=Utc`), nie literałem `"…T…Z"`. Porównanie w SQLite jest leksykalne: znak `T` (0x54) jest „większy” niż spacja (0x20). Rekord w formacie ISO z tą samą datą byłby zawsze „po” granicy w innym formacie, niezależnie od godziny.
- `JOIN offices`: kolumny `id` i `name` są w obu tabelach. Bez kwalifikacji aliasem SQLite zgłosi niejednoznaczną kolumnę (`ambiguous column name`).
- Filtr `equipment` działa w pamięci po SQL. Liczniki można policzyć dla wszystkich sal z zapytania albo tylko dla przefiltrowanych. Gdy lista `@ids` jest pusta (np. `?officeId=99`), najprościej pominąć zapytanie o liczniki. Zachowania Dapper dla pustej listy w `IN` nie sprawdzałem.
- Poza zakresem, do odnotowania: `BookingService.cs:31-34` liczy wyprzedzenie 30 min, mieszając strefę `Europe/Warsaw` ze strefą biura. Przy tworzeniu rezerwacji Lizbony **przez API** w testach może to dać nieoczekiwane 400/422. To kolejny powód, żeby wstawiać dane testowe bezpośrednio do SQLite.

## 4. Luki w testach

### 4.1 Braki w planie testów (do dodania)

| # | Przypadek | Dlaczego |
|---|---|---|
| T1 | **Granica tygodnia przy zmianie czasu** jako test obowiązkowy, nie opcjonalny. Wiosna: zegar 2027-03-24, Warszawa, tydzień [2027-03-22T05:00Z, 2027-03-29T04:00Z). Rezerwacja 2027-03-29T04:30Z **nie** jest liczona. Jesień: tydzień [2026-10-19T04:00Z, 2026-10-26T05:00Z). Rezerwacja 2026-10-26T04:30Z **jest** liczona. | Tylko ten test odróżnia poprawną implementację od „start + 7×24 h”, czego zabrania reguła. Przypadki z 2026-11-30 tego nie wykryją. Można go zrobić jednostkowo (czysta funkcja) albo przez HTTP (`AdjustTime` po `CreateClient()`). |
| T2 | **Przełączenie tygodnia w czasie** (jak `OccupancyWindowTests`): zegar pon. 05:59:59 i 06:00:00 lokalnie, dla Warszawy i Lizbony. Koniec poprzedniego = początek bieżącego. | Plan sprawdza tylko jedną chwilę (05:30Z). Off-by-one w `AddHours(-6)` lub w `DayOfWeek` przejdzie niezauważony. |
| T3 | Zegar w **niedzielę wieczorem** lokalnie (np. 2026-12-06T22:00Z) | Ścieżka `DayOfWeek.Sunday = 0` w `((int)d.DayOfWeek + 6) % 7`. Częsty błąd. |
| T4 | Rezerwacja **na granicy końca**, zaczęta przed końcem i trwająca dłużej (np. Warszawa start 2026-12-07T04:30Z) jest liczona do bieżącego tygodnia. | Plan testuje „zaczęta przed początkiem”, ale nie symetryczny przypadek na końcu. Sprawdza, że liczy się `starts_at_utc`, a nie przecięcie przedziałów (jak w `Availability`). |
| T5 | Rezerwacja **w innym statusie niż `confirmed`/`cancelled`** | Schemat ma `status TEXT` bez `CHECK`. Filtr powinien być `= 'confirmed'`, nie `<> 'cancelled'`. Test z np. `pending` (przyszła Story 2 z REZ-100) chroni przed złą negacją. |
| T6 | Rezerwacje **nieaktywnej sali** (Bzura, 6) i sali z innego biura nie wpływają na liczniki widocznych sal. | Zapytanie `GROUP BY room_id` z błędnym `IN` lub bez niego może „przenieść” liczby. Dziś seed Bzury leży poza tygodniem, więc trzeba wstawić rezerwację w tygodniu. |
| T7 | Sala dodana przez `POST /admin/rooms` jest na liście z 0. | Scenariusz 2 z ticketu dla sali bez żadnej historii, nie tylko „bez rezerwacji w tym tygodniu”. |
| T8 | Dokładny zestaw kluczy w `GET /rooms` po zmianie (odpowiednik `api-rooms.spec.ts` w testach .NET) | Kontrakt e2e nie działa w CI. Test .NET to jedyna automatyczna ochrona kształtu odpowiedzi, a i on działa tylko lokalnie. |
| T9 | Zależnie od S3: macierz `X-User-Id` = brak / 1 / 7 / 8 / 9 × sala WAW / LIS | Reguła 9 z REZ-100. Bez decyzji co najmniej test, który dokumentuje obecne zachowanie (pole widoczne dla każdego). |
| T10 | Odpowiedź `GET /rooms/{id}/availability` i `GET /offices` bez nowego pola | Jest w planie. Utrzymać, bo `Room` i `Office` są w tym samym pliku. |

### 4.2 Luki poza testami jednostkowymi

- **Brak automatycznej weryfikacji w CI** dla API, kontraktu e2e i raportów (3.1). Ryzyko: PR „zielony” przy złamanym `api-rooms.spec.ts` albo czerwonych testach .NET.
- **Brak testu zgodności API ↔ raport.** Żaden test nie porównuje liczb z `GET /rooms` i `raport_tygodniowy.py` na tych samych danych. To jest celem późniejszego zadania z REZ-100. Na teraz warto w PR-ze opisać znaną rozbieżność z 3.2.
- **E2E na realnym API nie ma stabilnych danych.** Seed bierze czas systemowy, a nadchodzące rezerwacje leżą w dniach `now+1…now+5`. Część trafia do bieżącego tygodnia, część do następnego, zależnie od dnia uruchomienia. Ewentualny test e2e licznika może sprawdzać tylko typ i zakres (`>= 0`, liczba całkowita), nie dokładne wartości.
- **Wymaganie 4 (świeżość ≤ 1 min)** nie ma testu. Przy liczeniu na żądanie jest spełnione z konstrukcji. Test „dodaj rezerwację → licznik rośnie od razu” zabezpieczy przed przyszłym cache (`OccupancyCacheKey` sugeruje, że ktoś o nim myślał).

## 5. Rekomendacje do planu

1. Dopisać do S1 argument z 3.2 (poniedziałek 00:00–06:00 dla wszystkich sal). To zmienia charakter decyzji z „brzegowej” na widoczną co tydzień.
2. Dopisać do S3, że trasa jest dziś anonimowa (3.3).
3. Wymienić `OccupancyWindow` w planie jako „nie używać przy 06:00 / użyć przy 00:00”.
4. Przenieść test jednostkowy granic z „opcjonalnie” do obowiązkowych i dodać T1–T4.
5. W opisie PR wpisać wynik `./check.sh api` i ręcznego uruchomienia `api-rooms.spec.ts`, bo Rooms CI ich nie obejmuje.
