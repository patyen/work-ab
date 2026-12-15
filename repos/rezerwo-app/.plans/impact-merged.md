# REZ-101: analiza wpływu (wersja połączona)

Źródła: `impact-solo.md` (podstawa: struktura, plan testów, pułapki) i `impact-parallel.md` (zakres międzyprojektowy, S3, `rezerwo-reports`, rozdzielenie ustaleń od przypuszczeń).
Plan bazowy: `.plans/REZ-101-with-lsp.md` (oraz `REZ-101.md`, `REZ-101-changes.md`), ticket `tickets/REZ-101.md`, epik `tickets/REZ-100.md`.
Żadna z analiz nie uruchamiała buildów, testów, LSP ani OpenWiki. Wyniki testów w tym dokumencie pochodzą z ręcznego przeliczenia. Sygnatury z `Rezerwo.Finance.Weeks` i `FakeTimeProvider` pochodzą z planu z LSP.

Oznaczenia: tabele w sekcjach 1–4 zawierają **ustalenia** (sprawdzone w kodzie przez co najmniej jedną z analiz). Twierdzenia niepotwierdzone zebrano w sekcji 5 z opisem, jak je sprawdzić.

## Podsumowanie

1. **Zmiana kodu jest lokalna:** `RoomsController.List` + rekord `Room` + nowe `WeeklyRoomCountTests`. `Room` ma jednego producenta (`GET /rooms`). Poza `rezerwo-app` nic nie kompiluje się względem tego typu. W sprawdzonych punktach plan jest zgodny z kodem.
2. **Pierwszy złamie się `rezerwo-e2e/tests/api-rooms.spec.ts`** (S4): sprawdza dokładnie 7 kluczy. Działa tylko lokalnie, z `REZERWO_API_URL`.
3. **Rooms CI nie zobaczy żadnego skutku REZ-101.** Uruchamia tylko vitest w `web` oraz Playwright `booking`/`admin` na mockach. Nie uruchamia `dotnet test`, `pytest` ani projektu `api`. Zielony status na karcie Checks nie potwierdza REZ-101.
4. **S1: rozbieżność z raportem jest systematyczna, nie brzegowa.** Przynależność rezerwacji do tygodnia jest w praktyce taka sama, bo API nie przyjmuje rezerwacji przed 08:00. Inny jest natomiast **wybór bieżącego tygodnia**: co tydzień w poniedziałek 00:00–06:00 czasu biura API i raport pokazują różne tygodnie dla wszystkich sal (sekcja 3.2).
5. **S3 ma największy zasięg.** `GET /rooms` jest dziś anonimowa (`README.md:109`: „Anyone”). Korzystają z niej aplikacja pracownika, `HttpSmokeTests` i e2e jako użytkownik 1. Zablokowanie trasy zepsuje je wszystkie. Bezpieczniej ukrywać samo pole zależnie od roli.
6. **W kodzie jest kilka konkurencyjnych definicji „tygodnia”.** `OccupancyWindow.ForOffice` to gotowa, przetestowana implementacja tygodnia od 00:00. Plan jej nie wymienia, a to pułapka przy implementacji reguły 06:00.

## 1. Mapa zależności

```
Reguła tygodnia
├── OpenWiki week-policy#finance-week (pon 06:00) ─► REZ-101-with-lsp.md ─► RoomsController.List + Room ─► GET /rooms
│                                                                         └► WeeklyRoomCountTests (nowe)
└── rezerwo-reports/definicje.md (pon 00:00, „te same wyniki w innych systemach”, nazwa bookings_in_week)
    └── raport_tygodniowy.py (_week_bounds, rows_for_report, rows_as_json) ─► tests/test_raport.py

offices.time_zone ─┐
rooms (is_active) ─┼─► RoomsController.List ──► Room (RoomModels.cs) ──► GET /rooms (JSON)
bookings (status,  │        ▲
  starts_at_utc) ──┘        │ TimeProvider (Program.cs / ApiFactory.Clock)

GET /rooms ─► web api-client getRooms/mapRoom ─► BookingPage, AdminPage      (dodatkowe pole pomijane)
           ─► rezerwo-e2e api-rooms.spec.ts (dokładne klucze, X-User-Id: 1)   ✗ (tylko z REZERWO_API_URL, poza CI)
           ─► HttpSmokeTests (200 dla użytkownika 1, pole name)               ✓

Seed (SqliteExtensions.SeedAsync, zegar startu hosta) ─► liczniki w testach: sale 1–5 po 4, sale 7–9 po 0

Tydzień od 00:00 / ISO zapisany w kodzie, bez wywołań produkcyjnych:
  app:     OccupancyWindow (+ OccupancyWindowTests), OccupancyCacheKey, BookingExportKey (ISO), occupancyCaption,
           FinanceWeek.FollowingMidnightUtc (używa go tylko Availability)
  e2e:     fixtures/occupancy-response.ts, fixtures/admin-kpi.json, support/booking-summary.ts (nieimportowane)
  reports: sql/manager_digest.sql, sql/room_history.sql, sql/office_utilization.sql, exports/finance_partition.py
```

