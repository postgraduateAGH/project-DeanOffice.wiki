# SDP
## 1. Wstęp
Celem niniejszego dokumentu jest wyznaczenie ról poszczególnych uczestników projektu oraz przewidywanego harmonogramu prac.

### 1.1. Słownik

 | Pojęcie | Definicja |
 |---------|-----------|
 | SDP | Software Development Plan - dokument opisujący najważniejsze czynności i procedury w poszczególnych fazach budowy aplikacji. Uwzględnia on też strukturę i podział prac w zespole, który pracuje nad systemem |
 | PoC | Proof of Concept - wstępny szablon aplikacji/proponowanego rozwiązania |
 | Przypadek użycia | Przedstawia interakcję pomiędzy aktorem (użytkownikiem systemu), który inicjuje zdarzenie oraz samym systemem jako sekwencję prostych kroków |
 | Testy akceptacyjne (UAT)| Testy, których celem nie jest wykrycie błędów, a jedynie uzyskanie formalnego potwierdzenia wykonania oprogramowania odpowiedniej jakości |

## 2. Organizacja projektu

 | Osoba | Rola |
 |-------|------|
 |Katarzyna Kalista |Tester|
 |Marcin Micek|Developer |
 |Olimp Boćkowski|Project Manager  |
 |Jan Jankowski|Developer  |
 |Paweł Krentowski|Tester|
 |Paweł Chodkiewicz|UX|

## 3. Harmonogram

 | Faza | Iteracja | Data | Główne cele | Produkty |
 |------|----------|------|-------------|----------|
 | Rozpoczęcia (_Inception phase_) | 1 | Początek: 11.03.2018. Koniec: 18.03.2018. | Plan projektu, opis projektu, podział ról | Dokumenty: “Wizja”, “SDP” |
| Tworzenia dokumentacji | 2 | Początek: 18.03.2018. Końce iteracji: 1)28.03.2018. 2)07.04.2018. | Wstępna analiza ryzyka, analiza wymagań, stworzenie dokumentacji | Dokumenty: “Rejestr ryzyka”, "Specyfikacja wymagań" |
 | Opracowywania (_Elaboration phase_) | 1 | Początek: 07.04.2018. Koniec: 20.04.2018. | Budowa podstawowej architektury systemu, stworzenie i rozwój modelu przypadków użycia, stworzenie planu prac | Wstępny PoC projektu, Model przypadków użycia, Harmonogram prac |
 | Konstrukcji (_Construction phase_) | 5 | Początek: 20.04.2018. Końce iteracji: 1)24.04.2018. 2)05.05.2018. 3)16.05.2018. 4)31.05.2018. 5)10.06.2018. | Implementacja, stworzenie pierwszej wersji oprogramowania do wglądu klienta, testowanie | Prototyp systemu "Dziekanat", Zestaw testów automatycznych |
| Przekazania systemu (_Transition phase_) | 1 | Początek: 10.06.2018. Koniec: 10.06.2018. | Przekazanie gotowego produktu klientowi, trening, testy akceptacyjne | Działający system "Dziekanat" wraz z dokumentacją, Szkolenia klienta |

### 3.1. Cele poszczególnych iteracji
Poniższa tabela obejmuje fazy składające się z więcej niż jednej iteracji.

 | Faza | Iteracja | Wynik |
 |------|----------|-------|
 | Tworzenia dokumentacji | 1 | Rejestr ryzyka |
 | Tworzenia dokumentacji | 2 | Specyfikacja wymagań |
 | Konstrukcji | 1 | Wersja demonstracyjna (DEMO) systemu |
 | Konstrukcji | 2 | Wersja ALFA systemu |
 | Konstrukcji | 3 | Wersja BETA systemu |
 | Konstrukcji | 4 | Wersja 1.0 systemu |
 | Konstrukcji | 5 | Zestaw testów automatycznych |

## 4. Plan testów
Plan testów zakłada zwiększenie jakości dostarczonego oprogramowania oraz zapewnienie niezawodności jego wykonania.

