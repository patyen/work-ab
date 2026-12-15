# REZ-101: Wspólna mapa wpływu (analiza równoległa)

Status: analiza bez zmian w kodzie. Data: 2026-12-15.
Podstawa: `.plans/REZ-101-with-lsp.md`.

## Metoda

- Trzech podagentów (tylko odczyt) pracowało równolegle, po jednym na projekt: `rezerwo-app`, `rezerwo-e2e`, `rezerwo-reports`.
- Żaden nie dostał poprzedniej analizy (`REZ-101-impact.md`) ani `REZ-101-without-lsp.md`. Podagent `rezerwo-app` zgłosił, że jeden grep po całym repo przypadkiem pokazał kilka wierszy z `REZ-101-impact.md`. Pliku nie otwierał i z tych wierszy nie korzystał. Dalej szukał tylko w `api/` i `web/`.
- Nie było buildów, testów, LSP ani OpenWiki. Wyniki testów pochodzą z ręcznego przeliczenia.
- Kluczowe twierdzenia sprawdziłem osobno w kodzie:
  - autoryzację `GET /rooms` i `README.md:109`,
  - `NEXT_PUBLIC_API_MODE` i `mapRoom`,
  - kolumny `NOT NULL` tabeli `bookings`,
  - zawartość `rooms-ci.yml`.
- **Ustalenie**: sprawdzone w kodzie. **Przypuszczenie**: wymaga dodatkowego źródła albo decyzji. Przy każdym przypuszczeniu podaję, jak je sprawdzić.

## Najważniejsze wnioski

1. **Zmiana dotyczy w praktyce tylko `rezerwo-app/api`.** Kod do zmiany:
   - `RoomsController` (`TimeProvider`, `JOIN offices`, granice, liczniki),
   - typ `Room`,
   - nowy plik `WeeklyRoomCountTests`.

   Plan jest zgodny z kodem we wszystkich sprawdzonych punktach.
2. **Reguła 06:00 z API kontra 00:00 w raportach (S1).** Różnica wychodzi tylko w trzech przypadkach:
   - zapytanie w poniedziałek 00:00–06:00 czasu lokalnego,
   - rezerwacja wstawiona do bazy z pominięciem API,
   - raport z ręcznie podanym `--tydzien`.

   API nie przyjmuje rezerwacji przed `opens_at` (08:00): sprawdza to `BookingService.cs:40-44` przy tworzeniu i `:118-122` przy edycji. Seed tworzy rezerwacje o 09–15 UTC. Na takich danych obie reguły dają te same liczby.
3. **Pierwsze padnie `rezerwo-e2e/tests/api-rooms.spec.ts`.** Test sprawdza dokładnie 7 kluczy (S4). Uruchamia się jednak tylko lokalnie, z ustawionym `REZERWO_API_URL`.
4. **CI nie zobaczy żadnego skutku REZ-101.** `.github/workflows/rooms-ci.yml` uruchamia tylko `vitest` w `rezerwo-app/web` oraz Playwright `booking` i `admin` na mockach. Nie uruchamia `dotnet test`, `pytest` ani projektu `api` z Playwrighta. Zostaje lokalnie: `./check.sh api`, `pytest`, `REZERWO_API_URL=... npm test -- --project api`.
5. **S3 to decyzja o największym zasięgu.** `GET /rooms` nie ma dziś `[Authorize]`, a w `Program.cs` brak polityki domyślnej. `README.md:109` opisuje tę trasę jako „Anyone”. Wołają ją jako użytkownik 1 (pracownik) aplikacja rezerwacji, `HttpSmokeTests` i e2e. Zablokowanie całej trasy dla pracowników zepsuje aplikację i testy. Bezpieczniej pomijać samo pole zależnie od roli.

## Mapa zależności

