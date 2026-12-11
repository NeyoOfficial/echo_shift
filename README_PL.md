# ECHO SHIFT

Echo Shift to platformowo-logiczna gra 2D na Unity 6. Wspinasz się przez szyb wentylacyjny, przełączasz fazy świata i uciekasz przed lawą w kampanii złożonej z samouczka oraz 29 etapów podzielonych na pięć rozdziałów.

## Uruchomienie

1. Pobierz `EchoShiftUnity.zip` z głównego katalogu repozytorium i rozpakuj archiwum.
2. Otwórz w Unity Hub folder `EchoShiftUnity` z rozpakowanego archiwum. Zawiera `Assets`, `Packages` i `ProjectSettings`.
3. Użyj Unity `6000.6.8f1`.
4. Otwórz `Assets/Scenes/EchoShift.unity` i naciśnij Play.
5. Jeśli scena nie istnieje, wybierz z menu Unity `Echo Shift > Create Demo Scene`.

Grafika 2D korzysta z atlasu postaci 1024 × 704 i kafla tła szybu 2048 × 2048, a kształty elementów gry są składane z lekkich sprite'ów. Projekt nie wymaga zewnętrznych pakietów graficznych ani plików audio. Sterowanie klawiaturą i UI korzystają z pakietu Input System 1.20.1 oraz UGUI; Unity pobiera je z zależności projektu.

Domyślna rozdzielczość builda to 1920 × 1080. W trybie pełnoekranowym gra korzysta z rozdzielczości monitora, więc obsługuje także QHD (2560 × 1440). Animacja opiera się na sprite'ach i teksturze 2K; nie używa kosztownych świateł czasu rzeczywistego ani post-processingu. Cel 60 kl./s i maksymalnie 2× MSAA zmniejszają obciążenie GPU.

## Sterowanie

- W menu i na ekranach wyników: `WASD` lub strzałki — nawigacja, `Enter` — wybór, `Esc` — powrót lub wznowienie. W ustawieniach `A/D` i strzałki lewo/prawo zmieniają wartość suwaka.
- `A` / `D` lub strzałki: ruch
- `Spacja`, `W` lub strzałka w górę: skok (przytrzymaj, by skoczyć wyżej)
- `Q`: aktywuj Echo na 3,8 sekundy; Q ponownie wraca do Materii (zmieniaj fazę w locie)
- `R`: restart bieżącego poziomu
- `Esc`: pauza / powrót do gry
- Kontroler: lewy drążek lub krzyżak — ruch i nawigacja menu, dolny przycisk — skok i wybór, lewy przycisk — Echo, wschodni — powrót, `Start` — pauza. Lista poziomów działa z klawiatury i kontrolera, a podpowiedzi przełączają się na ostatnio używane urządzenie.

W menu **Ustawienia** można osobno zmienić głośność muzyki i efektów, przełączyć tryb pełnoekranowy oraz wyłączyć drgania kamery. Ustawienia zapisują się lokalnie.

Po zaliczeniu etapu pojawia się podsumowanie: rdzenie obowiązkowe i bonusowe, wspomnienie, czas względem celu, zgony, gwiazdki oraz informacja o rekordzie. Gracz wybiera następny poziom, powtórkę albo menu. Po kontakcie z lawą postać tonie przez krótką animację z czerwonymi znakami X zamiast oczu, a dopiero później pokazuje się ekran końca próby. Muzyka korzysta z dwóch loopów WAV skomponowanych przez tinytunatunes: eksploracyjnego 90 BPM i napięcia 112 BPM. Przybliżająca się lawa płynnie wycisza pierwszy loop i wprowadza szybszą ścieżkę zagrożenia. Fanfary przy przejściu poziomu oraz dźwięk śmierci są osobnymi efektami.

Złoty rdzeń jest opcjonalny. Zbierz go, by zdobyć ocenę za wszystkie rdzenie.

Echo od razu odsłania i uruchamia fioletowe platformy. Rdzenie niewłaściwej fazy są widoczne jako przygaszone podpowiedzi, a można je zebrać tylko w wymaganej fazie. HUD pokazuje liczbę rdzeni i postęp na osobnych, świetlnych znacznikach. Licznik przy pasku Echa odmierza pozostałe sekundy, a ostatnią sekundę podkreśla pulsujący kolor ostrzegawczy. Aby zmienić fazę bez utraty podłoża, skocz i naciśnij Q w locie. Echo nie zużywa energii, ale wygasa po 3,8 sekundy. Poza tym w Echo postać nabiera jasnoniebieskiego blasku, a przejściu towarzyszy fala świetlna i krótki dźwięk syntezatora.

## Samouczek i poziomy

Gra zaczyna się samouczkiem, który uczy ruchu, skoku, zmiany fazy i zbierania rdzeni. Kampania ma pięć rozdziałów: próbę Echa, korytarze wiatru, komory parowe, pękający szyb i serce reaktora. Nowe zagrożenia są najpierw wprowadzane osobno, a w ostatnim rozdziale występują razem.

- **Rozdział I** — podstawowe skoki, fazy i ruchome platformy.
- **Rozdział II** — turbiny wpychają gracza w bok podczas skoku.
- **Rozdział III** — wyrzuty pary zapowiada migająca lampka.
- **Rozdział IV** — kruche platformy zapadają się po krótkim ostrzeżeniu i odrastają po chwili.
- **Rozdział V** — połączenie wszystkich zagrożeń w końcowej ucieczce.