### 1.1 `rezerwo-app/api`

| Element | Rola w REZ-101 | Wpływ | Zmiana? |
|---|---|---|---|
| `Rooms/RoomsController.cs:11,20-22,78` (`List`, `RoomRow`) | miejsce zmiany | Konstruktor `(Db db)` → `(Db db, TimeProvider time)`. SQL z `JOIN offices` i aliasami (`id` i `name` są w obu tabelach). `file sealed record RoomRow` dostaje `time_zone`; używany tylko w `List`. | tak |
| `Rooms/RoomModels.cs:3` (`Room`) | kontrakt | Nowy parametr pozycyjny. Jedyne użycie: `RoomsController.cs:14,35`. `Office` i `RoomRequest` bez zmian. | tak (nazwa wg S2) |
| `Rooms/RoomsController.cs:61-62` (`Availability`) | sąsiad | Liczy od północy (`FinanceWeek.LocalDay`, `FollowingMidnightUtc`). Plan zostawia bez zmian. | nie |
| `Program.cs:10,34` | DI, seed | `TimeProvider.System` jest już singletonem. Seed powstaje przy starcie hosta. | nie |
| `Infrastructure/SqliteExtensions.cs:68-148` (`SeedAsync`) | dane testowe | Przy zegarze 2026-12-01T09:00Z: 20 nadchodzących rezerwacji w dniach 2–6.12, po 4 na sale 1–5; historyczne 1–14.11 (sale 1–4); nieaktywna sala 6 w dniach 17–20.11; sale 7–9 bez rezerwacji. Zgodne z planem. | nie |
| `Infrastructure/Db.cs` | format czasu | Parametry `DateTime` (Utc) zapisywane jako TEXT, porównania w SQL leksykalne. Granice przekazywać jako `.UtcDateTime`, jak w `Availability` i `BookingService`. | nie (uwaga) |
| `db/migrations/001_init.up.sql:5` | schemat, wydajność | Indeks `ix_bookings_room_time(room_id, starts_at_utc, ends_at_utc)` pokrywa zapytanie → **migracja niepotrzebna**. Kolumny `NOT NULL` do wypełnienia przy wstawianiu rezerwacji testowych: `organizer_id`, `cost_center_id`, `title`, `attendees_count`, `ends_at_utc`, `status`, `cost_minor`, `created_at_utc`. Plan wymienia tylko część. `status TEXT` nie ma `CHECK`. | nie (uwaga do testów) |
| `Bookings/BookingService.cs:40-44,118-122` | walidacja `opens_at`/`closes_at` | Rezerwacji z poniedziałku 00:00–06:00 nie da się założyć przez API (ani przy tworzeniu, ani przy edycji). Testy granic muszą wstawiać dane bezpośrednio do SQLite. | nie |
| `Rooms/OccupancyWindow.cs:5` + `OccupancyWindowTests.cs:13-14` | **konkurencyjna definicja tygodnia** | `ForOffice(now, zone)` liczy od poniedziałku **00:00**, z osobną konwersją granic. Wywołuje go tylko test. Pasuje do `definicje.md`, nie do OpenWiki. Przy 06:00 **nie używać i nie „poprawiać”** (złamie test). Przy S1 = 00:00 to gotowy kandydat. | nie |
| `Maintenance/OccupancyCacheKey.cs` | martwy kod | Klucz cache tygodnia (epoka 2025-01-06, pon. 00:00). Wymaganie 4 z REZ-100 (stan nie starszy niż minuta) wyklucza cache tygodniowy: liczyć przy każdym żądaniu. | nie |
| `Billing/BookingExportKey.cs`, `Bookings/RecurrenceSlot.cs`, `Maintenance/AuditRetention.cs` | inne definicje | Tydzień ISO albo okna stałej długości. Nikt ich nie wywołuje. Nie używać jako wzorca. | nie |
| `lib/Rezerwo.Finance.Weeks.dll` (`FinanceWeek`) | biblioteka bez źródeł | `LocalDay` → `DateOnly`, `FollowingMidnightUtc` → północ, `Bounds` nierozwiązywalne. Zgodnie z planem nie używać. | nie |
| `Rooms/AdminRoomsController.cs` | sąsiad | Zwraca typy anonimowe. Sala utworzona przez `POST /admin/rooms` ma się pojawić w `GET /rooms` z licznikiem 0. | nie |
| `Infrastructure/DevAuth/*`, `README.md:109` | autoryzacja (S3) | `RoomsController` nie ma `[Authorize]`, `AddAuthorization()` nie ustawia `FallbackPolicy`. `GET /rooms` odpowiada 200 bez `X-User-Id`. README opisuje trasę jako „Anyone”. | do decyzji S3 |
| `api/tests/.../HttpSmokeTests.cs:16,36` | testy istniejące | Wołają `/rooms` jako użytkownik 1 i oczekują 200 (oraz pola `name`). Padną, jeśli S3 da 403. | do decyzji S3 |