```
Reguła tygodnia
├── OpenWiki finance-week (pon 06:00) ─► REZ-101-with-lsp.md ─► RoomsController.List + Room ─► GET /rooms
│                                                             └► WeeklyRoomCountTests (nowe)
└── rezerwo-reports/definicje.md (pon 00:00, „te same wyniki w innych systemach”, nazwa bookings_in_week)
    └── raport_tygodniowy.py (_week_bounds, rows_for_report, rows_as_json) ─► tests/test_raport.py

GET /rooms ─► web api-client getRooms/mapRoom ─► BookingPage, AdminPage   (dodatkowe pole jest pomijane)
           ─► rezerwo-e2e api-rooms.spec.ts (dokładne klucze, X-User-Id: 1)  (tylko z REZERWO_API_URL, poza CI)
           ─► HttpSmokeTests (200 dla użytkownika 1)

Seed (SqliteExtensions.SeedAsync, zegar startu hosta) ─► liczniki w testach: sale 1–5 +4, sale 7–9 0

Tydzień od 00:00 zapisany w kodzie, bez wywołań produkcyjnych:
  app:     OccupancyWindow (+ OccupancyWindowTests), OccupancyCacheKey, BookingExportKey (ISO), occupancyCaption,
           FinanceWeek.FollowingMidnightUtc (używa go tylko Availability)
  e2e:     fixtures/occupancy-response.ts, fixtures/admin-kpi.json, support/booking-summary.ts (nieimportowane)
  reports: sql/manager_digest.sql, sql/room_history.sql, sql/office_utilization.sql, exports/finance_partition.py
```

## rezerwo-app

### Ustalenia

| Plik | Symbol | Zależność / skutek | Wymaga zmiany? |
|---|---|---|---|
| `api/src/Rezerwo.Api/Rooms/RoomsController.cs:11,20-22,78` | `RoomsController(Db db)`, SQL w `List`, `RoomRow` | Potrzebne są `TimeProvider` w konstruktorze, `JOIN offices` z aliasami (`id` i `name` są w obu tabelach) oraz `time_zone` w `RoomRow`. `RoomRow` to typ `file`, używany tylko w `List`. | tak |
| `api/src/Rezerwo.Api/Rooms/RoomModels.cs:3` | `Room` | Jedyne użycie to `RoomsController.cs:14,35`. `OfficesController` zwraca `Office`, a `AdminRoomsController` typy anonimowe. Nowe pole zmienia więc tylko `GET /rooms`. | tak (nazwa wg S2) |
| `api/tests/Rezerwo.Api.Tests/WeeklyRoomCountTests.cs` | nowy | Testy HTTP z planu. | tak (nowy plik) |
| `api/src/Rezerwo.Api/Program.cs:10,34` | `TimeProvider.System`, `SeedAsync` | `TimeProvider` jest już singletonem, więc w DI nic nie trzeba dodawać. Seed powstaje przy starcie hosta. | nie |
| `api/src/Rezerwo.Api/Rooms/RoomsController.cs:61-62` | `Availability` (`FinanceWeek.LocalDay`, `FollowingMidnightUtc`) | Liczy od północy. Plan zostawia tę metodę bez zmian. | nie |
| `api/src/Rezerwo.Api/Infrastructure/SqliteExtensions.cs:68-148` | `SeedAsync` | Rozkład rezerwacji z planu się zgadza:<br>• 20 nadchodzących w dniach 2–6.12, po 4 na sale 1–5,<br>• historyczne 1–14.11 (sale 1–4),<br>• nieaktywna sala 6 w dniach 17–20.11,<br>• sale 7–9 bez rezerwacji. | nie |
| `api/db/migrations/001_init.up.sql:5` | tabela `bookings` | `starts_at_utc TEXT`. Kolumny `NOT NULL`, które trzeba wypełnić przy wstawianiu rezerwacji testowych: `organizer_id`, `cost_center_id`, `title`, `attendees_count`, `ends_at_utc`, `status`, `cost_minor`, `created_at_utc`. Plan wymienia tylko część z nich. | nie (uwaga do testów) |
| `api/src/Rezerwo.Api/Bookings/BookingService.cs:40-44,118-122` | walidacja `opens_at`/`closes_at` | Rezerwacji z poniedziałku 00:00–06:00 nie da się założyć przez API. Testy granic muszą wstawiać dane bezpośrednio do SQLite. | nie |
| `api/src/Rezerwo.Api/Rooms/OccupancyWindow.cs:5` | `OccupancyWindow.ForOffice` | Liczy od 00:00. Wywołuje go tylko `OccupancyWindowTests.cs:13-14`. Nie używać w REZ-101 i nie przerabiać na 06:00, bo test sprawdza granicę o północy. | nie |
| `api/src/Rezerwo.Api/Maintenance/OccupancyCacheKey.cs`, `Billing/BookingExportKey.cs`, `Bookings/RecurrenceSlot.cs`, `Maintenance/AuditRetention.cs` | — | Liczą od 00:00, tydzień ISO albo okna stałej długości. Nikt ich nie wywołuje. | nie |
| `web/packages/api-client/src/index.ts:31,51-53,71,76` | `apiMode`, `mapRoom`, `request`, `getRooms` | Domyślny jest tryb `mock`. `mapRoom` pomija nieznane pola. `X-User-Id` = `NEXT_PUBLIC_USER_ID ?? "1"` (pracownik). | nie (S3 i UI później) |
| `web/apps/booking/components/BookingPage.tsx:50`, `web/apps/admin/components/AdminPage.tsx:20` | `getRooms()` | Aplikacja pracownika korzysta z `GET /rooms`. Przy S3 rozwiązanym przez `[Authorize(Roles=...)]` na `List` przestanie działać. | do decyzji S3 |
| `web/apps/admin/components/occupancy-caption.ts:7` | `occupancyCaption` | Tydzień od 00:00. Nikt go nie wywołuje i nie ma testu. | nie |
| `README.md:109` | tabela „Main endpoints” | `GET /rooms` opisane jako „Anyone”. Plan tego nie wymienia. | do decyzji S3 |
| `api/tests/Rezerwo.Api.Tests/HttpSmokeTests.cs:16,36` | smoke, `Lisbon_room_availability_…` | Wołają `/rooms` jako użytkownik 1 i oczekują 200. Padną, jeśli S3 da 403. | do decyzji S3 |

