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

- Wysyła pliki i całe foldery z komputera na komputer, bez limitu rozmiaru.
  Przerwany odbiór wznawia się od miejsca przerwania.
- **Ukrywa Twój adres IP**: domyślnie wszystko idzie przez serwer pośredniczący,
  który nie odczyta treści, więc ani znajomy, ani obcy nie zobaczy Twojego
  adresu. Osobom, którym ufasz, możesz pozwolić na szybsze połączenie
  bezpośrednie, a w tej samej sieci komputery łączą się prosto ze sobą.
- **Szyfrowanie end-to-end odporne na komputery kwantowe**: ML-KEM-1024 + X25519,
  SPAKE2, AES-256-GCM, wewnątrz QUIC/TLS 1.3. Klucze zmieniają się przy każdym
  połączeniu i w trakcie długich połączeń, więc wykradziony klucz szybko
  przestaje działać.
- **Ochrona prywatności**: numery bezpieczeństwa do porównania ze znajomym
  (wiesz, że nikt się nie podszywa), opcjonalne hasło do historii i blokada
  aplikacji przez Windows Hello.
  Odebrane zdjęcia są przekodowywane w bezpiecznym kodzie, a z wysyłanych
  znika lokalizacja GPS i inne metadane. Gdy ktoś skopiuje Twoje klucze,
  Tachyon to wykryje i zablokuje znajomość, aż sparujecie się ponownie.
- **Sprawdzony atakami**: Tachyon był atakowany w zamkniętym laboratorium
  (podsłuch, podmiana i powtarzanie pakietów, złośliwy serwer) i przejrzany
  przez niezależnych recenzentów; wszystko, co znaleźli, jest poprawione.
- **Znajomi**: raz parujecie komputery, potem wysyłacie sobie pliki bez kodu.
  Widać, kto jest dostępny, jego status (Dostępny, Zaraz wracam, Nie
  przeszkadzać) z własnym opisem i zdjęcie profilowe. Strona Znajomi pokazuje,
  kto jest teraz aktywny i kto rozmawia, a obok grupy i ostatnie transfery.
  Status na żywo jak w Discordzie: w co ktoś gra i jak długo, czego słucha,
  a gdy zniknie, czy wyłączył komputer, czy go uśpił.
- **Czat ze znajomymi**, szyfrowany end-to-end: wiadomości głosowe, zdjęcia, reakcje, potwierdzenia
  przeczytania, znikające wiadomości. Gdy Tachyon jest w tle, o nowej wiadomości
  mówi delikatny dźwięk i okienko w prawym dolnym rogu ekranu.
- **Grupy**: czat w kilka osób (do 16) i rozmowy głosowe (do 8) bez serwera, z odpowiedziami, zdjęciami,
  wiadomościami głosowymi, reakcjami, edycją i usuwaniem oraz plikami do całej grupy.
  Członkowie nie muszą być znajomymi między sobą: wiadomość idzie przez innych
  członków, podpisana podwójnym podpisem (Ed25519 + post-kwantowy ML-DSA-65),
  więc nikt po drodze jej nie zmieni ani nie podrobi.
- **Serwery z kanałami** (do 100 osób): kanały otwarte i prywatne, role,
  moderatorzy, zaproszenia kodem lub QR, wzmianki i reakcje. Serwer stoi na Twoim
  komputerze albo na innym, zawsze włączonym, i niczego nie potrafi przeczytać:
  przechowuje same szyfrogramy, a kluczy nie ma. Prywatnego kanału nie przeczyta
  nawet właściciel serwera, jeśli nie jest do niego dodany.
- **Rozmowy głosowe i kamera**, szyfrowane end-to-end: redukcja echa i szumów,
  także redukcja szumów AI (RNNoise na Twoim komputerze: wentylator, klimatyzacja, klawiatura),
  obraz z kamery w jakości do 1080p, dzwonek i odbieranie z okienka, gdy
  Tachyon jest w zasobniku. Skróty do wyciszania i mówienie z wciśniętym
  klawiszem działają w całym Windows, także w grze.
- **Udostępnianie ekranu w rozmowie**, do 4K i 60 klatek na sekundę, z dźwiękiem
  z komputera: cały ekran albo jedno okno. Obraz koduje karta graficzna, a gdy
  łącze nie nadąża, Tachyon zmniejsza rozdzielczość, żeby ruch pozostał płynny.
- **Sterowanie komputerem znajomego** (jak w AnyDesku): za zgodą osoby, która
  udostępnia ekran, możesz używać jej myszy i klawiatury. Pasek u góry ekranu
  i skrót Ctrl+Alt+Backspace pozwalają przerwać to w każdej chwili.
- Wygląd w stylu komunikatora: pasek z rozmowami i znajomymi, lista rozmów,
  panel z mikrofonem i słuchawkami. Wygodny także na dużym monitorze i na pół
  ekranu, z regulowanym rozmiarem interfejsu.
- Przed pobraniem widzisz listę plików i odznaczasz to, czego nie chcesz.
- Nadawca zatwierdza urządzenie, które wpisało kod, programy i skrypty są
  oznaczone, a odebrane pliki sprawdza Microsoft Defender.
- Kompresja w locie przyspiesza dokumenty, logi, bazy danych i nieskompresowane
  pliki gier; przy wolnym łączu kompresuje mocniej. Identyczne pliki w folderze
  idą tylko raz. Przed wysłaniem Tachyon mówi, ile zaoszczędzi i ile to potrwa.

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

Highlights: transfers of any size with resume; your IP address hidden from the
other side unless you let someone connect directly (by default everything goes
through a relay that can't read it, and computers in the same network connect
straight to each other);
post-quantum end-to-end encryption (ML-KEM-1024 + X25519, SPAKE2, AES-256-GCM
inside QUIC/TLS 1.3, with keys that move on every session and during long
links); safety numbers to check a friend's device, an optional history
password and an app lock with Windows Hello, received pictures re-encoded in memory-safe code and location
data removed from pictures you send; tested by attacks in a closed lab and
by independent reviewers, with every finding fixed; friends you can send to without a code (a friends home that shows who is active and who is in a call), with live
availability, a status with your own words, the game they play or the music they listen to, and a profile picture; an end-to-end encrypted chat with friends (voice messages, pictures, reactions,
read receipts, disappearing messages) and group chats of up to 16 people
and group voice calls of up to 8 (members need not be paired with each other: messages travel through other members, signed with Ed25519 + post-quantum ML-DSA-65), with no server in between; servers with open and private channels for up to 100
people, run on your own computer or on one that is always on, which stores only
ciphertext and holds no keys; with a gentle sound and a popup in the
corner of the screen when Tachyon is in the background; end-to-end encrypted
voice calls with echo and noise suppression (also AI noise suppression, RNNoise, on your computer), your camera (up to 1080p),
shortcuts and push to talk that work in games;
screen sharing in calls up to 4K at 60 fps with the computer's sound, encoded
by the graphics card, lowering the resolution when the connection can't keep up
so motion stays smooth; remote control of a friend's shared screen with
their consent (a bar on top and Ctrl+Alt+Backspace stop it any time);
choosing files before downloading; sender approval, flagged
risky file types and a Microsoft Defender check; on-the-fly compression
(stronger when the connection is slow), identical files sent only once, and a
look before sending that says what it will save and how long it will take.

This repository only hosts releases (installers and update files). Every
installer is signed for the built-in updater, and each release lists its
SHA-256 checksum.