### 1.2 `rezerwo-app/web`

| Element | Wpływ | Zmiana? |
|---|---|---|
| `packages/api-client/src/index.ts:31,51-53,71,76` (`apiMode`, `mapRoom`, `request`, `getRooms`) | Domyślny tryb `mock`. `mapRoom` buduje obiekt z wybranych pól i pomija nowe. `X-User-Id` = `NEXT_PUBLIC_USER_ID ?? "1"` (pracownik). | nie |
| `packages/api-client/src/index.test.ts` | Mock `/rooms` nie zawiera nowego pola, asercja dotyczy wyniku `mapRoom`. Nowe pole testu nie zmienia. | nie |
| `apps/booking/components/BookingPage.tsx:50`, `apps/admin/components/AdminPage.tsx:20` | Wołają `getRooms()`. Przy S3 rozwiązanym przez `[Authorize(Roles=...)]` na `List` aplikacja pracownika przestanie działać. Jeśli S3 ukryje pole przed pracownikiem, przyszły panel managera będzie potrzebował użytkownika 7/8/9. | do decyzji S3 |
| `apps/admin/components/occupancy-caption.ts:7` | Tydzień od 00:00, nikt go nie wywołuje, brak testu. | nie |

Usterek warstwy web nie diagnozujemy przed W5 (`AGENTS.md`).

### 1.3 `rezerwo-e2e`

| Element | Wpływ | Zmiana? |
|---|---|---|
| `tests/api-rooms.spec.ts:3-23` | **Łamie się**: `X-User-Id: 1`, `toEqual` na 7 posortowanych kluczach, więc każde nowe pole łamie test. Jeśli S3 *pominie* pole dla pracownika, test przejdzie, ale nic nowego nie sprawdzi; wtedy potrzebny drugi przypadek z managerem/adminem. Pole z wartością `null` test złamie. | do decyzji S4 (zależy od S2, S3) |
| `playwright.config.ts:6,23-25` | Projekt `api` powstaje tylko przy `REZERWO_API_URL`. W Rooms CI zmiennej brak, API nie jest uruchamiane. | nie |
| `playwright.config.ts:27-44` (`webServer`) | Nie ustawia `NEXT_PUBLIC_API_MODE`, więc frontend działa na mockach. | nie |
| `tests/booking.spec.ts`, `tests/admin-rooms.spec.ts` | Mocki (`sampleRooms`). `admin-rooms.spec.ts:11-16` sprawdza dokładnie 4 kolumny; bez wpływu, dopóki UI nie doda kolumny. | nie |
| `tests/fixtures/occupancy-response.ts:1-10` | **Osierocony.** `bookings_in_week`, granica o północy: przy `occupancyAt = 2026-12-13T23:00Z` (pon. 00:00 Warszawa) oczekuje 1. Przy 06:00 to jeszcze tydzień [07.12 05:00Z, 14.12 05:00Z), więc wynik 2. Nie używać jako wzorca bez rozstrzygnięcia S1. | do decyzji S1, S2 |
| `tests/fixtures/admin-kpi.json:1-8` | Osierocony. Grupy `2026-P52/P53`, granica `2027-01-04T00:00+01:00`. | do decyzji S1 |
| `tests/support/booking-summary.ts:1-6` (`ledgerBucket`) | Osierocony. Poniedziałek z daty, czyli od 00:00. | nie używać |
| `tests/fixtures/dashboard-calendar.ts`, `finance-csv.ts`, `recurring-booking.ts` | Osierocone. Daty bez godzin, kroki co 7 dni, `endDateInclusive: true` (REZ-101 ma koniec wyłączny). Ryzyko pomyłki przy pisaniu nowych testów. | nie |
| `README.md:22,42-48`, `AGENTS.md` | README opisuje „exact field set”. `AGENTS.md`: „Do not implement domain changes in this repository” — zmiana ogranicza się do kontraktu i wymaga decyzji S4. | do decyzji S4 |