### Przypuszczenia

| Temat | Przypuszczenie | Jak sprawdzić |
|---|---|---|
| Format `DateTime` w SQLite | `Microsoft.Data.Sqlite` zapisuje `DateTime` jako tekst, prawdopodobnie ze spacją zamiast `T`. Literał ISO z `T`/`Z` porównywałby się wtedy leksykalnie inaczej, co potwierdza zalecenie planu. | `SELECT starts_at_utc FROM bookings LIMIT 1` na bazie testowej albo dokumentacja Microsoft.Data.Sqlite. |
| Nazwa pola w JSON | Domyślna polityka camelCase zostawia `weekly_booking_count` bez zmian. | Asercja `GetProperty(...)` w teście HTTP. |
| `room_id IN @ids` | Dapper rozwinie listę także dla SQLite. | Test HTTP. |
| `FakeTimeProvider.AdjustTime`, `FinanceWeek.Bounds` | Wiadomo o nich tylko z planu (LSP). | `csharp-definition`, po prośbie uczestnika. |
| Kolejność startu hosta | Każde odwołanie do `app.Services` przed `AdjustTime` też uruchamia host, a więc i seed. To nie tylko `CreateClient()`. | Przegląd testu przy implementacji. |

## rezerwo-e2e

### Ustalenia

