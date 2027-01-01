# Polityka prywatności Serii TM

Obowiązuje od: 1 stycznia 2027 · TMExplorer, TMTimer, TMFiler, TMVizualizer, TMOptymalizer, TMScreen, TMPlayer, Full Visual Display, Full File Up

**W skrócie:** programy Serii TM działają na Twoim komputerze. Autor nie prowadzi żadnego serwera, nie zbiera, nie otrzymuje i nie sprzedaje Twoich danych. Programy nie mają reklam, analityki ani „telemetrii”. Z internetem łączą się po to, żeby sprawdzić aktualizacje, i wtedy, gdy użyjesz funkcji, która tego potrzebuje (lista w punkcie 3).

## 1. Kto odpowiada za programy

Seria TM to projekt jednej osoby, publikowany bezpłatnie pod nazwą Good Production Studios™. „Autor” w tym tekście to twórca Good Production Studios™. Kontakt: gdstudiotm@gmail.com.

## 2. Co programy zapisują na Twoim komputerze
- Ustawienia i dane programów w folderze `%APPDATA%\TMT` (np. wygląd, paski, skróty, teksty pod ręką, pobrane kolory, historia powiadomień, lista programów do uruchamiania).
- TMTimer: czas pracy w plikach Excel – w folderze, który wskażesz w TMTimerze (np. na Dysku Google, gdy masz go na komputerze; pliki przenosi wtedy Twoja aplikacja Dysk Google, nie Seria TM) albo na tym komputerze. Notatki to zwykłe pliki .txt (domyślnie Dokumenty\TMT Notatnik). Historia schowka jest tylko na tym komputerze, zaszyfrowana przez Windows (DPAPI) – możesz ją wyłączyć albo wyczyścić.
- TMFiler: nazwy i tekst plików z folderów, które wybierzesz do szybkiego wyszukiwania (`%APPDATA%\TMT\TMFiler`). Okno „Zapisz jako” odczytuje z pobranego pliku adres strony, z której pochodzi (zapisuje go Windows), żeby podpowiedzieć folder. Pamięta też, czy zamknięto kartę „Pierwsze kroki” na stronie Start.
- TMOptymalizer: wyniki ostatniego sprawdzenia komputera i zmienione przez Ciebie ustawienia Windows (żeby dało się je przywrócić). Listę programów, procesów i dużych plików tylko pokazuje – niczego z niej nie zapisuje. Autopilot i samoczynny Tryb gry zapisują krótki dziennik tego, co zrobiły (np. nazwę wykrytej gry i zmienione ustawienie) – ostatnie 80 wpisów, tylko na tym komputerze.
- TMScreen: zrzuty ekranu i klipy w folderach Obrazy\TMScreen i Wideo\TMScreen (albo tych, które wskażesz), lista biblioteki z nazwą gry lub programu, z którego pochodzi zrzut, i miniatury. Gdy włączone jest nagrywanie w tle, ostatnie minuty obrazu i dźwięku z komputera leżą w folderze tymczasowym `%LOCALAPPDATA%\TMT\tmscreen_bufor` i są stale nadpisywane – klip powstaje dopiero, gdy go zapiszesz. Mikrofon i kamerka są nagrywane tylko wtedy, gdy włączysz je w TMScreen (mikrofon trafia na osobną ścieżkę dźwięku), a nagranie całej sesji powstaje tylko po kliknięciu „Nagraj”. Nagrywanie działa tylko wtedy, gdy TMScreen jest uruchomiony, i wyłączysz je w jego ustawieniach. Strona „Czas w grach” tylko odczytuje pliki TMTimera na tym komputerze. „Udostępnij” → „Windows” otwiera okno udostępniania Windows – plik wysyła dopiero aplikacja, którą tam wybierzesz.
- TMVizualizer: liczby nieprzeczytanych powiadomień na ikonach paska odczytuje z Centrum powiadomień Windows – tylko liczby, bez treści, i tylko gdy w Ustawieniach Windows jest na to zgoda. Niczego z nich nie zapisuje.
- Full Visual Display (wtyczka TMVizualizera – tylko gdy ją dodasz): odczytuje ikony z pulpitu, folder Pobrane, skróty gier z menu Start i liczbę plików w Koszu, żeby pokazać je w widżetach. Niczego z tego nie wysyła. Zapisuje tylko to, co wybierzesz: ramki i symbole ikon, przypięte skróty i foldery widżetów (w folderze ustawień serii). Gdy w Edytorze pulpitu zmienisz wygląd folderu albo skrótu na pulpicie, wtyczka zapisuje nową ikonę w folderze ustawień serii i ustawia ją temu folderowi (ukryty plik desktop.ini) albo skrótowi – przedtem robi kopię skrótu. Zawartość folderów i plików zostaje nietknięta, a „Przywróć wygląd Windows” cofa zmianę. Gdy w Edytorze pulpitu przesuniesz ikony i klikniesz „Zapisz”, wtyczka ustawia ich miejsca na pulpicie (tak jak przeciąganie myszką) i wyłącza w Windows „Autorozmieszczanie ikon” oraz „Wyrównaj ikony do siatki” – poprzednie miejsca zapamiętuje, a „Przywróć poprzednie ułożenie” je przywraca. Gdy przeciągniesz pliki na widżet (np. folder rozsuwany), wtyczka zapamiętuje tylko ich ścieżki – pliki zostają tam, gdzie były.
- Sprawdzanie plików (TMExplorer): przy sprawdzaniu aktualizacji liczy sumy kontrolne plików zainstalowanych programów i porównuje je z paczką aktualizacji – tylko na tym komputerze, niczego nie wysyła.
- Dzienniki błędów (pliki .log) – opis błędu programu, bez treści Twoich plików. Pomagają naprawiać błędy; nikt ich nie wysyła automatycznie.
- Klucz do tłumacza DeepL, jeśli go wpiszesz – na tym komputerze, zaszyfrowany przez Windows (DPAPI), więc odczyta go tylko Twoje konto Windows.