### 4.1 Wstęp
Żaden programista nie pisze bezbłędnego kodu. Jednym z kluczowych elementów poprawnie wykonanego oprogramowania jest sprawdzenie jego działania przed dostarczeniem go do szerszej grupy odbiorców. W tym celu wykonywane są różne rodzaje testów, zaczynając od jednostkowych, po funkcjonalne i systemowe czy też kończąc na testach alfa i beta.

### 4.2 Cel testów
Celem testów jest zmniejszenie kosztów wykonania projektu poprzez jak najwcześniejsze znalezienie błędu w oprogramowaniu.

### 4.3 Ogólne założenia testów

Podstawowym założeniem testowania jest znajdowanie różnego typu błędów - niedogodności związanych z analizą, żądaniami klienta lub najczęściej niepoprawnemu działaniu danej funkcji.

Znalezione błędy należy sklasyfikować pod względem priorytetu i ważności danego błędu (konsultacja kierownika jakości wraz kierownikiem produkcji lub project managerem może być mile widziana). Należy jednak pamiętać, że poprawianie wszystkich błędów może wpłynąć na opóźnienie terminu wystawienia nowej wersji aplikacji ponieważ dąży się do tzw. "aplikacji doskonałej".

Warto pamiętać o korzyściach testowania aplikacji:
- zmniejszanie liczby błędów powoduje budowanie zaufania odbiorcy do jakości zakupionego oprogramowania,
- zmniejszanie liczby błędów = mniej awarii aplikacji.

### 4.4 Zakres i poziomy testów

Testowanie jest złożonym procesem podzielonym na poziomy testów. Każdy poziom wpasowuje się w kolejne fazy procesu tworzenia oprogramowania.

Wiele źródeł opisuje poziomy testów, ale pierwszym źródłem podzielenia testowania na poziomy wydaje się być model V. To w nim zdefiniowano poziomy wytwarzania oprogramowania i zmapowano na nie poziomy weryfikacji.

W publikacjach ISTQB wyróżniamy poszczególne poziomy testów:

- Poziom testów modułowych (jednostkowych)
- Poziom testów integracyjnych
- Poziom testów systemowych
- Poziom testów akceptacyjnych.

### 4.4.1 Testy exploracyjne

Testowanie eksploracyjne jest techniką równoczesnego uczenia się aplikacji i weryfikacji jej funkcjonowania. Technika idealnie nadaje się do testów aplikacji internetowych i jest szeroko stosowana w projektach informatycznych o niedostatecznej ilości dokumentacji.

Technika w dużej części opiera się na ideach testowych. Jest to pomysł na weryfikację systemu poprzez sformułowanie krótkiego opisu tego, co będziemy chcieli osiągnąć (czasami mówi się o opisie zawartego w 140 znakach). Idee testuje się w tak zwanych sesjach.

Testowanie naszej aplikacji będzie w dużej mierze wykonywane za pomocą testów eksploracyjnych, ze względu na to że dają one na początku dużo informacji o działaniu całego systemu i o tym gdzie pojawiają się ewentualne braki.

### 4.4.2 Testy funkcjonalne
Testy funkcjonalne, nazywane również testami czarnej skrzynki, są testami, w których osoba testująca nie ma dostępu do informacji na temat tego, jak nasz program jest zbudowany wykonywane są przez osoby inne niż te, które stworzył program. opierane są na założeniach funkcjonalnych. W systemie dziekanatowym za pomocą testów funkcjonalnych będzie można zbadać poprawność zaimplementowanych rozwiązań

### 4.3 Testy akceptacyjne użytkownika (UAT)

Celem testów akceptacyjnych jest nabranie zaufania do systemu, jego części lub pewnych atrybutów niefunkcjonalnych. Wyszukiwanie usterek nie jest tym, na czym skupiają się testy systemowe. Mogą one oceniać gotowość systemu do wdrożenia i użycia, chociaż nie muszą być ostatnim poziomem testowania. Na przykład może po nich następować testowanie integracji systemów w większej skali.

