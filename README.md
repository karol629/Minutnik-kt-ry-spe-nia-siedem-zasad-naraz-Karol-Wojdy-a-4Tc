## Próba z separatorem dziesiętnym (`25,5` vs `25.5`)

Aplikacja w metodzie `TryReadMinutes` parsuje długość za pomocą `double.TryParse(..., NumberStyles.Float, CultureInfo.CurrentCulture, ...)` przy kulturze systemu `pl-PL` (separator dziesiętny `,`).

- **Wpisanie `25,5`:** wartość zostaje zaakceptowana jako 25,5 minuty. Przed startem minutnika czas na ekranie aktualizuje się na `25:30`, nie pojawia się błąd walidacji i przycisk `Start` normalnie uruchamia odliczanie.
- **Wpisanie `25.5`:** kropka nie jest separatorem dziesiętnym w kulturze `pl-PL`, więc `double.TryParse` odrzuca wpis. Pod polami pojawia się czerwony komunikat `Wpisz poprawną liczbę minut większą od zera.`, zegar nie zmienia wyświetlanego czasu, a kliknięcie `Start` nie uruchamia odliczania do momentu poprawienia wartości.