## 3. Kiedy dane wychodzą z komputera

Dane trafiają prosto z Twojego komputera do danej usługi, nie do autora, i obowiązuje jej polityka prywatności. Każda usługa, z którą łączy się komputer, widzi adres IP Twojego połączenia – tak działa cały internet.
- **Aktualizacje (TMExplorer)** – po włączeniu i co godzinę TMExplorer sprawdza, czy jest nowa wersja, i pobiera ją z oficjalnych wydań na GitHubie. Programy i wtyczki działają tylko w najnowszej wersji, dlatego tego sprawdzania nie da się wyłączyć. Wysyła przy tym tylko numer swojej wersji, bez żadnego identyfikatora i bez informacji o Tobie. GitHub, jak każdy serwer, widzi adres IP, z którego przychodzi pobieranie. Bez internetu programy działają dalej w wersji, którą masz.
- **Pogoda (TMVizualizer)** – nazwa miejscowości albo jej współrzędne trafiają do Open-Meteo. [Warunki Open-Meteo](https://open-meteo.com/en/terms).
- **Tłumacz (TMExplorer, gdy dodasz klucz DeepL)** – zaznaczony tekst trafia do DeepL. [Polityka prywatności DeepL](https://www.deepl.com/privacy).
- **ffmpeg (TMScreen, TMFiler)** – gdy klikniesz „Zainstaluj ffmpeg”, Menedżer pakietów Windows (winget) pobiera go z oficjalnej paczki. Zrzuty i klipy TMScreen nie są wysyłane do internetu.
- **mpv (TMPlayer)** – silnik odtwarzania. Gdy klikniesz „Zainstaluj”, pobiera go Menedżer pakietów Windows (winget). TMPlayer pamięta tylko na tym komputerze ustawienia i miejsce, w którym skończyło się oglądanie filmu.
- **Full File Up (wtyczka)** – kod QR i link otwierają na Twoim komputerze adres widoczny tylko w Twojej sieci. Pobrać da się wyłącznie zaznaczone pliki, przez 30 minut albo do kliknięcia „Zakończ”. Pliki idą prosto z komputera na telefon, bez internetu i bez serwera autora. Kto ma link i jest w tej samej sieci, może je pobrać.
- **Okna programów (Microsoft Edge WebView2)** – okna rysuje składnik Windowsa od Microsoftu. Zawiera filtr Microsoft Defender SmartScreen, który może zbierać informacje i wysyłać je do Microsoftu, a sam składnik wysyła Microsoftowi dane diagnostyczne. Autor ich nie dostaje. Szczegóły: [dane i prywatność w WebView2](https://learn.microsoft.com/en-us/microsoft-edge/webview2/concepts/data-privacy), [zasady prywatności Microsoftu](https://aka.ms/privacy).
- **Wyszukiwanie w internecie (TMExplorer)** – otwiera Twoją przeglądarkę z wybraną wyszukiwarką (Google, Brave albo DuckDuckGo).

## 4. Jak usunąć dane i cofnąć zgody
- Usuń folder `%APPDATA%\TMT`, żeby skasować wszystkie ustawienia i dane programów.
- Odinstaluj programy w TMExplorerze albo usuń ich pliki.
- Wtyczkę usuniesz w TMExplorerze → Wtyczki. Usunięcie przywraca zmienione przez nią ustawienie zasilania Windows i pokazuje ikony pulpitu.

## 5. Twoje prawa

Autor nie ma Twoich danych z programów, więc nie ma czego udostępnić, poprawić ani skasować – wszystko masz u siebie. Jeśli napiszesz do autora, Twój adres i wiadomość posłużą tylko do odpowiedzi i na prośbę zostaną usunięte. Masz też prawo do skargi do Prezesa Urzędu Ochrony Danych Osobowych.

## 6. Strona internetowa

Strona Serii TM nie ma plików cookie, reklam ani analityki. Pamięta tylko w Twojej przeglądarce język i jasny lub ciemny wygląd. Firmy, na których serwerach stoi strona (Netlify) i pliki do pobrania (GitHub), zapisują ze względów bezpieczeństwa adresy IP odwiedzających – zasady opisują [polityka prywatności Netlify](https://www.netlify.com/privacy/) i [polityka prywatności GitHuba](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

## 7. Dzieci

Programy nie zbierają danych o nikim, także o dzieciach. Nie wymagają zakładania żadnego konta.

## 8. Zmiany

Nowa wersja polityki przychodzi razem z aktualizacją programów i ma nową datę na górze.