| Plik | Symbol/test | Zależność / skutek | Wymaga zmiany? |
|---|---|---|---|
| `tests/api-rooms.spec.ts:3-23` | „GET /rooms zwraca uzgodniony zestaw pól sali” | `X-User-Id: 1`, `toEqual` na 7 posortowanych kluczach. Każde nowe pole łamie test, niezależnie od nazwy. Jeśli S3 pominie pole dla pracownika, test przejdzie, ale nic nowego nie sprawdzi. | do decyzji S4 (zależy od S2, S3) |
| `playwright.config.ts:6,23-25` | projekt `api` | Powstaje tylko przy ustawionym `REZERWO_API_URL`. | nie |
| `playwright.config.ts:27-44` | `webServer` | Nie ustawia `NEXT_PUBLIC_API_MODE`, więc frontend działa w trybie mock. | nie |
| `tests/booking.spec.ts`, `tests/admin-rooms.spec.ts` | testy UI | Działają na mockach. `admin-rooms.spec.ts:11-16` sprawdza dokładnie 4 kolumny. Bez wpływu, dopóki UI nie doda kolumny (UI jest poza zakresem). | nie |
| `tests/fixtures/occupancy-response.ts:1-10` | `occupancyAt`, `occupancyResponse` | Nazwa `bookings_in_week` i reguła 00:00: o 2026-12-13T23:00Z oczekuje 1. Przy regule 06:00 to jeszcze tydzień [07.12 05:00Z, 14.12 05:00Z), więc wynik to 2. Nikt go nie importuje. | do decyzji S1, S2 |
| `tests/fixtures/admin-kpi.json:1-8` | `nextGroupAt`, grupy `2026-P52/P53` | Grupy w stylu tygodni ISO, granica `2027-01-04T00:00+01:00` (00:00). Nikt go nie importuje. | do decyzji S1 |
| `tests/support/booking-summary.ts:1-6` | `ledgerBucket` | Poniedziałek wyliczany z daty, czyli od 00:00. Nikt go nie importuje. | nie używać w REZ-101 |
| `tests/fixtures/dashboard-calendar.ts`, `finance-csv.ts`, `recurring-booking.ts` | — | Daty bez godzin albo kroki co 7 dni. `endDateInclusive: true` kontra wyłączny koniec w REZ-101 ma tylko znaczenie informacyjne. Nikt ich nie importuje. | nie |
| `README.md:22,42-48` | opis projektu `api` | Opisuje „exact field set”. | do decyzji S4 |

### Przypuszczenia

| Temat | Przypuszczenie | Jak sprawdzić |
|---|---|---|
| S3 a kontrakt | Pominięcie pola dla pracownika zostawi kontrakt bez zmian. Pole z wartością `null` złamie test. | Po decyzji S3. |
| `webServer.env` | Łączy się z `process.env`, więc ręczne `NEXT_PUBLIC_API_MODE=api` przełączyłoby UI na API. | Dokumentacja Playwright `^1.65.1`. |
| Martwe fixtury | Mogą być przygotowane pod przyszły panel REZ-100. Kto je podłączy, przeniesie regułę 00:00 i nazwę `bookings_in_week`. | Uzgodnić przy REZ-100. |

## rezerwo-reports

### Ustalenia

| Plik | Symbol/test | Zależność / skutek | Wymaga zmiany? |
|---|---|---|---|
| `definicje.md:3,7,11` | wymóg zgodności, „Week”, „Bookings in a week” | Tydzień od poniedziałku 00:00. Inne systemy mają dawać te same wyniki. | tak, przy S1 = 06:00 |
| `definicje.md:21-23` | „Field name in other systems” | Wymaga nazwy `bookings_in_week`. | do decyzji S2 |
| `raport_tygodniowy.py:20-25` | `_week_bounds` | `time.min` (00:00). Każda granica osobno trafia do UTC, więc DST jest obsłużone poprawnie. | tak, przy S1 = 06:00 (`time(6)`) |
| `raport_tygodniowy.py:59,63` | `rows_for_report` | Bieżący tydzień bierze z `now_utc.astimezone(zone).date()`, bez godziny. Przy regule 06:00 trzeba najpierw odjąć 6 h. | tak, przy S1 = 06:00 |
| `raport_tygodniowy.py:28-34,88-93` | `--tydzien` | Data bez godziny, wspólna dla wszystkich biur. Przy 06:00 nie wiadomo, do którego tygodnia należy podany poniedziałek. | do decyzji S1 |
| `raport_tygodniowy.py:72`, `README.md:14,16` | `rows_as_json`, dokumentacja | Klucz `bookings_in_week`, opis wyboru tygodnia. | S1/S2 |
| `sql/manager_digest.sql:2-7`, `sql/room_history.sql:3` | `strftime('%w')`, `%Y-P%W` | Tydzień od poniedziałku z danych dobowych, więc 06:00 nie da się wyrazić. Tabela `room_occupancy_day` nie istnieje w schemacie aplikacji. | do decyzji S1 |
| `sql/office_utilization.sql:3` | `date_trunc('week' …)` | Składnia PostgreSQL, tabela `booking_fact` nie istnieje w schemacie. Tydzień od 00:00. | do decyzji S1 |
| `exports/finance_partition.py:4-9` | `_EPOCH`, `//7` | Okresy liczone od dat, epoka w poniedziałek, czyli od 00:00. | do decyzji S1 |
| `sql/data_freshness.sql:3`, `exports/rolling_activity.py:5` | okna kroczące 7 dni | Nie zależą od początku tygodnia. | nie |

