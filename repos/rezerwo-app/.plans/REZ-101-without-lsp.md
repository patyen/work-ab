# REZ-101: Tygodniowa liczba rezerwacji sal — plan zweryfikowany z kodem (bez LSP)

Status: kopia robocza na podstawie `.plans/REZ-101.md` (commit `c777846`). Oryginał bez zmian.
Weryfikacja: czytanie kodu `api/src`, `api/tests`, migracji i nazw z metadanych `api/lib/Rezerwo.Finance.Weeks.dll`. Bez LSP i bez uruchamiania kodu.

Zakres, reguła tygodnia i sprzeczności S1–S4 są jak w oryginale. Zmiany względem oryginału opisuje sekcja „Wyniki weryfikacji”.

## Reguła tygodnia

Źródło: OpenWiki, wiki `workshop`, strona `openwiki/week-policy.md`, sekcja `finance-week`.
Tydzień: od poniedziałku 06:00 czasu lokalnego biura (włącznie) do następnego poniedziałku 06:00 (wyłącznie). Liczymy potwierdzone rezerwacje według `starts_at_utc`.

## Wyniki weryfikacji

| Krok w oryginale | Ocena | Dowód w kodzie |
|---|---|---|
| 1. Czas z `TimeProvider` | Poprawny | `Program.cs:10` rejestruje `TimeProvider`, a `ApiFactory` podmienia go na `FakeTimeProvider`. `RoomsController` przyjmuje dziś tylko `Db`, więc trzeba dodać parametr konstruktora. |
| 2. `FinanceWeek.LocalDay` zwraca lokalną datę | Prawdopodobnie poprawny, ale krok jest zbędny | Metadane DLL: parametry `instant`, `zone`, typy `DateOnly`, `FromDateTime`, `ConvertTime`. Wynik trafia do `FollowingMidnightUtc(day, zone)` (`RoomsController.cs:61-62`). |
| 3. Poniedziałek przed 06:00 należy do poprzedniego tygodnia | Niewykonalny przez `LocalDay` | `LocalDay` zwraca samą datę, bez godziny, więc nie da się z niej sprawdzić, czy jest przed 06:00. Trzeba mieć lokalny czas, nie tylko datę. |
| 4. Granice osobno na UTC | Poprawny, z jednym warunkiem | `TimeZoneInfo.ConvertTimeToUtc(dt, zone)` wymaga `DateTimeKind.Unspecified`. Tak działa `DateOnly.ToDateTime(...)`. |
| 5. Zapytanie z granicami jako `DateTime` UTC | Poprawny, z ostrzeżeniem | `starts_at_utc` to `TEXT`. Seed (`InsertBooking`) i `BookingService` zapisują `DateTime` przez Microsoft.Data.Sqlite. Porównanie tekstowe działa tylko wtedy, gdy parametr ma ten sam format, więc przekazuj `DateTime` albo `DateTimeOffset`; `Db.SqliteDateTimeOffsetHandler` zamienia go na `UtcDateTime`. Nie przekazuj napisu ISO z `T` i `Z`, bo kolejność tekstowa się rozjedzie. |
| 6. Sale bez rezerwacji z zerem | Poprawny | Liczenie po stronie C# ze słownikiem `room_id → count` i domyślną wartością 0. |
| 7. Mapowanie na `Room` | Poprawny | `Room` (`RoomModels.cs`) jest tworzony tylko w `RoomsController.List:35`. `AdminRoomsController` i `OfficesController` go nie używają, więc nowe pole trafi tylko do `GET /rooms`. |
| — Strefa przez `RoomRow` | Brakowało szczegółów | Dziś `RoomRow` czyta tylko z `rooms`. Trzeba dodać `JOIN offices` i poprzedzić kolumny aliasem `r.`. Dapper mapuje `file record RoomRow` przez konstruktor, więc kolumna `time_zone` musi mieć parametr o tej samej nazwie. |

### Nowe ustalenie: `FinanceWeek.Bounds`

Metadane DLL zawierają też metodę `Bounds` zwracającą krotkę z elementami `start` i `endExclusive`. Biblioteka używa przy tym `get_DayOfWeek`, `AddDays` i `TimeOnly.MinValue`. Oryginalny plan jej nie wymienia.

- Bez LSP nie znam jej sygnatury ani godziny początku tygodnia.
- Użycie `TimeOnly.MinValue` sugeruje granicę o północy (00:00). To zgadza się z `rezerwo-reports/definicje.md`, a nie z OpenWiki. To kolejny ślad sprzeczności S1.
- Decyzja: nie używaj `Bounds` ani `LocalDay` do granic tygodnia. Granice wylicz samodzielnie w `RoomsController`. Testy granic 06:00 wykażą każdą rozbieżność.

## Kroki implementacji (poprawione)

1. Dodaj `TimeProvider time` do konstruktora `RoomsController(Db db, TimeProvider time)`.
2. Zmień zapytanie listy:
   `SELECT r.id,r.office_id,r.name,r.capacity,r.hourly_rate_minor,r.equipment,r.is_active,o.time_zone FROM rooms r JOIN offices o ON o.id=r.office_id WHERE (@officeId IS NULL OR r.office_id=@officeId) AND r.is_active=1`.
   Dodaj `string time_zone` do `RoomRow`.
