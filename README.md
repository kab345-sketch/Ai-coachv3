# AI Coach — Intervals Sync (Debug APK)

Gotowa struktura repozytorium GitHub.

## Zawartość
- `index.html` — aplikacja (UI + logika Intervals.icu)
- `.github/workflows/build-debug-apk.yml` — automatyczne budowanie `app-debug.apk` w GitHub Actions

## Jak użyć na GitHubie
1. Wrzuć te pliki do głównego katalogu repozytorium.
   - Jeśli dodajesz ręcznie przez przeglądarkę: kliknij **Add file -> Create new file**, wpisz dokładnie `.github/workflows/build-debug-apk.yml` (GitHub sam utworzy foldery), wklej zawartość i kliknij **Commit changes**.
   - Następnie kliknij **Add file -> Upload files** i wrzuć `index.html`.
2. Wejdź w zakładkę **Actions** -> **Build Debug APK** -> **Run workflow**.
3. Po zakończeniu budowy pobierz artefakt **app-debug-apk** (`app-debug.apk`).