### 1.4 `rezerwo-reports`

| Element | Wpływ | Zmiana? |
|---|---|---|
| `definicje.md:3,7,11` | Tydzień od pon. 00:00; inne systemy mają dawać te same wyniki. REZ-100 Story 1 zapowiada zgodność licznika z raportem jako *późniejsze* zadanie. | tak, przy S1 = 06:00 |
| `definicje.md:21-23` | Wymaga nazwy pola `bookings_in_week` w innych systemach. | do decyzji S2 |
| `raport_tygodniowy.py:20-25` (`_week_bounds`) | `time.min` (00:00). Granice konwertowane do UTC osobno, więc DST obsłużone poprawnie. | tak, przy S1 = 06:00 (`time(6)`) |
| `raport_tygodniowy.py:59,63` (`rows_for_report`) | Filtry jak w planie (`status='confirmed'`, `is_active=1`, `starts_at_utc`, strefa biura, sale z 0). Bieżący tydzień z `now_utc.astimezone(zone).date()` bez godziny; przy 06:00 trzeba najpierw odjąć 6 h. | tak, przy S1 = 06:00 |
| `raport_tygodniowy.py:28-34,88-93` (`--tydzien`) | Data bez godziny, wspólna dla wszystkich biur. Przy 06:00 nie wiadomo, do którego tygodnia należy podany poniedziałek. | do decyzji S1 |
| `raport_tygodniowy.py:72`, `README.md:14,16` | Klucz `bookings_in_week`, opis wyboru tygodnia. | S1/S2 |
| `sql/manager_digest.sql:2-7`, `sql/room_history.sql:3` | `strftime('%w')`, `%Y-P%W` na danych dobowych, więc 06:00 nie da się wyrazić. Tabela `room_occupancy_day` nie istnieje w schemacie aplikacji. | do decyzji S1 |
| `sql/office_utilization.sql:3` | `date_trunc('week' …)` (PostgreSQL), tabela `booking_fact` nie istnieje w schemacie. | do decyzji S1 |
| `exports/finance_partition.py:4-9` | Epoka w poniedziałek, `//7`, czyli od 00:00. | do decyzji S1 |
| `sql/data_freshness.sql:3`, `exports/rolling_activity.py:5` | Okna kroczące 7 dni, niezależne od początku tygodnia. | nie |

Schemat aplikacji (`001_init`, `002_billing`) ma tabele `offices`, `cost_centers`, `users`, `rooms`, `bookings`, `billing_runs`, `billing_lines`. Raport w Pythonie używa tylko istniejących tabel; żaden plik `sql/` nie korzysta z tabel ze schematu.

**Testy raportu po przejściu na 06:00 (rachunek ręczny):**