3. Zachowaj obecne filtry: `officeId` w SQL, `equipment` w C# z `StringComparer.OrdinalIgnoreCase`. Nowa logika ich nie zmienia.
4. Dla każdej różnej `time_zone` w wynikach wylicz granice:
   - `var zone = TimeZoneInfo.FindSystemTimeZoneById(time_zone);`
   - `var local = TimeZoneInfo.ConvertTime(now, zone).DateTime;` gdzie `now = time.GetUtcNow()`.
   - `var shifted = DateOnly.FromDateTime(local.AddHours(-6));` Przesunięcie o 6 h sprawia, że poniedziałek przed 06:00 wypada w niedzielę poprzedniego tygodnia.
   - `var monday = shifted.AddDays(-(((int)shifted.DayOfWeek + 6) % 7));`
   - `start = TimeZoneInfo.ConvertTimeToUtc(monday.ToDateTime(new TimeOnly(6, 0)), zone);`
   - `end = TimeZoneInfo.ConvertTimeToUtc(monday.AddDays(7).ToDateTime(new TimeOnly(6, 0)), zone);`
   - Poniedziałek 06:00 nigdy nie jest czasem nieistniejącym ani niejednoznacznym. Zmiany czasu w UE są w niedzielę o 01:00 UTC.
5. Dla każdego biura wykonaj jedno zapytanie:
   `SELECT room_id, COUNT(*) FROM bookings WHERE status='confirmed' AND starts_at_utc >= @start AND starts_at_utc < @end AND room_id IN @ids GROUP BY room_id`
   Parametry `start` i `end` to `DateTime` z `Kind=Utc` (zwraca je `ConvertTimeToUtc`). Dapper rozwija `IN @ids`.
6. Zmapuj do `Room(..., weekly_booking_count: counts.GetValueOrDefault(r.id))`. Dodaj `int weekly_booking_count` jako ostatni parametr `Room`. Nazwa pola jest sporna (S2). Domyślne camelCase w System.Text.Json nie zmieni nazwy zaczynającej się od małej litery.

## Kryteria akceptacji (poprawione)

- **Seed zależy od kolejności wywołań.** `Program.cs` uruchamia `SeedAsync` przy pierwszym `app.CreateClient()` i bierze czas z `TimeProvider`. Ustaw `Clock.AdjustTime(...)` **przed** `CreateClient()`, a seed użyje ustawionej chwili. Oryginał błędnie zakłada, że seed zawsze używa 2026-12-01T09:00Z. `AdjustTime` pozwala cofnąć zegar, a `SetUtcNow` nie.
- **Seed przy zegarze 2026-11-30T05:30Z:** 20 nadchodzących rezerwacji (1–5 grudnia, sale 1–5, po 4 na salę) wpada w tydzień Warszawy. Lizbona (sale 7–9) i nieaktywna sala 6 nie mają rezerwacji w swoich tygodniach. Przed wstawieniem własnych danych test usuwa rezerwacje: `DELETE FROM bookings`.
- **Dostęp do bazy w teście:** `app.Services.GetRequiredService<Db>().Open()`. `Db` jest singletonem (`Program.cs:11`). Rezerwacje na granicach wstaw bezpośrednio do SQLite jako `DateTime` UTC, tak jak `InsertBooking`. API odrzuci godziny 05:00Z i 06:00Z (`outside_office_hours`).
- Granice przy zegarze 2026-11-30T05:30Z:
  - Warszawa (UTC+1), tydzień [2026-11-30T05:00Z, 2026-12-07T05:00Z): start 05:00Z 30.11 jest liczony, start 05:00Z 7.12 nie.
  - Lizbona (UTC+0), tydzień [2026-11-23T06:00Z, 2026-11-30T06:00Z): start 06:00Z 23.11 jest liczony, start 06:00Z 30.11 nie.
- Rezerwacja zaczęta przed początkiem tygodnia i nachodząca na niego nie jest liczona.
- Rezerwacja `cancelled` nie jest liczona. Sala bez rezerwacji ma 0.
- Filtry `officeId` i `equipment` (np. `TABLICA`) nadal działają.
- Sprawdź JSON przez `JsonDocument`, bez nowego typu C#. Porównaj dokładne pary `id → weekly_booking_count`.
- Odpowiedzi `GET /rooms/{id}/availability` i `admin/rooms` nie zawierają nowego pola.

## Ryzyka i luki pozostałe po weryfikacji bez LSP

- Sygnatury `FinanceWeek.LocalDay` i `FinanceWeek.Bounds` znam tylko z nazw w metadanych. Plan ich nie potrzebuje, ale reguła w `Bounds` może być inna niż w OpenWiki.
- `api-rooms.spec.ts` w `rezerwo-e2e` sprawdza dokładnie 7 kluczy i złamie się po dodaniu pola (S4).
- S2 (nazwa pola) i S3 (widoczność licznika dla pracowników) są nadal nierozstrzygnięte.
