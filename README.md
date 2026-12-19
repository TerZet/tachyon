# Tachyon

**Szybkie, szyfrowane end-to-end przesyłanie plików między komputerami z Windows.**
Bez limitu rozmiaru, bez kont, bez serwerów, które przechowują Twoje pliki.

### [⬇ Pobierz najnowszą wersję](https://github.com/TerZet/tachyon/releases/latest)

Pobierz plik `Tachyon_…_x64-setup.exe` i uruchom go. Instalacja trwa kilka
sekund i nie wymaga uprawnień administratora. Zainstalowany Tachyon sam
sprawdza nowe wersje i proponuje aktualizację.

Windows może pokazać „System Windows ochronił ten komputer”, bo program nie ma
jeszcze płatnego certyfikatu wydawcy. Kliknij „Więcej informacji”, a potem
„Uruchom mimo to”.

## Co potrafi

- Wysyła pliki i całe foldery **bezpośrednio** między komputerami, z pełną
  prędkością łącza. Przerwany odbiór wznawia się od miejsca przerwania.
- **Szyfrowanie end-to-end odporne na komputery kwantowe**: ML-KEM-1024 + X25519,
  SPAKE2, AES-256-GCM, wewnątrz QUIC/TLS 1.3.
- **Znajomi**: raz parujecie komputery, potem wysyłacie sobie pliki bez kodu.
  Widać, kto jest dostępny.
- Przed pobraniem widzisz listę plików i odznaczasz to, czego nie chcesz.
- Nadawca zatwierdza urządzenie, które wpisało kod, programy i skrypty są
  oznaczone, a odebrane pliki sprawdza Microsoft Defender.
- Kompresja w locie przyspiesza dokumenty, logi i bazy danych.

## Ważne

To repozytorium zawiera tylko wydania (instalatory i pliki aktualizacji).
Każdy instalator ma podpis, który sprawdza wbudowany mechanizm aktualizacji, a
w opisie wydania jest jego suma SHA-256.

---

# Tachyon (English)

**Fast, end-to-end encrypted file transfer between Windows computers.**
No size limits, no accounts, no servers storing your files.

### [⬇ Download the latest version](https://github.com/TerZet/tachyon/releases/latest)

Download `Tachyon_…_x64-setup.exe` and run it. It installs in seconds without
administrator rights, and keeps itself up to date. If Windows says "Windows
protected your PC", click "More info", then "Run anyway" (the app doesn't have a
paid publisher certificate yet).

Highlights: direct transfers at your connection's full speed with resume;
post-quantum end-to-end encryption (ML-KEM-1024 + X25519, SPAKE2, AES-256-GCM
inside QUIC/TLS 1.3); friends you can send to without a code, with live
availability; choosing files before downloading; sender approval, flagged
risky file types and a Microsoft Defender check; on-the-fly compression.

This repository only hosts releases (installers and update files). Every
installer is signed for the built-in updater, and each release lists its
SHA-256 checksum.
