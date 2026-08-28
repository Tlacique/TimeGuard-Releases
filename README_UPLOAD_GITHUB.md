# TimeGuard — publikacja na GitHubie krok po kroku

Repozytorium: `https://github.com/Tlacique/TimeGuard-Releases`

## Najważniejsza zasada

Nie wrzucaj dużych instalatorów bezpośrednio do zakładki Code. Kod i strona są w repozytorium, a EXE/ZIP w **GitHub Releases → Assets**. GitHub Releases pozwala na pojedynczy asset poniżej 2 GiB.

## 1\. Windows — Release

1. Repozytorium TimeGuard → `Releases` → `Draft a new release`.
2. Tag: `windows-v0.7.2`
3. Tytuł: `TimeGuard Windows v0.7.2`
4. Przeciągnij do Assets: `TimeGuard\_Setup\_x64.exe`
5. Opcjonalnie dodaj `TimeGuard\_Setup\_x64.sha256`.
6. Kliknij `Publish release`.

Strona ma gotowy link: `https://github.com/Tlacique/TimeGuard-Releases/releases/download/windows-v0.7.2/TimeGuard\_Setup\_x64.exe`

## 2\. Linux — Release

1. `Releases` → `Draft a new release`.
2. Tag: `linux-v0.7.7-r7-preview8`
3. Tytuł: `TimeGuard Linux v0.7.7 R7 Preview 8 — Garuda / Bazzite`
4. Dodaj: `TimeGuard-v0.7.7-R7-Linux-Preview8-x86\_64.zip`
5. Dodaj SHA256, jeśli go masz.
6. `Publish release`.

Strona używa linku: `https://github.com/Tlacique/TimeGuard-Releases/releases/download/linux-v0.7.7-r7-preview8/TimeGuard-v0.7.7-R7-Linux-Preview8-x86\_64.zip`

## 3\. Wgraj stronę

Skopiuj do głównego katalogu lokalnego repozytorium: `index.html`, `site.css`, `site.js`, `.nojekyll`. Następnie GitHub Desktop: Summary `Add TimeGuard website` → Commit to main → Push origin.

## 4\. Włącz GitHub Pages

GitHub → repo TimeGuard → Settings → Pages → Build and deployment → Source: `Deploy from a branch` → Branch: `main` → Folder: `/(root)` → Save.

Adres strony: `https://tlacique.github.io/TimeGuard/`

**Uwaga:** jeżeli repozytorium jest prywatne, GitHub Pages z prywatnego repo zależy od planu GitHub. Jeśli chcesz publiczną stronę/pobieranie bez upubliczniania kodu źródłowego, utwórz osobne publiczne repo np. `TimeGuard-Releases` i umieść w nim tylko stronę oraz Releases.

## 5\. Zalecana struktura

```text
TimeGuard/
├── .github/
├── installer/
├── scripts/
├── tests/
├── timeguard/
├── index.html
├── site.css
├── site.js
├── .nojekyll
├── README.md
└── ...
```

Duże EXE/ZIP są w Releases, nie w repozytorium.