| Test | Wynik | Rachunek |
|---|---|---|
| `test_cancelled_booking…` (`test_raport.py:36`) | przejdzie | status `cancelled` |
| `test_report_shows_new_week_at_0030…` (`:43`) | **padnie** | 13.12 23:30Z = pon. 00:30 Warszawa, nadal tydzień [7.12 05:00Z, 14.12 05:00Z). Wynik 1, oczekiwane 2. |
| `test_report_uses_starts_not_created_at` (`:57`) | przejdzie | 14.12 09Z = pon. 10:00 lokalnie; tydzień 7.12 daje 0, tydzień 14.12 daje 1. |
| `test_boundary_and_dst…` (`:65`) | **padnie** | 13.12 22:59:59Z i 23:00Z oba w tygodniu 7.12 → 2 zamiast 1. DST: tydzień [23.03 05:00Z, 30.03 04:00Z) (167 h) obejmuje 29.03 21:59:59Z i 22:00Z → 2 zamiast 1. |
| `test_report_without_active_rooms…` (`:78`) | przejdzie | niezależny od reguły |
| `test_json_export_uses_bookings_in_week` (`:91`) | przejdzie | 9.12 to środa; padnie dopiero przy zmianie klucza (S2) |
| `test_first_batch_after_holiday…` (`test_export_contract.py:6`) | przejdzie | liczy po datach |

## 2. Miejsca wymagające zmian

### W zakresie REZ-101 (`rezerwo-app`)

1. `api/src/Rezerwo.Api/Rooms/RoomsController.cs`: `TimeProvider`, `JOIN offices` z aliasami, `time_zone` w `RoomRow`, granice per strefa, jedno zapytanie `GROUP BY room_id`, `GetValueOrDefault(id)` → 0.
2. `api/src/Rezerwo.Api/Rooms/RoomModels.cs`: nowe pole w `Room` (nazwa wg S2).
3. **Zalecane, nie opcjonalne:** czysta funkcja granic, np. `Rooms/OfficeWeek.cs`, z testem jednostkowym. Testy DST i 05:59:59/06:00 są tanie tylko jednostkowo (4.1). Nazwa nie może kolidować z `OccupancyWindow`.
4. `api/tests/Rezerwo.Api.Tests/WeeklyRoomCountTests.cs`: testy HTTP i jednostkowe.

### Zależne od decyzji

| Decyzja | rezerwo-app | rezerwo-e2e | rezerwo-reports |
|---|---|---|---|
| S1 = 06:00 (OpenWiki) | — | `occupancy-response.ts`, `admin-kpi.json` (jeśli zostają) | osobne zadanie: `_week_bounds`, `rows_for_report`, `definicje.md:7,11`, `README.md:16`, testy z `:43` i `:65`; ustalić znaczenie `--tydzien`, zakres `sql/` i `finance_partition` |
| S1 = 00:00 (raport) | przepisać regułę i testy granic (wbrew OpenWiki); można użyć `OccupancyWindow.ForOffice`; granice przesuwają się o 6 h | — | nic |
| S2 = `bookings_in_week` | nazwa pola w `Room` i testach | `occupancy-response.ts` już zgodne | nic |
| S2 = `weekly_booking_count` | — | `occupancy-response.ts` | `definicje.md:21-23` albo `raport_tygodniowy.py:72`, `test_raport.py:91-98`, `README.md:14` |
| S3 = tylko manager biura sali / admin | pole zależne od roli w `List` (czytać `User`: rola, claim `office_id`; obsłużyć żądanie anonimowe; pole pominięte, nie `null`), **nie** `[Authorize]` na trasie; `README.md:109`; testy ról | `api-rooms.spec.ts`: kontrakt pracownika bez zmian + nowy przypadek dla managera | — |
| S4 = e2e w tym zadaniu | — | `api-rooms.spec.ts`, `README.md:42-48` | — |

### Bez zmian (potwierdzone)

`Program.cs`, migracje, `Availability`, `AdminRoomsController`, `OfficesController`, `web/**`, `rezerwo-e2e` poza `api-rooms.spec.ts`, `rezerwo-reports` (o ile S1 = 06:00 nie wymaga zgodności od razu).

## 3. Ryzyka i nieścisłości w planie

### 3.1 CI nie sprawdza zmiany

`.github/workflows/rooms-ci.yml` ma dwa joby: `Unit` (vitest w `web`) i `E2E` (Playwright `booking`/`admin` bez `REZERWO_API_URL`). Nie ma `dotnet test` ani `pytest`. Wnioski:
- `WeeklyRoomCountTests` i `HttpSmokeTests` uruchomić lokalnie (`./check.sh api`) i wynik dołączyć do PR-a,
- złamanie `api-rooms.spec.ts` sprawdzić ręcznie: uruchomić API, potem `REZERWO_API_URL=http://localhost:5078 npm test -- --project api`,
- regresje w raportach: `pytest` lokalnie, jeśli S1 dotknie `rezerwo-reports`,
- zmiana workflow jest poza zakresem („zmieniaj wyłącznie kod aplikacji”); można to tylko zgłosić prowadzącemu.

