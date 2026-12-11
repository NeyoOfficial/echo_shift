# ECHO SHIFT

Echo Shift to platformowo-logiczna gra 2D na Unity 6. Wspinasz się przez szyb wentylacyjny, przełączasz fazy świata i uciekasz przed rosnącą lawą. Kampania zawiera samouczek oraz 29 etapów w pięciu rozdziałach.

## Pobranie i uruchomienie

Pobierz aktualne archiwum projektu z [GitHub Releases](https://github.com/NeyoOfficial/echo_shift/releases/tag/project-archive-2026-12-11): [EchoShiftUnity.zip](https://github.com/NeyoOfficial/echo_shift/releases/download/project-archive-2026-12-11/EchoShiftUnity.zip) (44,2 MB). Archiwum zawiera kompletny projekt Unity; plik ZIP w głównym katalogu repozytorium jest starszą kopią.

1. Rozpakuj archiwum i dodaj folder projektu `EchoShiftUnity` w Unity Hub. Zawiera `Assets`, `Packages` i `ProjectSettings`.
2. Użyj Unity `6000.6.8f1`.
3. Otwórz `Assets/Scenes/EchoShift.unity` i naciśnij Play.
4. Jeśli scena nie istnieje, wybierz z menu Unity `Echo Shift > Create Demo Scene`.

## Sterowanie

- W menu i na ekranach wyników: `WASD` lub strzałki — nawigacja, `Enter` — wybór, `Esc` — powrót lub wznowienie. W ustawieniach `A/D` i strzałki lewo/prawo zmieniają wartość suwaka.
- `A` / `D` lub strzałki — ruch.
- `Spacja`, `W` lub strzałka w górę — skok; przytrzymaj, by skoczyć wyżej.
- `Q` — aktywuj Echo na 3,8 sekundy; naciśnij ponownie, by wrócić do Materii.
- `R` — restart poziomu; `Esc` — pauza.
- Kontroler: lewy drążek lub krzyżak — ruch i menu, dolny przycisk — skok i wybór, lewy — Echo, wschodni — powrót, `Start` — pauza.

## Mechaniki i zawartość

Przełączanie faz odsłania platformy Echo i pozwala zbierać rdzenie tylko w ich właściwej fazie. Złoty rdzeń jest opcjonalny i daje dodatkową ocenę. HUD pokazuje rdzenie oraz odliczanie pozostałego czasu fazy Echo. Przybliżająca się lawa zwiększa presję i zmienia muzykę na szybszy, napięciowy loop.

Po etapie pojawia się podsumowanie z rdzeniami, wspomnieniem, czasem, zgonami, gwiazdkami i rekordem; można wybrać następny poziom, powtórkę albo menu. Śmierć w lawie poprzedza krótka animacja postaci. Muzyka zawiera dwa loopy WAV skomponowane przez tinytunatunes, a przejściom poziomów i śmierci towarzyszą osobne efekty dźwiękowe.

Grafika 2D wykorzystuje atlas postaci 1024 × 704 i teksturę tła 2048 × 2048. Domyślna rozdzielczość builda to 1920 × 1080; w trybie pełnoekranowym używana jest rozdzielczość monitora, w tym QHD. Rendering korzysta z lekkich sprite'ów bez kosztownych świateł czasu rzeczywistego i post-processingu.
