# SDP
## 1. Wstęp
Celem niniejszego dokumentu jest wyznaczenie ról poszczególnych uczestników projektu oraz przewidywanego harmonogramu prac.

### 1.1. Słownik

 | Pojęcie | Definicja |
 |---------|-----------|
 | PoC | Product of Concept - wstępny szablon aplikacji/proponowanego rozwiązania |
 | Przypadek użycia | Przedstawia interakcję pomiędzy aktorem (użytkownikiem systemu), który inicjuje zdarzenie oraz samym systemem jako sekwencję prostych kroków |
 | Testy akceptacyjne | Testy, których celem nie jest wykrycie błędów, a jedynie uzyskanie formalnego potwierdzenia wykonania oprogramowania odpowiedniej jakości |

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
 | Rozpoczęcia (_Inception phase_) | 1 | do 07.04.2018. | Plan projektu, opis projektu, podział ról, wstępna analiza ryzyka, analiza wymagań | Dokumenty: “Wizja”, “Rejestr ryzyka”, “SDP”, "Specyfikacja wymagań"  |
 | Opracowywania (_Elaboration phase_) | 1 | do 20.04.2018. | Budowa podstawowej architektury systemu, stworzenie i rozwój modelu przypadków użycia, stworzenie planu prac | Wstępny PoC projektu., Model przypadków użycia, Harmonogram prac |
 | Konstrukcji (_Construction phase_) | 1 | do 12.05.2018. | Implementacja, stworzenie pierwszej wersji oprogramowania do wglądu klienta | Prototyp systemu "Dziekanat" |
| Przekazania systemu (_Transition phase_) | 1 | do 12.05.2018. | Przekazanie systemu klientowi, trening, testy akceptacyjne | Działający system "Dziekanat" wraz z dokumentacją, Szkolenia klienta  |

### 3.1. Iteracja

### 3.2. Iteracja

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
Testy funkcjonalne nazywanie również testami czarnej skrzynki są testami, w których osoba testująca nie ma dostępu do informacji na temat tego, jak nasz program jest zbudowany wykonywane są przez osoby inne niż te, które stworzył program. opierane są na założeniach funkcjonalnych. W systemie dziekanatowym za pomocą testów funkcjonalnych będzie można zbadać poprawność zaimplementowanych rozwiązań

### 4.3 Testy akceptacyjne użytkownika (UAT)

Celem testów akceptacyjnych jest nabranie zaufania do systemu, jego części lub pewnych atrybutów niefunkcjonalnych. Wyszukiwanie usterek nie jest tym, na czym skupiają się testy systemowe. Mogą one oceniać gotowość systemu do wdrożenia i użycia, chociaż nie muszą być ostatnim poziomem testowania. Na przykład może po nich następować testowanie integracji systemów w większej skali.

Testy akceptacyjne naszego systemu będą potwierdzeniem oczekiwań klienta z gotowym produktem.

### 4.5 Harmonogram testów
Testy Funkcjonalne oraz eksploracyjne będą wykonywane na samym początku oraz w czasie rozwijania oprogramowania, na końcu produkt zostanie oddany do testów akceptacyjnych użytkownika końcowego

### 4.6 Podział zadań


### 4.7 Przygotowanie zasobów potrzebnych do testowania

## 5. Plan akceptacji produktu
