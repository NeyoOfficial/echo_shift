# Dziennik zmian Echo Shift

## 11 grudnia 2026 — dopasowanie muzyki do zagrożenia lawą

- Zastąpiono autorskie syntezowane pętle muzyką tinytunatunes: eksploracyjną (90 BPM) i napięcia (112 BPM). Są to pełne utwory WAV, nie krótkie efekty tonowe.
- W miarę zbliżania się lawy eksploracyjna ścieżka płynnie cichnie, a szybsza, ciemniejsza pętla napięcia przejmuje podkład. Zmiana uwzględnia dystans postaci i moment rozpoczęcia wzrostu lawy.
- Dodano źródło i warunki licencji w `Inne/README.md`; kamera pozostaje bez zmian.

## 11 grudnia 2026 — sterowanie menu, muzyka i timer Echa

- Dodano nawigację po wszystkich menu, ekranach pauzy i podsumowania za pomocą WASD lub strzałek. Enter zatwierdza wybór, Esc cofa lub wznawia grę; suwaki ustawień można regulować lewo/prawo. Zachowano nawigację i zatwierdzanie kontrolerem.
- Dodano krótką fanfarę przy przejściu do kolejnego poziomu. Muzyka tła przyspiesza, a niski rytmiczny motyw narasta, gdy lawa zbliża się do postaci. Pozostawiono dźwięk śmierci lawowej i ukończenia kampanii.
- Wskaźnik fazy Echa pokazuje czas z dokładnością do dziesiątej sekundy; ostatnia sekunda wyróżnia się pulsującym kolorem ostrzegawczym.
- Zaktualizowano polską i angielską stronę projektu oraz opis sterowania w grze.

### Status

Zmiany zapisano w kodzie i dokumentacji. Projekt nie był uruchamiany w Unity w tej sesji, dlatego dźwięk, nawigacja i wygląd HUD-u wymagają potwierdzenia po imporcie lub uruchomieniu projektu.

## 7 grudnia 2026 — sekwencja i animacja wypływu lawy

- Dodano widoczne napełnianie kanałów magmą: aktywny strumień pojawia się po krótkim opóźnieniu i przesuwa się przez kolejne odcinki rur od wlotu do wylotu.
- Po dotarciu magmy do wylotu rury zaczynają stale odprowadzać ją do szybu. Wzrost głównej tafli lawy rozpoczyna się po rozpoczęciu tego wypływu.
- Urozmaicono wypływ: strumień faluje, jasne smugi poruszają się w dół, krople przyspieszają podczas spadania, a uderzenie w taflę tworzy szerszy rozbryzg i rozszerzające się fale.
- Kamera pozostaje przy dolnej części szybu podczas początkowej sekwencji, aby pokazać rury i ich wyloty.
- Przywrócono deklarację i inicjalizację `startY`, których brak powodował błąd kompilacji `CS0103`.
- Zaktualizowano polskie opisy projektu, listę materiałów GDD i informację w audycie wydania Steam.

### Status

Zmiany kodu i dokumentacji zapisano w projekcie. Animacja wymaga jeszcze sprawdzenia wizualnego w Unity; ten wpis nie oznacza potwierdzenia działania w uruchomionej grze ani gotowości wydania.
