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
- **Rój**: gdy wysyłasz pliki kilku osobom, każda, która ma już fragment,
  przekazuje go dalej, więc prędkości się sumują. Każdy kawałek jest
  sprawdzany sumą BLAKE3, zanim trafi na dysk.
- **Szyfrowanie end-to-end odporne na komputery kwantowe**: ML-KEM-1024 + X25519,
  SPAKE2, AES-256-GCM, wewnątrz QUIC/TLS 1.3. Klucze z każdym znajomym
  zmieniają się same, numery bezpieczeństwa pozwalają sprawdzić, że nikt nie
  stoi pośrodku, a klucze można zamknąć w układzie TPM komputera.
- **Znajomi**: raz parujecie komputery, potem wysyłacie sobie pliki bez kodu.
  Widać, kto jest dostępny, jego status (Dostępny, Zaraz wracam, Nie
  przeszkadzać) z własnym opisem, w co gra i czego słucha, oraz zdjęcie
  profilowe.
- **Czat ze znajomymi**, szyfrowany end-to-end: wiadomości głosowe, zdjęcia, reakcje, potwierdzenia
  przeczytania, znikające wiadomości. Gdy Tachyon jest w tle, o nowej wiadomości
  mówi delikatny dźwięk i okienko w prawym dolnym rogu ekranu.
- **Grupy**: czat w kilka osób (do 16) i rozmowy głosowe (do 8) bez serwera, z odpowiedziami, zdjęciami,
  wiadomościami głosowymi i reakcjami. Członkowie nie muszą być nawzajem
  znajomymi, wiadomości można edytować i usuwać, a pliki wysłać całej grupie
  naraz. Każda wiadomość jest podpisana i szyfrowana end-to-end.
- **Rozmowy głosowe i kamera**, szyfrowane end-to-end: redukcja echa,
  redukcja szumów przez sieć neuronową DeepFilterNet3 działającą na Twoim
  komputerze, głos odporny na złe łącze (Opus 1.6 z DRED),
  obraz z kamery w jakości do 1080p, dzwonek i odbieranie z okienka, gdy
  Tachyon jest w zasobniku. Skróty do wyciszania i mówienie z wciśniętym
  klawiszem działają w całym Windows, także w grze. W rozmowie widać, czy
  połączenie jest bezpośrednie, czy idzie przez serwer pośredniczący.
- **Udostępnianie ekranu w rozmowie**, do 4K i 60 klatek na sekundę, z dźwiękiem
  z komputera: cały ekran albo jedno okno. Obraz koduje karta graficzna (w AV1,
  gdy obie karty to potrafią, inaczej w H.264), a gdy
  łącze nie nadąża, Tachyon zmniejsza rozdzielczość, żeby ruch pozostał płynny.
- **Sterowanie komputerem znajomego** (jak w AnyDesku): za zgodą osoby, która
  udostępnia ekran, możesz używać jej myszy i klawiatury. Pasek u góry ekranu
  i skrót Ctrl+Alt+Backspace pozwalają przerwać to w każdej chwili.
- Wygląd w stylu komunikatora: pasek z rozmowami i znajomymi, lista rozmów,
  panel z mikrofonem i słuchawkami. Wygodny także na dużym monitorze i na pół
  ekranu, z regulowanym rozmiarem interfejsu.
- Przed pobraniem widzisz listę plików i odznaczasz to, czego nie chcesz.
- Nadawca zatwierdza urządzenie, które wpisało kod, programy i skrypty są
  oznaczone (także te, które udają inny plik, np. „faktura.pdf.exe”), a
  odebrane pliki sprawdza zainstalowany antywirus.
- Przed wysłaniem widać, co i ile wysyłasz. Identyczne pliki idą raz, a
  kompresja w locie przyspiesza dokumenty, logi i bazy danych.
- **Prywatność**: ze zdjęć, filmów, muzyki i dokumentów w trakcie wysyłania
  znikają GPS, dane aparatu, autor i daty (pliki na dysku zostają nietknięte).
  Blokada aplikacji z Windows Hello, hasło do historii, ukrywanie adresu IP i
  okno niewidoczne dla programów nagrywających ekran.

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

Highlights: direct transfers at your connection's full speed with resume,
and a swarm mode where everyone who already has a piece passes it on;
post-quantum end-to-end encryption (ML-KEM-1024 + X25519, SPAKE2, AES-256-GCM
inside QUIC/TLS 1.3) with keys that rotate, safety numbers and optional
TPM-bound keys; friends you can send to without a code, with live
availability, a status with your own words, the game or music you're on, and
a profile picture; an end-to-end encrypted chat with friends (voice messages, pictures, reactions,
read receipts, disappearing messages) and group chats of up to 16 people
(members don't all need to be friends; edits, deletions and files to the whole
group) and group voice calls of up to 8, with no server in between; a gentle
sound and a popup in the corner of the screen when Tachyon is in the
background; end-to-end encrypted voice calls with echo suppression,
DeepFilterNet3 AI noise suppression running on your computer and Opus 1.6
with DRED for bad connections, your camera (up to 1080p),
shortcuts and push to talk that work in games,
showing whether they run directly or through a relay;
screen sharing in calls up to 4K at 60 fps with the computer's sound, encoded
by the graphics card in AV1 or H.264, lowering the resolution when the connection can't keep up
so motion stays smooth; remote control of a friend's shared screen with
their consent (a bar on top and Ctrl+Alt+Backspace stop it any time);
choosing files before downloading; sender approval, flagged risky and
disguised file types and an antivirus check; GPS, camera and author details
removed from photos, videos, music and documents as they are sent; an app
lock with Windows Hello, a history password, hiding your IP address and a
window hidden from screen recorders; identical files sent once and
on-the-fly compression.

This repository only hosts releases (installers and update files). Every
installer is signed for the built-in updater, and each release lists its
SHA-256 checksum.
