# Echo Shift — audyt przed wydaniem na Steam

Stan przeglądu przed wydaniem: 17 listopada 2026. Aktualizacja opisu projektu: 7 grudnia 2026. To ocena projektu i plan produkcyjny, nie potwierdzenie gotowości do publikacji.

## Co już ma Echo Shift

- Kampania ma samouczek i 29 etapów w pięciu rozdziałach. Wentylatory, para i kruche platformy pojawiają się stopniowo, a potem łączą się z lawą.
- Scena startowa jest już włączona na liście scen kompilacji Unity.
- Własnym wyróżnikiem jest przełączanie faz: wpływa na dostępność platform i rdzeni, a gracz może zrobić to podczas skoku.
- Powtórki mają cel dzięki rdzeniom, opcjonalnym wspomnieniom, gwiazdkom, czasom i zapisowi rekordów.
- Wynik etapu, animacja śmierci, muzyka tła, efekty dźwiękowe oraz animowana lawa są już w projekcie.
- Sekwencja lawy ma teraz napełnianie rur od wlotu do wylotu, ciągły wypływ ze strugami i kroplami oraz rozbryzg przy tafli; wzrost tafli szybu rozpoczyna się po uruchomieniu wypływu. Zmiany opisano w `CHANGELOG_PL.md`; wymagają jeszcze wizualnego sprawdzenia w Unity.
- W tej aktualizacji doszły sterowanie kontrolerem, nawigacja UI i listą poziomów kontrolerem, podpowiedzi reagujące na ostatnio używane urządzenie, suwaki muzyki i efektów, przełącznik pełnego ekranu oraz opcja wyłączenia drgań kamery. Ustawienia zapisują się lokalnie.

## Porównanie z podobnymi grami

