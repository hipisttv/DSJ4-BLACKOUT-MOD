<p align="center"><img src="docs/images/banner.jpg" alt="Deluxe Ski Jump 4 - BLACKOUT MOD"></p>

# DSJ4 BLACKOUT MOD

> [!IMPORTANT]
> # ✅ Działa na grze 1.13.2 i 1.13.1
> **DSJ4 BLACKOUT MOD 2.1.1 działa zarówno na najnowszej wersji gry 1.13.2, jak i na 1.13.1.**
> Nie musisz nic zmieniać ani cofać gry — zainstaluj mod na tej wersji, którą masz.

Nieoficjalny mod do **Deluxe Ski Jump 4** (wersja gry 1.13.2, 1.13.1 i 1.13.0): telewizyjny HUD z własnym edytorem, nowe menu,
własny styl lotu skoczków, zasady wiatru i belki jak w Pucharze Świata, własna tablica
na belce, paczki tekstur z cyfrowymi bandami reklamowymi, intro wideo, powtórka TV i kamera swobodna, komentarz dźwiękowy,
rekordy życiowe, pełne statystyki zawodów, ceremonia na podium i osobny program z trybem menedżerskim. Każdą część włączasz i wyłączasz osobno w launcherze.

> [!WARNING]
> **Od wersji 1.7.2 z włączonym modem gra nie ma trybu online** (szczegóły: [Gra online](#gra-online)).

Mod nie zawiera plików gry — potrzebna jest Twoja kopia DSJ4.

> [!TIP]
> **Nowość w 2.1.0:** duża aktualizacja [DSJ4 BLACKOUT MANAGER](#dsj4-blackout-manager) i nowe postacie na podium.

**[Pobierz najnowszą wersję](../../releases/latest)**

## Spis treści

- [Instalacja](#instalacja)
- [Launcher](#launcher)
- [DSJ4 BLACKOUT MANAGER](#dsj4-blackout-manager)
- [HUD transmisji i edytor HUD](#hud-transmisji-i-edytor-hud)
- [Menu moda](#menu-moda)
- [Styl lotu](#styl-lotu)
- [Tablica na belce](#tablica-na-belce)
- [Tekstury i bandy reklamowe](#tekstury-i-bandy-reklamowe)
- [Wiatr i belka](#wiatr-i-belka)
- [Intro wideo](#intro-wideo)
- [Kamera i powtórka](#kamera-i-powtórka)
- [Podium](#podium)
- [Tryb nauki](#tryb-nauki)
- [Dźwięki](#dźwięki)
- [Statystyki](#statystyki)
- [Rekordy i następny zawodnik](#rekordy-i-następny-zawodnik)
- [Gra online](#gra-online)
- [Licencja](#licencja)

## Instalacja

1. Pobierz `DSJ4-BLACKOUT-MOD-<wersja>-setup.exe` z zakładki **[Releases](../../releases)** i uruchom.
2. Wskaż folder gry — ten, w którym jest `DSJ4.exe`.
3. Uruchom grę raz z modem. Mod przygotuje potrzebne pliki (np. model skoczka do edytora stylu lotu).
4. Ustawienia zmieniasz w programie **DSJ4 BLACKOUT MOD** (menu Start albo skrót na pulpicie).

**Ostrzeżenie Windows.** Pliki nie są podpisane cyfrowo, więc przy pierwszym uruchomieniu Windows SmartScreen
może pokazać „System Windows ochronił ten komputer”. Kliknij **Więcej informacji → Uruchom mimo to**.

**Uprawnienia.** Instalator ustawia grę i programy moda tak, żeby działały jako administrator, i nadaje prawo
zapisu do folderu `DSJ4Mod` — gra zwykle stoi w `Program Files`, a mod zapisuje tam ustawienia, log i pliki
wypakowane z gry.

**Aktualizacja.** Uruchom instalator nowszej wersji — ustawienia i Twoje projekty HUD zostają.

**Wersja ZIP.** Wypakuj całą zawartość do folderu gry. Jeśli gra jest w `Program Files`, nadaj użytkownikom
prawo „Modyfikacja” do folderu `DSJ4Mod` (Właściwości → Zabezpieczenia) — launcher ostrzeże, gdy go brakuje.

**Odinstalowanie.** Przez „Aplikacje” w Windows albo — przy wersji ZIP — usuń `dinput8.dll` i folder `DSJ4Mod`.

## Launcher

<p align="center"><img src="docs/images/launcher-mod.jpg" width="900" alt="Launcher - zakładka Mod"></p>

Zakładka **Mod** włącza i wyłącza cały mod i każdą jego część osobno:

| Przełącznik | Co robi | Kiedy działa zmiana |
|---|---|---|
| **Mod włączony** | Wyłączony: gra startuje bez żadnych zmian, tak jak bez moda. | po ponownym uruchomieniu gry |
| **HUD transmisji** | Grafiki jak w telewizji zamiast HUD-u gry (projekt z edytora HUD). | po ponownym uruchomieniu gry |
| **Wygląd menu** | Funkcja eksperymentalna, domyślnie wyłączona: nowe menu, czcionka i tła ekranów (zakładka *Menu*). | od następnego ekranu gry |
| **Styl lotu** | Własna sylwetka skoczków (zakładka *Styl lotu*). | od razu |
| **Tablica na belce** | Własna grafika na tablicy przy belce (zakładka *Tablica na belce*). | od następnej skoczni |
| **Intro wideo** | Własny film po wczytaniu skoczni (zakładka *Intro*). | od następnej skoczni |
| **Wiatr i belka – przeliczniki** | Zmienny wiatr, przeliczniki, jury albo ręczna zmiana belki, korytarz (zakładka *Wiatr i belka*). | od następnego skoku |
| **Rekordy i następny zawodnik** | Rekordy życiowe skoczków i następny zawodnik — dane dla HUD-u. | po ponownym uruchomieniu gry |

Wszystko mieści się na jednym ekranie — stąd uruchomisz też grę, edytor HUD i otworzysz folder moda. Z włączonym modem
gra nie ma trybu online (patrz [Gra online](#gra-online)).

**Aktualizacje.** Launcher przy starcie sprawdza, czy na GitHubie jest nowsza wersja moda, i tylko o niej informuje.
Możesz zaktualizować od razu albo odłożyć to przyciskiem *Później*. Ustawienia i projekty HUD zostają. Bez internetu launcher
i mod działają normalnie.

## DSJ4 BLACKOUT MANAGER

Osobny program instalowany razem z modem: tryb menedżerski w skokach narciarskich.

- **Twoja kadra** — prowadzisz jedną wybraną reprezentację: powołania, treningi, tunel aerodynamiczny, sprzęt, sztab, finanse,
  zarząd, media i kibice.
- **Składy i kwoty** — zgłaszasz skład na każdy wyjazd, a kwoty startowe, grupa krajowa i kwalifikacja olimpijska liczą się
  według zasad FIS.
- **Zdrowie** — kontuzje, zagrożeni zawodnicy i powroty do skakania.
- **Świat skoków** — ekran każdego kraju, rekordy życiowe i krajowe, rynek pracy trenerów, galeria trofeów.
- **Prawdziwi skoczkowie i trenerzy** — kariera startuje wiosną 2026, a kalendarz obejmuje Letnie Grand Prix i zimę.
- **Konkursy** — symulujesz je albo sam oddajesz skoki swoich zawodników w DSJ4. Z gniazda trenerskiego puszczasz ich
  chorągiewką.
- **Historia** — archiwum wyników od pierwszych igrzysk ze skokami i rekordy skoczni, osobno zimowe i letnie.

**Pierwsze uruchomienie.** Najpierw uruchom raz grę z modem, potem managera: przyciskiem w launcherze albo skrótem.

## HUD transmisji i edytor HUD

<p align="center"><img src="docs/images/gra-hud.jpg" width="900" alt="HUD transmisji w grze - zawodnik na rozbiegu"></p>

<p align="center"><img src="docs/images/hud-wynik.jpg" width="900" alt="HUD - wynik skoku"></p>

HUD transmisji zastępuje HUD gry grafikami w stylu telewizyjnym. Wygląd projektujesz w **edytorze HUD**
(`DSJ4HudEditor.exe`), a gra rysuje go dokładnie tak jak podgląd w edytorze. Zapis w edytorze trafia
do uruchomionej gry od razu — bez restartu.

<p align="center"><img src="docs/images/edytor-hud-belka.jpg" width="900" alt="Edytor HUD - zawodnik na belce"></p>

**Sceny.** Każdy element należy do sceny: tryb zawodów (indywidualne, drużynowe / Super Team, KO), seria
i moment skoku (na belce, w locie, po lądowaniu). W drużynówkach 1. seria ma osobną scenę dla 1. grupy, w której
drużyny nie mają jeszcze miejsca ani punktów. Elementy „we wszystkich scenach” (np. logo TV) widać zawsze.
Jeśli projekt nie ma żadnych elementów dla danego trybu i serii, w grze zostaje oryginalny HUD gry.

**Elementy** (przycisk *+ Dodaj element*):

<p align="center"><img src="docs/images/edytor-hud-dodaj.jpg" width="900" alt="Edytor HUD - dodawanie elementów"></p>

- teksty z danymi z gry: zawodnik, kraj, numer, odległość, punkty, miejsce, belka, prędkość, skocznia, wynik
  „to beat” (do prowadzenia, także na bieżąco z przelicznikami), rekordy, następny zawodnik i wiele innych;
- grafiki PNG, JPG i SVG, animacje GIF i filmy MP4, prostokąty i kształty z zaokrągleniami, gradientami i obrysem;
- flagi zawodnika, drużyny i sędziów, portrety skoczków (`HUD\<projekt>\portraits\Imię NAZWISKO.png`);
- światła startowe (jedno światło zmieniające kolor albo trzy osobne);
- wiatr: strzałka, strzałka 3D i płynące smugi z innym kolorem, gdy wiatr wychodzi poza korytarz (przy włączonym
  korytarzu wiatru); smugi mogą być też własnym PNG albo filmem MP4 / GIF;
- noty sędziów z krajami — odrzucona najwyższa i najniższa nota może być przekreślona albo przygaszona;
- nota skoczka (punkty tego skoku) i nota drużyny (suma drużyny w konkursie) — także w drużynówkach;
- **Next 5** — pięciu kolejnych zawodników z listy startowej, i **TOP5** — bieżąca klasyfikacja konkursu
  (zawodnicy albo drużyny z punktami), jako gotowe elementy w *+ Dodaj element*;
- elementy widoczne tylko przy dodatnim, ujemnym albo zerowym przeliczniku (wiatr 0.0 i belka bez zmiany) —
  projekt bez elementów „przy zerowym” pokazuje przy 0.0 te „przy dodatnim”.

**Teksty** — odstęp między literami, wielkość liter dla całego tekstu albo każdego wyrazu osobno („Pierwsza Wielka”),
pogrubienie wybranych wyrazów i skróty imienia i nazwiska zawodnika (np. „K. STOCH”, „Kamil S.”, samo nazwisko —
a z „Pierwsza Wielka” „K. Stoch”).

**Grupy** — zaznaczone elementy łączysz w grupę (*Grupuj*, Ctrl+G), która przesuwa się i skaluje razem.
Grupę możesz zapisać w **Moich grupach** (razem z grafikami) i wstawiać do każdego projektu przez
*+ Dodaj element → Moje grupy*.

**Podgląd zawodnika** — strzałki *Zawodnik* na pasku sceny przełączają podgląd między zawodnikami ze zdjęciami
w folderze `portraits` projektu, żeby zobaczyć HUD z każdym portretem.

TOP5 i nota drużyny biorą punkty z klasyfikacji gry, więc obejmują też zawodników sterowanych przez komputer.
Każdy element można **obrócić** (pole *Obrót* w sekcji *Pozycja i rozmiar*) — tekst w elemencie obraca się
razem z nim.

**Flagi.** Edytor zna kody krajów gry dla wszystkich państw świata. *Pobierz flagi z internetu* (sekcja
*Flagi i portrety*) pobiera flagi PNG z kilku źródeł — płaskie, okrągłe, kwadratowe, przyciski, powiewające,
3D — z wyborem kształtu, rozmiaru i obwódki, z podglądem.

**Szerokie ekrany.** Na monitorach 21:9 i szerszych elementy przy krawędziach (np. pasek zawodnika w rogu)
same dociągają się do boków ekranu, a proporcje i odstępy zostają jak w projekcie. Elementy leżące na sobie
(pasek z tekstami i flagami) przesuwają się razem. Przełącznik *Ekran:* nad płótnem (16:9, 16:10, 21:9, 4:3,
32:9) pokazuje projekt na danym monitorze, a *Dostosuj projekt do monitora szerokokątnego* ustawia kotwice
wszystkich elementów według grup.

**Płynność.** Obrazki i napisy elementu, który za chwilę się pojawi, mod przygotowuje w tle — wejście
elementu nie przycina gry.

**Animacje.** Wejście i wyjście elementów: przenikanie, wjazdy z każdej strony, skalowanie, odsłanianie,
z czasem, opóźnieniem i płynnością. *Znika po czasie* — element schodzi z ekranu po ustawionej liczbie sekund,
więc w tym samym miejscu można potem pokazać inny.

<p align="center"><img src="docs/images/edytor-hud-lot.jpg" width="900" alt="Edytor HUD - lot"></p>

**Udostępnianie.** *Udostępnij* zapisuje cały projekt jako jeden plik ZIP (bez czcionek Windows i czcionek,
których licencja nie pozwala rozsyłać; zdjęcia skoczków opcjonalnie). *Wczytaj z ZIP* dodaje projekt innego
gracza jako nowy. *Użyj w grze* wybiera projekt, który rysuje gra.

## Menu moda

<p align="center"><img src="docs/images/launcher-menu.jpg" width="900" alt="Launcher - zakładka Menu"></p>

Własny wygląd menu to **funkcja eksperymentalna** — domyślnie wyłączona (w launcherze oznaczona innym kolorem),
dopóki nie zostanie dopracowana. Po włączeniu zakładka **Menu** wybiera rodzaj wyglądu:

- **Menu moda** — nowe ekrany z kafelkami, tabelami i okienkami: menu główne, zawody, trening, gracze, rekordy,
  statystyki, powtórki, skocznie graczy, ustawienia, wyniki i klasyfikacje oraz ekrany wczytywania. Opcje i działanie ekranów są jak w grze — zmienia się tylko wygląd.
  Tabele odwzorowują kolumny gry (z wyróżnieniem podium i pierwszej dziesiątki), a znaczniki rekordów
  przy odległościach (WR, NR, PB) przełączają się jak w grze.
- **Menu gry – własne tła i czcionka** — oryginalne ekrany DSJ4 z Twoimi tłami i czcionką.

Ustawienia czcionki (rodzina, wielkość liter, odstęp, cień) i tła ekranów działają w obu trybach — także
dla napisów gry, ekranu wczytywania i napisów końcowych.

## Styl lotu

<p align="center"><img src="docs/images/launcher-styl-lotu.jpg" width="900" alt="Launcher - Styl lotu"></p>

Własna sylwetka skoczków — na najeździe, w locie i przy lądowaniu — z podglądem na prawdziwym modelu skoczka
z gry (model mod wypakowuje przy pierwszym uruchomieniu gry).

- **Zawodnicy** — styl domyślny dla wszystkich i osobne style dla wybranych skoczków, wybieranych z listy skoczków
  gry (także utworzonych w grze); nowy zawodnik zaczyna od stylu domyślnego. Style można kopiować i wklejać,
  duplikować, przywracać do domyślnego i udostępniać w pliku.
- **Pakiety stylów** — cały zestaw stylów zapisany pod nazwą (np. pod puchar) i przełączany jednym kliknięciem;
  pliki w `DSJ4Mod\StylePacks` można wysłać innym graczom.
- **Narty** — V (dziób na zewnątrz), dziób w górę / w dół, krawędź, rozstaw, wysunięcie, kolana; każda narta
  osobno albo obie razem.
- **Sylwetka** — kąt ciało–narty, zgięcie w biodrach, ugięcie nóg, głębokość przysiadu i lądowania (telemark),
  biodra przód / tył, pochylenie tułowia, głowa.
- **Ręce** — odsunięcie od ciała, do przodu / do tyłu, zgięcie łokcia; zaawansowane obroty stawów.
- **Przejścia** — czas przejścia przy wybiciu i lądowaniu; *Odtwórz skok* pokazuje styl na nagranym skoku.
- **Belka, odepchnięcie i cieszynki (beta)** — pozycja na belce, odepchnięcie z płynnym przejściem w najazd i cieszynki
  po lądowaniu z wyborem, kiedy się pojawiają (np. po zwycięstwie albo rekordzie).
- **Cofanie zmian** — *Ctrl+Z* / *Ctrl+Y*; gotowy szablon pozycji jako punkt wyjścia.
- **Strój na podglądzie** — model skoczka w teksturach stroju z Dokumentów (folder Dokumentów można wskazać),
  z osobnym strojem dla każdej części i zmianą kolorów części jak w grze.

Styl zmienia tylko wygląd skoczka — fizyka lotu i odległość są takie jak w grze. Mimo to, gdy styl zmienia
sylwetkę, gra nie zapisuje rekordów osobistych (patrz [Rekordy](#rekordy-i-następny-zawodnik)).

## Tablica na belce

<p align="center"><img src="docs/images/launcher-tablica.jpg" width="900" alt="Launcher - Tablica na belce"></p>

Własna grafika na tablicy przy belce startowej. Tablica ma kształt obrazka PNG (przezroczyste miejsca
są dziurami), ustawiasz jej szerokość, wysokość nad belką, grubość, kolor boków, słupki i ukrycie nazwy skoczni.

- **Tablica cyfrowa** — przód tablicy zmienia się jak ekran LED: klatki z kilku obrazków albo z GIF-a,
  z ustawionym czasem jednej klatki.
- **Warstwy (efekt 3D)** — do 6 obrazków przed tablicą, każdy z własnym odstępem od tablicy, grubością
  i kolorem boków (obrazki na tym samym płótnie co obrazek główny); każdą warstwę można przesunąć, obrócić
  i przeskalować.
- **Podgląd 3D** — tablica z belką do obracania myszą, zmiany widać od razu.

## Tekstury i bandy reklamowe

Zakładka **Tekstury** w launcherze:

- **Tekstury gry** — wszystkie tekstury z plików gry (bez strojów), podzielone na kategorie, z podglądem
  oryginału i podmiany obok siebie. Podmienione tekstury tworzą **paczkę tekstur** — paczek może być wiele,
  aktywną wybierasz jednym kliknięciem.
- **Grafiki menu moda** — podmiana grafik nowego menu w tej samej paczce.
- **Bandy reklamowe** — osobny tryb dla band przy skoczni, także **cyfrowe bandy**: GIF albo kilka obrazków
  zmieniających się co ustawiony czas.
- *Udostępnij* zapisuje paczkę jako ZIP, *Wczytaj ZIP* dodaje paczkę od innego gracza.

## Wiatr i belka

<p align="center"><img src="docs/images/launcher-wiatr.jpg" width="900" alt="Launcher - Wiatr i belka"></p>

- **Siła wiatru** — zakres suwaków wiatru w ustawieniach treningu i *Własny wiatr* w ustawieniach zawodów oraz
  najsłabszy i najsilniejszy losowy wiatr w zawodach, do 15 m/s (w oryginale zakresy kończą się na 2,0 m/s).
- **Zmienny wiatr (zawody)** — siła waha się wokół wylosowanej przez grę (np. ±50%), opcjonalnie także
  kierunek (do ±180°). Każdy zawodnik dostaje nowe warunki, które od zielonego światła stoją — albo, z opcją
  *Warunki zmieniają się też w trakcie skoku*, wiatr zmienia się cały czas, także w locie.
- **Przeliczniki FIS** — rekompensaty punktowe za wiatr i belkę liczone jak w Pucharze Świata oraz zielona
  linia „do prowadzenia” z przelicznikami, na bieżąco. Gra 1.13 ma własne przeliczniki - w launcherze wybierasz
  *Przeliczniki moda* (przeliczniki gry wyłączone) albo *Przeliczniki gry*; custom HUD i TO BEAT obsługują oba.
- **Zmiana belki** — dwa tryby: *Jury zmienia belkę* albo *Zmieniam belkę ręcznie (+ / -)*. Ręczna zmiana
  działa na żywo, także gdy zawodnik siedzi już na belce. Przeliczniki liczą się zawsze od oryginalnej belki serii.
- **Jury** — belka wybrana na początek serii zostaje na całą serię i zmienia ją tylko jury, jak w Pucharze
  Świata: obniża ją dopiero po kilku skokach przy HS.
  Ustawiasz, od ilu % HS skok jest za daleki (domyślnie 100%), po ilu takich skokach belka idzie niżej
  (domyślnie 2) i o ile (1–3), najmniej zawodników między zmianami (5) i najwięcej zmian w serii (3).
  Opcjonalnie podnoszenie belki po serii krótkich skoków (najwyżej 2 ponad belkę z początku serii).
- **Korytarz wiatru** (domyślnie wyłączony) — zielone światło zapala się tylko, gdy wiatr mieści się
  w korytarzu (osobne limity pod narty i w plecy). Przy żółtym wiatr stopniowo słabnie, aż się zmieści.

Gdy działają zmienione zasady wiatru lub przeliczniki, gra nie zapisuje rekordów osobistych
(patrz [Rekordy](#rekordy-i-następny-zawodnik)).

Powtórka skoku w trakcie zawodów pokazuje ten sam wiatr i ten sam lot co prawdziwy skok; oglądanie powtórek
nie zmienia punktów ani decyzji jury.

Kierunek wiatru względem skoku mod liczy z ustawienia nart skoczka — zmiana kamery niczego nie zmienia.
Wyłączona karta *Wiatr i belka* = wiatr dokładnie jak w oryginalnej grze. W treningu i online jury i korytarz
są wyłączone.

## Intro wideo

Własny film MP4 (np. czołówka turnieju) odtwarzany po wczytaniu skoczni, zanim gra pokaże listę startową.
Film i głośność wybierasz w zakładce **Intro**, a włączasz na stronie głównej launchera. Pominięcie:
**spacja przytrzymana 2 sekundy** (podpowiedź w lewym dolnym rogu); inne klawisze w trakcie filmu nie działają.

**Kalendarz intro**: w zakładce *Intro* utworzysz kalendarz i do każdej skoczni przypiszesz inne intro (albo żadne).
Skocznie dodasz z Dokumentów gry albo wczytasz z kalendarza gry.

## Kamera i powtórka

Funkcje eksperymentalne, ustawiane w zakładce **Kamera** i włączane w kafelku *Kamera i powtórka* na stronie głównej.
W grze online wszystkie są wyłączone.

- **Powtórka TV po skoku** — ujęcia realizatora, zwolnienia i przejścia (czerń, przenikanie, przesunięcie, błysk,
  logo albo własny stinger z PNG / GIF / MP4). Pominięcie: spacja, Esc albo lewy przycisk myszy.
  Mod nagrywa Twój skok, więc powtórka pokazuje dokładnie to, co na skoczni.
- **Prezentacja przed serią / podsumowanie po serii** — przelot kamery nad skocznią z planszą.
- **Kamera swobodna** — `F8` (klawisz do zmiany); WASD, mysz, Q / E w górę i w dół, kółko myszy zmienia prędkość.
- **Chodzenie po skoczni** (z oczu albo z trzeciej osoby, `F9`, klawisz do zmiany; `H` chowa ściągę ze sterowaniem) i **wejście na belkę** przed skokiem.
- **Po skoku** zawodnik odpina narty, bierze je na bark i schodzi.

W edytorze HUD sceny *Prezentacje* i *Powtórka TV* mają własne elementy na ekranie.

## Podium

Ceremonia dekoracji pod klawiszem **P**: kurtki reprezentacji, medale, puchary i statuetki, kwiaty, hymn i flagi. Ustawienia są
w zakładce *Podium* w launcherze.

## Tryb nauki

Ślad lotu: tor skoku na powtórce i „duchy” — najdłuższy skok dnia i rekord skoczni. Bez gry online.

## Dźwięki

Komentarz dźwiękowy do zdarzeń skoku (folder `DSJ4Mod\Dzwieki\Komentarz\<zdarzenie>` — mod losuje jedno z nagrań),
pętle tła na skoczni, reakcje publiczności zależne od skoku i własna muzyka w menu gry.

## Statystyki

**Wymiary skoczków** (zakładka *Statystyki → Wymiary*): wzrost, waga i płeć zawodnika, długość nart wg przepisów FIS.
Mod skaluje model skoczka do jego wzrostu — tylko wygląd, bez wpływu na odległość i bez gry online.

Zakładka **Statystyki** w launcherze to historia Twoich zawodów:

- **Bazy danych po save'ach** — mod rozpoznaje, który save grasz, i zapisuje konkursy do jego bazy. Zapis gry
  pod nową nazwą (np. kolejny sezon) trafia do tej samej bazy, więc różne „uniwersa” z innymi zawodnikami
  się nie mieszają. Bazy można łączyć, zmieniać im nazwy i ręcznie przypisywać save'y.
- **Zapis konkursów** — po każdym konkursie offline (indywidualnym, drużynowym, duetach) mod sam zapisuje
  pełne wyniki serii i kwalifikacje, także gdy pomijasz skoki komputera.
- **Przegląd sezonu** — kalendarz z podium każdego konkursu, liderzy klasyfikacji (Puchar Świata, loty, Grand Prix,
  turnieje, Puchar Narodów — stan prosto z gry), rekordy sezonu i forma czołówki na wykresie.
- **Profile skoczków** — wykres miejsc, sezon po sezonie, serie i forma, najlepsze skocznie, medale z igrzysk
  i mistrzostw, klasyfikacje końcowe, starty drużynowe, wszystkie wyniki, własne zdjęcie i opis.
- **Rekordy** — najdłuższe skoki, najwyższe noty, serie zwycięstw, najwięcej zwycięstw i podiów, najmłodsi
  i najstarsi zwycięzcy; przy konkursie rekord skoczni i poprzednia edycja.
- **Wyszukiwarka** zawodników i skoczni oraz **eksport tabel do CSV** (Excel).
- **Rodzaje imprez** (igrzyska, mistrzostwa świata, mistrzostwa w lotach, turnieje...) rozpoznawane po nazwie
  cyklu, z możliwością ręcznej zmiany.
- **Porównanie dwóch skoczków, narody z flagami, skocznie z rekordami.**
- **Klasyfikacje** liczone jak w grze albo według punktów Pucharu Świata, sumy not lub jako klasyfikacja medalowa;
  własne klasyfikacje wiekowe (U19, U21, U23...) i podgląd kwalifikacji.
- **Własne sezony** (po save'ach albo zakresie dat) i daty konkursów z kalendarza gry, z możliwością zmiany.
- **Ten sam zawodnik** — dopiski w nazwie (znaki `& @ / \ $`, U21) nie tworzą osobnego profilu; zawodnika z inną
  nazwą lub krajem połączysz z jego profilem.
- **Import** starszych wyników i klasyfikacji zapisanych w grze do `.txt` (po polsku i po angielsku, folder `Stats`
  albo dowolny), z przypisaniem do imprezy i datą zawodów. Mod czyta kopię plików — folder `Stats` zostaje nietknięty.

## Rekordy i następny zawodnik

- **Rekordy życiowe** skoczków (najdłuższy skok i rekord na każdej skoczni) zapisywane w `DSJ4Mod\records.json`
  i dostępne w HUD-zie, z oznaczeniem, gdy skok je pobije. Skoki z gry online i skoki zakończone upadkiem
  się nie zapisują. W zakładce **Rekordy** launchera rekordy można przeglądać, poprawiać i usuwać — także
  w trakcie gry.
- **Następny zawodnik** i **Next 5** z listy startowej — w drugiej i kolejnych seriach w kolejności według
  klasyfikacji po poprzednich seriach.
- **Rekordy osobiste nie zapisują się**, gdy działają zmienione zasady wiatru, przeliczniki albo styl lotu — gra
  wtedy w ogóle nie uznaje skoku za rekord osobisty: nic nie trafia do profilu gracza, nie powstaje powtórka rekordu
  i nie ma czego wysłać na serwer (w `DSJ4Mod\dsj4mod.log` wpis „Rekord osobisty pominiety”). Statystyki i lokalne
  rekordy skoczni zapisują się normalnie, a przy wyłączonych tych funkcjach także rekordy osobiste.

## Gra online

Od wersji 1.7.2 z włączonym modem gra **nie łączy się z siecią**. Z menu gry, zwykłego i własnego, znikają:

- **Gra online**,
- **Globalne rekordy skoczni** oraz wysyłanie i pobieranie rekordów,
- **pobieranie skoczni** i danych graczy CPU na ekranie *Skocznie graczy*.

Skocznie, które już masz, i cała gra offline działają jak dotąd.

**Chcesz zagrać online?** Wyłącz moda głównym przełącznikiem w zakładce *Mod* i uruchom grę ponownie — gra działa wtedy
dokładnie jak bez moda.

Zakładka *Online* w launcherze (wyniki i turnieje, ekipy) działa bez zmian.

## Licencja

DSJ4 BLACKOUT MOD jest darmowy do użytku prywatnego. Kod źródłowy nie jest publiczny — ze względu na bezpieczeństwo
gry online i rankingów. Mod korzysta z bibliotek zewnętrznych (Dear ImGui, nlohmann/json,
miniz) i czcionki Roboto Condensed na ich własnych licencjach — patrz [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

Deluxe Ski Jump 4 jest grą firmy Mediamond. To nieoficjalna modyfikacja, która nie zawiera plików gry.

Błędy i pomysły zgłaszaj w zakładce **[Issues](../../issues)**.