### 3.2 S1: rozbieżność z raportem jest systematyczna, nie brzegowa

Plan mówi, że przy złotej regule 3 obie definicje dają te same liczby. To prawda dla **przynależności rezerwacji** do tygodnia: API nie przyjmuje rezerwacji przed `opens_at` (08:00, `BookingService.cs:40-44,118-122`), a seed tworzy rezerwacje o 09–15 UTC. Różnice w przynależności dają tylko rezerwacje wstawione z pominięciem API albo raport z ręcznym `--tydzien`.

Nie jest to jednak prawda dla **wyboru bieżącego tygodnia**. W każdy poniedziałek między 00:00 a 06:00 czasu biura:
- raport (`now` → `local_day` = poniedziałek) pokazuje **nowy** tydzień,
- API (reguła 06:00) pokazuje jeszcze **poprzedni** tydzień.

W tym 6-godzinnym oknie liczniki różnią się dla wszystkich sal obu biur (okna przesunięte o 1 h między Warszawą a Lizboną). Dokładnie ten przypadek pokazuje `test_report_shows_new_week_at_0030_on_monday_office_time`. Zmienia to wagę decyzji S1 z „brzegowej” na widoczną co tydzień.

### 3.3 S3: trasa jest anonimowa i szeroko używana

`GET /rooms` nie ma `[Authorize]` ani polityki domyślnej i bez `X-User-Id` zwraca 200 (`README.md:109`: „Anyone”). Plan pisze „dla każdego zalogowanego użytkownika”, czego kod nie wymusza. Jeśli liczniki mają być widoczne tylko dla managera i admina (REZ-100 reguła 9):
- filtr musi obsłużyć `User.Identity.IsAuthenticated == false`, nie wystarczy rozróżnić ról,
- `[Authorize(Roles=...)]` na `List` zepsułby `BookingPage`, `HttpSmokeTests` i e2e (wszystkie jako użytkownik 1). Ukrywać samo pole, nie trasę.

### 3.4 Pułapki implementacyjne

- `OccupancyWindow.ForOffice` wygląda na gotowe rozwiązanie („tydzień biura”), ale liczy od 00:00. Nie używać przy 06:00, nie modyfikować (ma własny test).
- Zegar: `AdjustTime` (nie `SetUtcNow`) przy cofaniu. `CreateClient()` — i każde inne odwołanie do `app.Services` — uruchamia host, a więc i seed; wykonać je przed `AdjustTime`.
- Rezerwacje testowe wstawiać parametrem `DateTime` (`Kind=Utc`), nie literałem `"…T…Z"`, bo porównania są leksykalne (patrz 5, format zapisu). Wypełnić wszystkie kolumny `NOT NULL` (1.1).
- `JOIN offices`: kolumny `id` i `name` w obu tabelach; bez aliasów SQLite zgłosi `ambiguous column name`.
- Filtr `equipment` działa w pamięci po SQL. Gdy lista `@ids` jest pusta (np. `?officeId=99`), najprościej pominąć zapytanie o liczniki.
- Filtr statusu: `= 'confirmed'`, nie `<> 'cancelled'` (`status` bez `CHECK`).
- Liczyć przy każdym żądaniu, bez cache (wymaganie 4 z REZ-100).
- Poza zakresem: `BookingService.cs:31-37` liczy wyprzedzenie 30 min, mieszając `Europe/Warsaw` ze strefą biura. Tworzenie rezerwacji Lizbony przez API w testach może dać nieoczekiwane 400/422 — kolejny powód, by wstawiać dane bezpośrednio do SQLite.

## 4. Luki w testach

### 4.1 Braki w planie testów REZ-101 (do dodania)

