# ChronoContext

Personal time verification and adaptive context index generator for AI assistants.

## Uruchomienie
[Otwórz aplikację](https://bartek598.github.io/ChronoContext/). W menu przeglądarki wybierz instalację lub dodanie do ekranu głównego. Po pierwszym załadowaniu aplikacja może działać offline.

## Funkcje
- Zegar Europe/Warsaw i indeks informacyjny.
- Opcjonalne porównanie HTTPS (nie NTP), historia 30 pomiarów.
- Motywy AMOLED, Dark, Dim Gray, Sepia i automatyczny; jasność i nasycenie.
- Kopie JSON ustawień i historii; ręczne aktualizacje PWA.

## Prywatność
Dane pozostają w pamięci przeglądarki. Opcjonalne zapytania do usług czasu ujawniają standardowe dane połączenia, np. IP. Kopie JSON mogą zawierać prywatny kontekst. Aplikacja nie integruje się automatycznie z ChatGPT.

## Historia zmian
- 0.4.3 (2026-12-12): eksperyment E2E-02, przełącznik viewport-fit=cover (domyślnie wyłączony), bezpieczne marginesy, diagnostyka trybu i insets. Manifest bez zmian.
- 0.4.2 (2026-12-12): eksperymentalna synchronizacja tła dokumentu i theme-color z motywem oraz suwakami; diagnostyka żądanego koloru. Manifest bez zmian jako kontrola eksperymentu.
- 0.4.1 (2026-12-12): Dim Gray, jasność, kopie zapasowe, aktualizacje.
- 0.4: motywy i PWA.
- 0.3: trzy próbki i historia.
- 0.2: porównanie czasu HTTPS.
- 0.1: generator indeksu.

## Status
Wersja 0.4 przeszła testy użytkownika na Huawei P30 Pro. W 0.4.2 potwierdzono dynamiczny kod koloru, ale nie zmianę dolnego paska w zainstalowanej PWA. 0.4.3 wymaga testu na urządzeniu. Ustawienie E2E pozostaje lokalne i nie wchodzi do kopii JSON.

## Eksperyment E2E-02
W zainstalowanej PWA Chrome, przy fladze Web App Short Edges Cutout Mode ustawionej na Standalone also enabled, porównaj wyłączony i włączony przełącznik w sekcji O aplikacji. Sprawdź marginesy safe-area, kolor dolnego paska i dostępność przycisków. W razie problemów wyłącz przełącznik i przywróć flagę Chrome do Default.
