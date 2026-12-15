# REZ-101: Lista zmian w plikach

Ścieżki są podane względem katalogu głównego klonu warsztatowego.
Reguła tygodnia: OpenWiki `openwiki/week-policy.md`, sekcja `finance-week`. Sprzeczności S1–S4 opisuje `.plans/REZ-101.md`.

## Zmień `repos/rezerwo-app/api/src/Rezerwo.Api/Rooms/RoomsController.cs`

Wstrzyknij `TimeProvider` do `RoomsController`. Pobierz strefę czasową biura przez projekcję `RoomRow`, czyli przez złączenie z `offices`.

Dla każdego biura wyznacz lokalny poniedziałek 06:00 bieżącego tygodnia. Poniedziałek przed 06:00 należy do poprzedniego tygodnia. Następnie wyznacz następny poniedziałek 06:00. Obie granice przelicz osobno z czasu lokalnego na UTC. `FinanceWeek.LocalDay` zwraca najpewniej lokalną datę, a nie chwilę w UTC; potwierdź jego sygnaturę przez `csharp-definition`, zanim go użyjesz.

Zlicz potwierdzone rezerwacje z `starts_at_utc` w przedziale [początek, koniec). Zaktualizuj istniejący typ odpowiedzi `Room` zwracany przez `List`.

## Zmień `repos/rezerwo-app/api/src/Rezerwo.Api/Rooms/RoomModels.cs`

Dodaj `weekly_booking_count` do `Room`. Nazwa jest sporna, zobacz S2. Nie zmieniaj typów używanych przez pozostałe trasy.

## Dodaj `repos/rezerwo-app/api/tests/Rezerwo.Api.Tests/WeeklyRoomCountTests.cs`

Ustaw stały zegar na 2026-11-30T05:30Z. Dla Warszawy to już nowy tydzień, a dla Lizbony jeszcze poprzedni. Usuń rezerwacje z seeda dla sprawdzanych sal albo je uwzględnij. Wstaw rezerwacje na granicach bezpośrednio do SQLite.

Sprawdź:
- obie granice tygodnia dla obu biur,
- rezerwację zaczętą przed tygodniem,
- anulowane rezerwacje,
- liczniki zerowe,
- oba filtry sal.

## Do decyzji (S4): `repos/rezerwo-e2e/tests/api-rooms.spec.ts`

Test sprawdza dokładny zestaw kluczy `GET /rooms`. Bez aktualizacji tego testu nowe pole go złamie.
