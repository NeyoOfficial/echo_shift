# Echo Shift

Echo Shift to dwuwymiarowa gra platformowo-logiczna tworzona w Unity 6. Gracz przełącza się między Materią a Echem, wspina się przez szyb i ucieka przed rosnącą lawą.

## Zawartość

- Samouczek i 29 poziomów kampanii w pięciu rozdziałach.
- Platformy i rdzenie zależne od fazy; przełączenie można wykonać w powietrzu.
- Rosnąca lawa, wentylatory, wyrzuty pary i kruche platformy.
- Opcjonalne rdzenie bonusowe i fragmenty historii, cztery oceny gwiazdkowe, rekordy czasu oraz ekran podsumowania etapu.
- Menu: WASD lub strzałki do nawigacji, Enter do zatwierdzania i Esc do cofania lub wznowienia; klawiatura i kontroler obsługują też listę poziomów.
- Muzyka tła, fanfary przy rozpoczęciu następnego poziomu, sygnał śmierci oraz narastająca warstwa napięcia, która przyspiesza, gdy lawa zbliża się do postaci.
- Licznik czasu pozostałego w fazie Echa z pulsującym ostrzeżeniem w ostatniej sekundzie.
- Osobne suwaki muzyki i efektów, tryb pełnoekranowy i możliwość wyłączenia drgań kamery.
- Grafika 2D przygotowana dla Full HD i QHD (2560 × 1440), z lekkimi sprite'ami i statycznym tłem zamiast kosztownych świateł czasu rzeczywistego.

## Sekwencja lawy

Na początku poziomu kanały są widoczne, ale nie wypełnia ich jeszcze aktywny strumień. Po krótkiej chwili magma zaczyna przesuwać się przez rury od wlotu do wylotu. Gdy dociera do otworów, wylewa się z nich nieprzerwanym, falującym strumieniem. W spadku widać jasne smugi i krople przyspieszające pod wpływem grawitacji; przy tafli rozbryzgują się na boki i tworzą rozszerzające się fale. Dopiero po rozpoczęciu wylewania zaczyna podnosić się główna tafla lawy w szybie.

Muzyka eksploracyjna i napięcia pochodzi z loopów tinytunatunes opisanych w licencji w katalogu `Inne/`. Gdy lawa zbliża się do gracza, gra płynnie przechodzi z wolniejszego loopu exploration (90 BPM) do szybszego loopu tension (112 BPM). Pozostałe efekty są generowane w skrypcie gry.

## Uruchomienie

1. Pobierz plik `EchoShiftUnity.zip` z głównego katalogu repozytorium i rozpakuj go.
2. Otwórz folder `EchoShiftUnity` z rozpakowanego archiwum w Unity Hub. Zawiera `Assets`, `Packages` i `ProjectSettings`.
3. Użyj Unity `6000.6.8f1`.
4. Otwórz `Assets/Scenes/EchoShift.unity` i naciśnij Play.

Wersja gry startuje w 1920 × 1080; tryb pełnoekranowy wykorzystuje natywną rozdzielczość monitora.

Scena znajduje się na liście scen kompilacji. Jeśli trzeba ją odtworzyć, wybierz w Unity `Echo Shift > Create Demo Scene`.

## Struktura repozytorium

- `EchoShiftUnity.zip` — kompletny projekt Unity wraz z materiałami do GDD w folderze `Inne/`.
- `Assets/Resources/Audio/` — loop exploration i loop tension tinytunatunes (WAV).
- `README_PL.md` — szczegółowy opis gry i sterowania.
- `CHANGELOG_PL.md` — polski dziennik ostatnich zmian.
- `STEAM_RELEASE_AUDIT_PL.md` — porównanie podobnych gier i lista braków przed wydaniem.

Archiwum zawiera foldery `Assets/`, `Packages/`, `ProjectSettings/` i `Inne/`. Jeśli klonujesz repozytorium do dalszej pracy, zainstaluj Git LFS i uruchom `git lfs install` przed pobraniem dużych plików.

## Stan projektu

Repozytorium zawiera pełny projekt Unity, ale nie jest to jeszcze wydanie komercyjne. Brakuje m.in. integracji Steamworks, finalnych materiałów sklepowych, pełnej lokalizacji angielskiej i sprawdzonego buildu na docelowych urządzeniach. Szczegóły są w `STEAM_RELEASE_AUDIT_PL.md`.
