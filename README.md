**Polski** · [English](README.en.md)

# Seria TM

Siedem darmowych programów do Windows 10 i 11: pliki, czas pracy, nagrania, filmy, pulpit i porządki w komputerze. Pobierasz TMExplorer, a pozostałe instalujesz z jego okna, tylko te, których chcesz.

**[Pobierz TMExplorer](https://github.com/GDStudiosTM/tm-suite/releases/latest/download/TMExplorer-instalator.exe)** (19 MB, wersja 9.0 BETA) · [Strona Serii TM](https://tmseries.netlify.app)

![Biblioteka programów w TMExplorerze](obrazy/biblioteka-pl.png)

## Programy

| Program | Do czego służy |
| --- | --- |
| **TMExplorer**™ | Miejsce, z którego instalujesz, uruchamiasz i ustawiasz resztę |
| **TMTimer**™ | Liczy czas pracy, przypomina o przerwie i zapisuje godziny w Excelu |
| **TMFiler**™ | Pliki w kartach, podgląd bez otwierania, szukanie po treści dokumentów |
| **TMVizualizer**™ | Własny pasek zadań, widżety na pulpicie, zwykłe i animowane tapety |
| **TMScreen**™ | Zrzuty ekranu i klipy z ostatnich sekund gry |
| **TMPlayer**™ | Filmy i zdjęcia: przybliżanie, zwalnianie, wycinanie fragmentu |
| **TMOptymalizer**™ | Pokazuje, co spowalnia komputer, i sprząta zbędne pliki |

Wtyczki, też za darmo:

| Wtyczka | Co dodaje |
| --- | --- |
| **Full Visual Display**™ | Ikony pulpitu w Twoim układzie (do TMVizualizera) |
| **Full File Up**™ | Plik na telefon przez kod QR, w Twojej sieci (do TMFilera i TMScreena) |

## Instalacja

1. Uruchom pobrany `TMExplorer-instalator.exe`.
2. Windows pokaże ostrzeżenie, bo instalator nie ma płatnego podpisu. Kliknij „Więcej informacji”, sprawdź nazwę pliku i wybierz „Uruchom mimo to”.
3. W TMExplorerze otwórz Bibliotekę i zainstaluj programy, które Ci się przydadzą.

Programy działają po polsku i po angielsku. Do instalacji nie potrzebujesz konta ani praw administratora.

## Sprawdzenie pliku

Przy każdym wydaniu jest plik `SHA256.txt`. Sumę swojego pliku zobaczysz po wpisaniu w PowerShellu, w folderze z instalatorem:

```powershell
Get-FileHash .\TMExplorer-instalator.exe
```

Jeśli różni się od tej z wydania, nie uruchamiaj pliku. Nowe wersje TMExplorer pobiera stąd sam i wgrywa je, zanim program się otworzy. Przyjmuje tylko paczki z podpisem autora.

## To jest BETA

9.0 to pierwsza wersja dla wszystkich. Programy są sprawdzone, ale na innym komputerze może wyjść błąd, którego jeszcze nie znamy. Rób kopie ważnych plików.

Błąd albo pomysł opisz w zakładce [Issues](https://github.com/GDStudiosTM/tm-suite/issues/new/choose). Podaj program, wersję i to, co się stało. Przed dodaniem zrzutu ekranu zasłoń na nim prywatne rzeczy.

## Kod i warunki

Kod programów jest zamknięty, dlatego nie ma go w tym projekcie. Używać możesz za darmo, w domu i w pracy. Pełny tekst: [warunki korzystania](WARUNKI.md) i [polityka prywatności](PRYWATNOSC.md).

Duża część kodu powstaje z pomocą AI. O tym, co programy robią, decyduje człowiek.

© 2026–2027 Good Production Studios™. Znak ™ przy nazwach programów i wtyczek mówi, że Good Production Studios™ używa ich jako znaków towarowych; nie są to znaki zarejestrowane. Windows i Excel to znaki towarowe Microsoftu.