| # | Przypadek | Dlaczego |
|---|---|---|
| T1 | **Granica tygodnia przy zmianie czasu** — obowiązkowo. Wiosna: zegar 2027-03-24, Warszawa, tydzień [2027-03-22T05:00Z, 2027-03-29T04:00Z); rezerwacja 2027-03-29T04:30Z **nie** jest liczona. Jesień: tydzień [2026-10-19T04:00Z, 2026-10-26T05:00Z); rezerwacja 2026-10-26T04:30Z **jest** liczona. | Tylko ten test odróżnia poprawną implementację od „start + 7×24 h”. Przypadki z 2026-11-30 tego nie wykryją. Jednostkowo albo przez HTTP (`AdjustTime` po `CreateClient()`). |
| T2 | **Przełączenie tygodnia**: zegar pon. 05:59:59 i 06:00:00 lokalnie, dla Warszawy i Lizbony. Koniec poprzedniego = początek bieżącego. | Plan sprawdza jedną chwilę (05:30Z). Off-by-one w `AddHours(-6)` lub `DayOfWeek` przejdzie niezauważony. |
| T3 | Data UTC ≠ data lokalna: now = 2026-11-29T23:30Z (pon. 00:30 Warszawa → poprzedni tydzień) oraz niedziela wieczorem lokalnie (np. 2026-12-06T22:00Z). | Ścieżka `DayOfWeek.Sunday = 0` w `((int)d.DayOfWeek + 6) % 7`. W planie tylko w opcjonalnym teście jednostkowym. |
| T4 | Rezerwacja na granicy końca, zaczęta przed końcem i trwająca dłużej (Warszawa start 2026-12-07T04:30Z) — liczona do bieżącego tygodnia. | Symetryczny do „zaczęta przed początkiem”. Potwierdza, że liczy się `starts_at_utc`, a nie przecięcie przedziałów (jak w `Availability`). |
| T5 | Rezerwacja w statusie innym niż `confirmed`/`cancelled` (np. `pending`). | Chroni przed `<> 'cancelled'`. |
| T6 | Rezerwacje nieaktywnej sali (Bzura, 6) i sali z innego biura nie wpływają na liczniki widocznych sal. | Błędne `IN` lub jego brak „przeniesie” liczby. Seed Bzury leży poza tygodniem, trzeba wstawić rezerwację w tygodniu. |
| T7 | Sala dodana przez `POST /admin/rooms` jest na liście z 0. | Scenariusz 2 z ticketu dla sali bez żadnej historii. |
| T8 | Dokładny zestaw kluczy `GET /rooms` w testach .NET. | Kontrakt e2e nie działa w CI; test .NET to jedyna automatyczna ochrona kształtu odpowiedzi (też tylko lokalnie). |
| T9 | Zależnie od S3: macierz `X-User-Id` = brak / 1 / 7 / 8 / 9 × sala WAW / LIS, w tym manager pytający o sale cudzego biura. | Reguła 9 z REZ-100. Bez decyzji — test dokumentujący obecne zachowanie (pole widoczne dla każdego). |
| T10 | Filtry: `officeId=1`, nieistniejący `officeId` (pusta lista), `officeId` + `equipment`. | Ścieżka pustego `IN` i filtra w pamięci. |
| T11 | `GET /rooms/{id}/availability` i `GET /offices` bez nowego pola. | Jest w planie; utrzymać, bo `Room` i `Office` są w tym samym pliku. |
| T12 | Dodanie rezerwacji → licznik rośnie od razu. | Wymaganie 4 (świeżość ≤ 1 min); zabezpiecza przed przyszłym cache (`OccupancyCacheKey`). |

### 4.2 Luki poza testami REZ-101

- **CI:** brak automatycznej weryfikacji API, kontraktu e2e i raportów (3.1). PR może być „zielony” przy złamanym `api-rooms.spec.ts` albo czerwonych testach .NET.
- **Zgodność API ↔ raport:** żaden test nie porównuje liczb z `GET /rooms` i `raport_tygodniowy.py` na tych samych danych. To cel późniejszego zadania z REZ-100; na teraz opisać w PR-ze znaną rozbieżność z 3.2.
- **E2E na realnym API nie ma stabilnych danych:** seed bierze czas systemowy, nadchodzące rezerwacje leżą w `now+1…now+5`, część trafia do następnego tygodnia. Test e2e licznika może sprawdzać tylko typ i zakres (liczba całkowita `>= 0`).
- **rezerwo-e2e:** kontrakt sprawdza tylko klucze, bez typów. Brak testów wartości licznika i zera, ról, granic tygodnia i stref, braku pola w `/rooms/{id}/availability` i `/offices`.
- **rezerwo-reports:** brak testów Lizbony i kilku biur naraz, poniedziałku 00:00–06:00, jesiennej zmiany czasu (tydzień 169 h), `--tydzien`, `main()` i błędnego formatu, formatu daty ze spacją w `_utc`, plików `sql/`. Schemat w `test_raport.py:11-16` jest uproszczony względem migracji.