| Gra | Co dobrze komunikuje i robi | Co warto przenieść do Echo Shift |
| --- | --- | --- |
| [Shovel Escape](https://store.steampowered.com/app/2145510/Shovel_Escape/) | Bezpośrednio konkuruje o fantazję ucieczki przed rosnącą lawą. Daje graczowi dodatkowy czasownik: rzucanie łopatą, przyczepianie się do niej i teleportację. Kryształy oraz czas motywują do kolejnych prób. | Faza Echa powinna wyraźnie zmieniać trasę i decyzje, a nie być tylko chwilowym włącznikiem platform. Warto dodać osobne wyzwania na czas i opcjonalne trasy skrótów. |
| [Backrooms Cats and Lava](https://store.steampowered.com/app/3015110/Backrooms_Cats_and_Lava/) | Łączy presję lawy z przesuwaniem skrzyń, więc gracz rozwiązuje zagadkę i jednocześnie ucieka. Strona wymienia też osiągnięcia Steam. | Echo Shift ma więcej rodzajów przeszkód, ale na razie jego główne działanie to skok i zmiana fazy. Poziomy powinny częściej wymagać świadomego użycia faz do otwarcia drogi lub stworzenia bezpiecznego momentu. |
| [VVVVVV](https://store.steampowered.com/app/70300/VVVVVV/) | Cała tożsamość gry opiera się na jednym łatwym do wyjaśnienia pomyśle: odwracaniu grawitacji zamiast skoku. Mechanika jest czytelna od pierwszej chwili, a styl i soundtrack są częścią rozpoznawalnej marki. | Echo Shift ma własny pomysł z dwiema fazami, ale interfejs i oprawa powinny mocniej pokazywać moment oraz skutek zmiany fazy. Trzeba też dopracować własną identyfikację wizualną i ścieżkę dźwiękową. |
| [Celeste](https://store.steampowered.com/app/504230/Celeste/) | Łączy precyzyjne sterowanie z ręcznie przygotowanymi wyzwaniami, sekretami i historią. Strona gry jasno obiecuje setki dopracowanych prób i tajemnice. | Rosnąca trudność Echo Shift działa na plus; do wydania trzeba przejść każdy etap z zewnętrznymi testerami, usunąć ślepe skoki i sprawdzić, czy fragmenty historii są dobrze wplecione w rytm rozgrywki. |

## Największe braki przed komercyjnym wydaniem

1. **Testy i sterowanie.** Kontroler działa w grze i menu, a wskazówki przełączają się między klawiaturą i kontrolerem. Nie ma jeszcze zmiany przypisań klawiszy ani ikon Steam Input dopasowanych do wszystkich urządzeń. Każdy poziom trzeba przejść po buildzie Windows i sprawdzić na Steam Decku. Steam zaleca pełny dostęp do wszystkich funkcji przez domyślną konfigurację kontrolera; w trybie Deck Verified wymaga również niewyświetlania podpowiedzi klawiaturowych podczas używania kontrolera. [Steam Input i wymagania Deck](https://partner.steamgames.com/doc/steamhardware/compat)

2. **Język.** Interfejs i fabuła są po polsku. Przed szerszą premierą warto przygotować co najmniej pełną wersję angielską: menu, samouczek, opisy poziomów, wspomnienia i napisy. Steam osobno oznacza języki strony sklepu oraz gry. [Lokalizacja na Steam](https://partner.steamgames.com/doc/store/localization)

3. **Oprawa i dźwięk.** Grafika, postać i dźwięki są w dużej mierze generowane w kodzie. To może być świadomy styl, ale trzeba go ujednolicić: dopracować sylwetkę bohaterki, tła rozdziałów, animacje, efekty przejścia fazy, miks głośności i pełną muzykę. Przed publikacją potrzebne są także własne logo, ikona, kapsuły sklepu, trailer i co najmniej pięć rzeczywistych zrzutów rozgrywki w wymaganym formacie. [Steam: zasoby graficzne](https://partner.steamgames.com/doc/store/assets), [wymagania zrzutów ekranu](https://partner.steamgames.com/doc/store/assets/standard)

4. **Steamworks.** W kodzie nie ma jeszcze integracji osiągnięć Steam, statystyk Steam ani konfiguracji Steam Cloud. Lokalne rekordy i ustawienia działają, ale ich synchronizacja między komputerami nie jest skonfigurowana. Osiągnięcia i Cloud są funkcjami opcjonalnymi, ale dobrze pasują do gwiazdek, sekretów i rekordów tej gry. [Osiągnięcia](https://partner.steamgames.com/doc/features/achievements), [Steam Cloud](https://partner.steamgames.com/doc/features/cloud)

5. **Proces wydania.** Trzeba przygotować finalny build, stronę sklepu, opis, ceny i materiały, a następnie wysłać osobno stronę oraz build do sprawdzenia. Steam wymaga, by strona Coming Soon była publiczna przez co najmniej dwa tygodnie przed wydaniem. [Lista wydawnicza Steam](https://partner.steamgames.com/doc/store/releasing)

## Kolejność prac zalecana przed premierą

- **P0 — stabilność:** kompilacja Windows x64, czyste uruchomienie na innym komputerze, pełny przebieg 30 poziomów oraz sprawdzenie śmierci, restartu, przejścia przez drzwi, zapisu i odzyskiwania fokusu UI.
- **P0 — czytelność gry:** testy z osobami, które wcześniej nie widziały projektu; poprawki skoków, ostrzeżeń o parze, kontrastu faz i tempa lawy na podstawie obserwacji.
- **P0 — prezentacja:** docelowa oprawa postaci i środowisk, własne logo, ikona, muzyka i miks efektów; przygotowanie zrzutów oraz trailera z prawdziwej gry.
- **P1 — dostępność i rynek:** pełne tłumaczenie angielskie, zmiana klawiszy, dopracowane menu kontrolera, regulacja rozmiaru tekstu i dodatkowe opcje łagodzące trudność.
- **P1 — funkcje Steam:** osiągnięcia za rozdziały, sekrety, rekordy i wyzwania; przeniesienie progresu do pliku, który można skonfigurować w Steam Cloud; konfiguracja Steam Input i kontrola Steam Deck.
- **P2 — powroty do gry:** duch najlepszego przebiegu, osobne wyzwania czasowe i skróty odblokowywane za mistrzowskie przejścia.

## Uczciwa ocena

Echo Shift ma już kompletny rdzeń gry i wystarczająco dużo zawartości, żeby przygotować wersję demonstracyjną do testów. Nie nazwałbym obecnego projektu gotowym do publikacji komercyjnej: brakuje sprawdzonego buildu, pełnej lokalizacji angielskiej, finalnej oprawy i materiałów sklepowych oraz integracji Steamworks. Ten dokument rozdziela rzeczy wykonane w kodzie od prac, które wymagają testów na urządzeniach, finalnych materiałów lub danych aplikacji Steamworks.