Menu wyboru zawiera wszystkie 30 etapów. Każdy ukończony etap może zdobyć do czterech gwiazdek: za ukończenie, zebranie wszystkich rdzeni (w tym złotego bonusowego), pobicie czasu docelowego oraz przejście próby bez śmierci. Zapisuje się najlepsza ocena i najlepszy czas.

Sześć opcjonalnych fragmentów pamięci odsłania historię awarii reaktora i protokołu ECHO. Zebrane wpisy można odczytać ponownie w **Archiwum Echa** w menu. Komplet wspomnień odblokowuje pełne zakończenie.

1. **Samouczek** — bezpieczna nauka ruchu, skoku, Echa i zbierania rdzeni.
2. **Poziomy 01–05** — szerokie platformy, pierwsze rdzenie i podstawy ruchomych podestów.
3. **Poziomy 06–11** — turbiny i podmuchy wiatru.
4. **Poziomy 12–17** — cykliczne wyrzuty pary.
5. **Poziomy 18–23** — kruche platformy i dalsza eskalacja trudności.
6. **Poziomy 24–29** — połączenie wentylatorów, pary, kruchych platform i lawy.

Na początku poziomu kanały są widoczne, ale magma jeszcze przez nie nie płynie. Po krótkiej chwili zaczyna wypełniać rury od wlotu do wylotu; gdy dotrze do otworów, wylewa się z nich ciągłym, falującym strumieniem. W locie pojawiają się jasne smugi i krople przyspieszające podczas spadania. Przy tafli strumień rozbryzguje się na boki i tworzy rozszerzające się fale. Dopiero po rozpoczęciu wypływu zaczyna podnosić się główna tafla lawy w szybie. Jej poziom rośnie dalej i może zalać rury. Restart przywraca lawę, platformy, rdzenie i postać. Podpowiedzi mają duży kontrastowy panel; postać ma animacje biegu, skoku, spadania, lądowania i oddechu.

Przy drzwiach zawsze znajduje się stabilna platforma, która nie znika po zmianie fazy. Aby zaliczyć etap, wskocz z niej przez bramę tak, by środek postaci znalazł się w środku otworu. Samo muśnięcie go głową ani wycofanie się nie uruchomi następnego poziomu; postać może zatrzymać się w przejściu.

Lawa pojawia się od dołu z krótkim, płynnym narastaniem tempa. Gdy tafla się podnosi, strugi z kanałów stopniowo wlewają się do szybu. Krople opadają wzdłuż strug, rozpryskują się i tworzą kręgi na powierzchni. Tafla faluje, mieni się i wypuszcza bąble oraz żar; wraz ze wzrostem poziomu zalewa rury.

Platformy tej samej fazy są układane naprzemiennie po lewej i prawej stronie szybu, bez pionowych kolumn blokujących drogę. Mają też kolizję jednostronną: postać może przebić się przez nie od spodu, a wylądować na nich od góry. Na platformach ruchomych postać jedzie razem z ich ruchem.

## Struktura kodu

- `EchoShiftGame.cs` — stany gry, zmiany faz, interfejs, menu, pauza, przejścia i syntezowane efekty dźwiękowe.
- `PlayerController2D.cs` — ruch, skok, wykrywanie podłoża i animacje postaci.
- `PhasePlatform.cs` — widoczność, kolizja i ruch platform zależny od fazy.
- `EchoLevelBuilder.cs` — budowanie samouczka i 29 poziomów kampanii o rosnącej trudności, komory, platform, rdzeni i wyjścia.
- `EchoWorldObjects.cs` — animowana lawa i rury, rdzenie, brama, efekt fali.
- `EchoHazards.cs` — rozstawianie zagrożeń i sześć wpisów fabularnych.
- `WindFanHazard.cs`, `SteamVentHazard.cs`, `FragilePlatform.cs` — zachowanie nowych przeszkód.
- `EchoMemoryFragment.cs` — zbieranie opcjonalnych wspomnień.
- `EchoArt.cs` — obsługa atlasu postaci i tekstury szybu oraz tworzenie lekkich poświat i kryształów.
- `Assets/Resources/EchoArt/` — atlas postaci 1024 × 704 i kafel industrialnego szybu 2048 × 2048.
- `Assets/Resources/Audio/` — loop exploration i loop tension w formacie WAV, przełączane płynnym crossfadem.
- `Assets/Editor/EchoShiftSceneBuilder.cs` — tworzenie sceny startowej z menu Unity.

Główne pliki logiki gry znajdują się w `Assets/Scripts`.

Ostatnie zmiany i ich status opisuje [CHANGELOG_PL.md](CHANGELOG_PL.md). Sekwencję napływu lawy warto jeszcze obejrzeć w edytorze Unity po imporcie projektu, ponieważ efekt wizualny nie był potwierdzony na uruchomionej grze.

## Przygotowanie do Steam

Porównanie z podobnymi grami, ocenę stanu projektu i uporządkowaną listę prac przed premierą znajdziesz w [STEAM_RELEASE_AUDIT_PL.md](STEAM_RELEASE_AUDIT_PL.md). Projekt nie zawiera jeszcze integracji Steamworks ani finalnych materiałów sklepowych.