## 5. Przypuszczenia do sprawdzenia

| Temat | Przypuszczenie | Jak sprawdzić |
|---|---|---|
| Format `DateTime` w SQLite | `Microsoft.Data.Sqlite` zapisuje `DateTime` jako tekst ze spacją zamiast `T`; literał ISO z `T` (0x54 > spacja 0x20) byłby leksykalnie zawsze „po” granicy z tą samą datą. Zalecenie z 3.4 jest bezpieczne niezależnie od wyniku. | `SELECT starts_at_utc FROM bookings LIMIT 1` na bazie testowej albo dokumentacja Microsoft.Data.Sqlite. |
| Nazwa pola w JSON | Domyślna polityka camelCase zostawia `weekly_booking_count` / `bookings_in_week` bez zmian. | Asercja `GetProperty(...)` w teście HTTP. |
| `room_id IN @ids` | Dapper rozwinie listę dla SQLite; zachowania dla pustej listy nie sprawdzano. | Test HTTP (T10). |
| `FakeTimeProvider.AdjustTime`, `FinanceWeek.Bounds` | Znane tylko z planu (LSP). | `csharp-definition`, po prośbie uczestnika. |
| `webServer.env` w Playwright | Łączy się z `process.env`, więc ręczne `NEXT_PUBLIC_API_MODE=api` przełączyłoby UI na API. | Dokumentacja Playwright `^1.65.1`. |
| Martwe fixtury e2e | Mogą być przygotowane pod przyszły panel REZ-100; kto je podłączy, przeniesie regułę 00:00 i nazwę `bookings_in_week`. | Uzgodnić przy REZ-100. |
| Pliki `sql/*` w raportach | Działają na innej bazie (hurtownia, PostgreSQL), wbrew `rezerwo-reports/AGENTS.md:3`. Jeśli zasilają ten sam wskaźnik, S1 dotyczy także ich. | Zapytać właściciela raportów. |
| `finance_partition` | Nie wiadomo, czy należy do wskaźnika „Bookings in a week”. | Decyzja biznesowa. |
| `_utc` w raporcie | Testy sprawdzają tylko format z `Z`; nie wiadomo, czy aplikacja zapisuje format ze spacją. | Odczyt `bookings` z lokalnej bazy deweloperskiej (nie produkcyjnej). |

## 6. Rekomendacje do planu

1. Dopisać do S1 argument z 3.2 (poniedziałek 00:00–06:00 dla wszystkich sal, co tydzień) oraz to, że przynależność rezerwacji pokrywa się dzięki walidacji `opens_at`.
2. Dopisać do S3, że trasa jest dziś anonimowa i opisana w README jako „Anyone”, oraz że rozwiązanie ma ukrywać pole, a nie blokować trasę (3.3).
3. Wymienić `OccupancyWindow` w planie jako „nie używać przy 06:00 / użyć przy 00:00”.
4. Przenieść test jednostkowy granic z „opcjonalnie” do obowiązkowych i dodać T1–T4.
5. Uzupełnić w planie pełną listę kolumn `NOT NULL` dla rezerwacji testowych i zasadę wstawiania ich bezpośrednio do SQLite.
6. W opisie PR wpisać wynik `./check.sh api` i ręcznego uruchomienia `api-rooms.spec.ts`, bo Rooms CI ich nie obejmuje.

## 7. Poza zakresem REZ-101 (niezweryfikowane)

- Podagent analizy równoległej twierdził, że `web/packages/api-client/src/index.test.ts:19-21` pada już dziś (mapowanie `office` w `mapRoom`), co przy `--bail 1` zatrzymałoby job Unit. Nie weryfikowano: usterek frontendu nie diagnozujemy przed W5 (`AGENTS.md`). Nie jest to sprzeczne z 1.2, które dotyczy tylko wpływu nowego pola.
- Niespójność strefy w walidacji `minimum_notice` (`BookingService.cs:31-37`) — patrz 3.4.