Schemat aplikacji (`001_init`, `002_billing`) ma tabele `offices`, `cost_centers`, `users`, `rooms`, `bookings`, `billing_runs`, `billing_lines`. Raport w Pythonie używa tylko istniejących tabel. Żaden plik `sql/` nie korzysta z tabel ze schematu.

### Testy po przejściu raportu na 06:00 (rachunek ręczny)

| Test | Wynik | Rachunek |
|---|---|---|
| `test_cancelled_booking…` (`test_raport.py:36`) | przejdzie | Rezerwacja ma status `cancelled`. |
| `test_report_shows_new_week_at_0030…` (`:43`) | **padnie** | Chwila 13.12 23:30Z to poniedziałek 00:30 w Warszawie, czyli nadal tydzień [7.12 05:00Z, 14.12 05:00Z). Wynik 1, test oczekuje 2. |
| `test_report_uses_starts_not_created_at` (`:57`) | przejdzie | 14.12 09Z to poniedziałek 10:00 lokalnie. Tydzień 7.12 daje 0, tydzień 14.12 daje 1. |
| `test_boundary_and_dst…` (`:65`) | **padnie** | 13.12 22:59:59Z i 23:00Z leżą oba w tygodniu 7.12, więc wynik to 2 zamiast 1. Część z DST: tydzień [23.03 05:00Z, 30.03 04:00Z) (167 h) obejmuje 29.03 21:59:59Z i 22:00Z, więc też 2 zamiast 1. |
| `test_report_without_active_rooms…` (`:78`) | przejdzie | Nie zależy od reguły. |
| `test_json_export_uses_bookings_in_week` (`:91`) | przejdzie | 9.12 to środa. Padnie dopiero, gdy S2 zmieni klucz raportu. |
| `test_first_batch_after_holiday…` (`test_export_contract.py:6`) | przejdzie | Liczy po datach: 12.01 daje 0, 13.01 daje 1. |

### Przypuszczenia

| Temat | Przypuszczenie | Jak sprawdzić |
|---|---|---|
| Pliki `sql/*` | Działają na innej bazie (hurtownia, PostgreSQL), wbrew `AGENTS.md:3`. Jeśli zasilają ten sam wskaźnik, S1 dotyczy także ich. | Zapytać właściciela raportów. |
| `finance_partition` | Nie wiadomo, czy należy do wskaźnika „Bookings in a week”. | Decyzja biznesowa. |
| `_utc` | Testy sprawdzają tylko format z `Z`. Nie wiadomo, czy aplikacja zapisuje format ze spacją, który `_utc` też obsługuje. | Odczyt `bookings` z lokalnej bazy deweloperskiej (nie produkcyjnej). |

## Miejsca wymagające zmian zależnie od decyzji