Testy akceptacyjne naszego systemu będą potwierdzeniem oczekiwań klienta z gotowym produktem.

### 4.5 Harmonogram testów
Testy Funkcjonalne oraz eksploracyjne będą wykonywane na samym początku oraz w czasie rozwijania oprogramowania, na końcu produkt zostanie oddany do testów akceptacyjnych (User Acceptance Tests) użytkownika końcowego

### 4.6 Podział zadań
| Rola | Osoba | Zadania |
 |------|----------|-------|
 | Project Manager | Olimp Boćkowski | * kontrola i podział pracy zespołu, * prowadzenie repozytorium projektu, * kontakty zewnętrzne |
 | Developer | Jan Jankowski | * wybór i testowanie technologii, * tworzenie komponentów, * rozwój aplikacji, * kontrola jakości kodu |
 | Developer | Marcin Micek | * tworzenie komponentów, * rozwój aplikacji |
 | Tester | Katarzyna Kalista | * planowanie, przeprowadzanie i raportowanie testów, * wykrywanie błędów krytycznych i niezgodności ze specyfikacją, * tworzenie dokumentacji |
 | Tester | Paweł Krentowski | * planowanie, przeprowadzanie i raportowanie testów, * wykrywanie błędów krytycznych i niezgodności ze specyfikacją, * tworzenie dokumentacji |
 | UX | Paweł Chodkiewicz | * badanie potrzeb i oczekiwań klienta co do produktu, * analizowanie rozwiązań konkurencji, * doprowadzenie do dostarczenia produktu o intuicyjnej, naturalnej obsłudze |

### 4.7 Przygotowanie zasobów potrzebnych do testowania

Do testowania aplikacji Dziekanat niezbędne będą następujące zasoby:
* komputer klasy PC lub laptop spełniający minimalne wymagania sprzętowe określone w punkcie 7.2 dokumentu Wizja
* system operacyjny Windows w wersji co najmniej Vista lub Mac OS X w wersji co najmniej 10.1
* przeglądarka internetowa obsługująca CSS3 oraz HTML5
* monitor o rozdzielczości co najmniej 1280 x 800 (WXGA)

## 5. Plan akceptacji produktu
Kryteria akceptacji produktu określają co dokładnie musi zostać wytworzone, żeby projekt można było uznać za zamknięty. Są to warunki, których spełnienie jest niezbędne, aby produkt został zaakceptowany, a projekt zakończony.
Kryteria akceptacji wraz z opisem zakresu produktu stanowią ważny element deklaracji zakresu projektu, ponieważ ich brak czy nieprecyzyjność może mieć wpływ na przeciąganie się projektu w czasie.

W dniu 10.06.2018. produkt końcowy, czyli aplikacja "Dziekanat" w wersji 1.0 zostanie zaprezentowana Klientowi.
Podczas prezentacji będą miały miejsce testy akceptacyjne z Klientem w celu uzyskania formalnego potwierdzenia wykonania oprogramowania odpowiedniej jakości.
Będą one polegały na przetestowaniu poszczególnych funkcjonalności systemu, tj.: 
* Klient rejestruje się w systemie i loguje się jako Prowadzący, po czym wpisuje Studentowi ocenę z przedmiotu
* Klient rejestruje się w systemie i loguje się jako Student, po czym sprawdza swoje oceny
* Klient rejestruje się w systemie i loguje się jako Pracownik Administracyjny, po czym drukuje oceny Studenta

W przypadku jakichkolwiek zastrzeżeń Klienta aplikacja zostanie poprawiona tak, aby czuł się on w pełni usatysfakcjonowany.
Jeśli Klient nie będzie miał uwag krytycznych, przekazana mu zostanie pełna dokumentacja projektowa, podpisany z nim  zostanie protokół odbioru produktu i ustalone szczegóły co do płatności :-)