| Decyzja | rezerwo-app | rezerwo-e2e | rezerwo-reports |
|---|---|---|---|
| zawsze (REZ-101) | `RoomsController.cs`, `RoomModels.cs`, nowe `WeeklyRoomCountTests.cs` (opcjonalnie `OfficeWeek.cs` z testem jednostkowym) | — | — |
| S1 = 06:00 | — | `occupancy-response.ts`, `admin-kpi.json` (jeśli zostają) | `_week_bounds`, `rows_for_report`, `definicje.md:7,11`, `README.md:16`, testy z `:43` i `:65`. Ustalić znaczenie `--tydzien` i zakres plików `sql/` oraz `finance_partition`. |
| S1 = 00:00 | przepisać plan i testy granic REZ-101 (wbrew OpenWiki) | — | nic |
| S2 = `bookings_in_week` | nazwa pola w `Room` i testach | `occupancy-response.ts` już zgodne | nic |
| S2 = `weekly_booking_count` | — | `occupancy-response.ts` | `definicje.md:21-23` albo `raport_tygodniowy.py:72`, `test_raport.py:91-98`, `README.md:14` |
| S3 = tylko manager/admin | pole zależne od roli (nie `[Authorize]` na `List`), `README.md:109`, testy ról | `api-rooms.spec.ts` (kontrakt dla pracownika, nowy test dla managera) | — |
| S4 = e2e w tym zadaniu | — | `api-rooms.spec.ts`, `README.md:42-48` | — |

## Luki w testach

**CI**
- Rooms CI nie uruchamia `dotnet test`, `pytest` ani projektu Playwright `api`. Ani testy REZ-101, ani regresje w raportach i kontrakcie nie zatrzymają PR-a.

**rezerwo-app (plan testów)**
- Brak testów ról (S3):
  - pracownik (użytkownik 1),
  - manager WAW (7) i manager LIS (8), także z pytaniem o sale cudzego biura,
  - admin (9),
  - żądanie bez nagłówka, które dziś przechodzi anonimowo.
- Filtry: brak `officeId=1`, nieistniejącego `officeId` (pusta lista) i połączenia `officeId` z `equipment`.
- Przypadek, w którym data UTC różni się od lokalnej, np. now = 2026-11-29T23:30Z (poniedziałek 00:30 w Warszawie, czyli poprzedni tydzień), jest tylko w opcjonalnym teście jednostkowym. Tydzień z DST też tylko tam.
- Plan wymienia jedynie część kolumn `NOT NULL` potrzebnych przy wstawianiu rezerwacji testowych. Brakuje `title`, `attendees_count`, `cost_minor`, `ends_at_utc` i `status`.

**rezerwo-e2e**
- Kontrakt sprawdza tylko klucze, bez typów.
- Brak testów:
  - wartości licznika i zera dla pustej sali,
  - ról,
  - granic tygodnia i stref,
  - braku pola w `/rooms/{id}/availability` i `/offices`.

**rezerwo-reports**
- Brak testów:
  - Lizbony i kilku biur naraz,
  - poniedziałku 00:00–06:00,
  - jesiennej zmiany czasu (tydzień 169 h),
  - `--tydzien`, `main()` i błędnego formatu,
  - formatu daty ze spacją w `_utc`,
  - plików `sql/`.
- Schemat w `test_raport.py:11-16` jest uproszczony względem migracji.

## Zgłoszone przez podagentów, poza zakresem REZ-101 (niezweryfikowane)

- Podagent `rezerwo-app` twierdzi, że `web/packages/api-client/src/index.test.ts:19-21` pada już dziś, co przy `--bail 1` zatrzymałoby job Unit. Problem dotyczy mapowania `office` w `mapRoom`. Nie weryfikowałem tego i nie diagnozowałem: według `AGENTS.md` usterek frontendu nie ruszamy przed W5.
- Ten sam podagent wskazał też możliwą niespójność strefy w walidacji `minimum_notice` (`BookingService.cs:31-37`). Nie dotyczy REZ-101, nie weryfikowałem.
