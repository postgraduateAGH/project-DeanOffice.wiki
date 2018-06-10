# Wizja #

## Autorzy:
* Katarzyna Kalista
* Marcin Micek

## 1. Wstęp
Celem niniejszego dokumentu jest ogólne nakreślenie i scharakteryzowanie wymagań stawianych systemowi ze względu na jego przeznaczenie i sposób użycia, a także określenie najważniejszych założeń jego realizacji. Wszelkie decyzje implementacyjne nie są tu podejmowane i opisane zostaną w następnych dokumentach.

### 1.1. Słownik
**Pojęcie** -  Definicja
* **System wspomagania dziekanatu** - serwis internetowy pozwalający w łatwy i szybki sposób uzyskać aktualne informacje na temat przynależności studentów do określonych grup dziekanatowych i laboratoryjnych,  o prowadzących je wykładowcach, uzyskanych ocenach i obecnościach
* **Pracownik administracyjny** - osoba, która odpowiada za zarządzanie i koordynowanie codziennej pracy dziekanatu. Do jej zadań należy m.in. wprowadzanie do systemu danych o prowadzących i studentach
* **Prowadzący** - wykładowca, który otrzymał zlecenie dydaktyczne prowadzenia konkretnego typu i w pewnym wymiarze godzin zajęć dydaktycznych. Rejestruje on w systemie fakt przeprowadzenia zajęć i obecności studentów na tych zajęciach. Uzupełnia oceny poszczególnych studentów. Ma również możliwość wysyłania mailingów do wybranych grup studentów
* **Student** - osoba, uczęszczająca na uczelnię. Może on przy pomocy systemu weryfikować swoje oceny oraz obecności na zajęciach.
* **Kierunek** - wyodrębniona część jednego lub kilku obszarów kształcenia, realizowana w uczelni w sposób określony przez program kształcenia.
* **Rok akademicki** - jednostka miary czasu nauki i zajęć w szkole wyższej. Składa się on z dwóch semestrów, kończących się sesjami egzaminacyjnymi.
* **Grupa dziekanatowa** - zbiór studentów figurujących na wspólnej liście w dziekanacie, uczęszczających na te same zajęcia w tym samym czasie.
* **Grupa laboratoryjna** - wydzielony z grupy dziekanatowej zbiór studentów, którzy przypisani są do tych samych zajęć laboratoryjnych.
* **Okres rozliczeniowy** - przedział czasu studiów wyrażony w konkretnej jednostce czasu. W tym przypadku jest to semestr.
* **Semestr** - wyodrębniony okres w roku akademickim równy połowie tego roku.
* **Tryb normalny** - tryb, w którym student zdobywa zaliczenia ze wszystkich przedmiotów w wyznaczonym czasie (przed lub w trakcie trwania sesji egzaminacyjnej) i tym samym po zamknięciu bieżącego semestru przechodzi automatycznie na kolejny semestr.
* **Tryb warunkowy** - warunkowe zezwolenie na kontynuowanie studiów - w przypadku niezaliczenia co najwyżej dwóch przedmiotów dziekan może udzielić warunkowego zezwolenia na kontynuowanie studiów. Istnieje warunek krótkoterminowy – obejmujący okres krótszy, niż semestr i warunek długoterminowy oznaczający powtarzanie przedmiotu. Nie wykonanie warunku w wyznaczonym terminie, powoduje obowiązek powtarzania semestru lub skreślenie z listy studentów. Decyzję o powtarzaniu przez studenta niezaliczonego przedmiotu podejmuje dziekan na wniosek studenta.
* **Urlop dziekański** - przerwa w toku studiów trwająca semestr lub rok akademicki. Urlop udzielany jest na wniosek studenta. Student na urlopie dziekańskim zachowuje wszystkie przywileje prawne związane z posiadaniem legitymacji studenckiej.
* **Zajęcia** - regularne wykłady, ćwiczenia lub laboratoria organizowane przez uczelnię w konkretnym terminie prowadzone dla grupy dziekanatowej w konkretnej sali, w konkretnych godzinach.
* **Ocena cząstkowa** - pojedyncza ocena uzyskana przez studenta, np. z kolokwium. Ze średniej ocen cząstkowych zazwyczaj wylicza się ocenę końcową za dany przedmiot.
* **Obecność** - uczestnictwo w zajęciach na uczelni.
* **Egzamin** - jedna z form sprawdzania wiedzy stosowana na uczelni. Egzamin może mieć formę pisemną lub ustną. W przypadku negatywnej oceny z egzaminu istnieje możliwość podejścia do egzaminu poprawkowego. Jeżeli i ten zakończy się niepomyślnie, pozostaje egzamin komisyjny (przed specjalnie powołaną komisją).
* **Zaliczenie końcowe** - uzyskanie pozytywnego wyniku z egzaminu (bądź zaliczenia) kontrolującego poziom wiedzy studenta. Zaliczenie poszczególnych przedmiotów odbywa się na koniec semestru, w czasie sesji egzaminacyjnej.
* **Przedmiot** - jedna z nauk objęta określonym programem nauczania. Inaczej, jest to pojęcie pomocnicze pozwalające zidentyfikować pewną jednostkę nauczania.
* **Ocena końcowa** - ocena wypadkowa, na którą składają się oceny z zaliczeń wszystkich form zajęć wchodzących w skład przedmiotu i egzaminu, według skali ocen obowiązującej w uczelni.
* **Wydruk** - odbitka uzyskana na urządzeniu wyjściowym typu drukarka lub ploter, lub też pochodząca z faksu.
* **Raport** - dokument zawierający zestawienie wyników z określonych prac lub czynności i/lub dane dotyczące studentów, przedmiotów, itp.

## 2. Problem

### 2.1. Opis problemu

Aktualne rozwiązania systemowe w dziekanacie wpływają  na trzech graczy / użytkowników:
- **pracownik administracyjny** (administrator) jest przytłoczony ilością obowiązków np.: wprowadzaniem danych prowadzących oraz studentów, przygotowywaniem raportów itd.
- **student** (student) nie ma wglądu do swoich ocen/obecności. Jeśli chce uzyskać informację musi pojawić się na uczelni, co w przypadku studentów spoza miasta jest szczególnie problematyczne.
- **prowadzący** (lecturer) potrzebuje prostszego sposobu na komunikację ze studentami i ewidencję ocen. 

### 2.2. Przyczyna
Dotychczasowe formy rejestrowania danych m.in. arkusze kalkulacyjne czy dokumentacja w wersji papierowej nie spełnia oczekiwań żadnej ze stron. Ze względu na znaczącą liczbę studentów pracownicy nie są w stanie zapewnić wysokiej jakości danych bez błędów czy duplikatów.

### 2.3. Rozwiązanie
W celu uniknięcia aktualnych problemów zdecydowano na wprowadzenie systemu dziekanatowego, który, w swojej końcowej wersji ma spełniać oczekiwania wszystkich wspomnianych użytkowników.

## 3. Opis użytkownika i zewnętrznych podsystemów
Przewidziano trzy typy użytkowników:
- **Pracownik administracyjny** (administrator), posiadający uprawnienia wprowadzania, modyfikacji danych, generowania raportów
- **Prowadzący** (lecturer), z uprawnieniami wprowadzania danych m.in. ocen cząstkowych, końcowych oraz odnotowywania obecności
- **Student** (student), uprawniony do odczytu danych (w tym wypadku swoich ocen oraz obecności na zajęciach)
System dziekanatowy będzie w przyszłości połączony z zewnętrznym systemem do obsługi poczty elektronicznej. Funkcjonalność ta otrzymała niski priorytet i będzie wdrażana w późniejszym etapie.

## 4. Opis produktu
System wspomagania dziekanatu obsługiwany jest przez pracowników administracyjnych którzy wprowadzają dane prowadzących, studentów z podziałem na kierunki, lata, grupy dziekanatowe i laboratoryjne. Okresem rozliczeniowym jest semestr. Po zamknięciu semestru student przechodzi na kolejny semestr w trybie normalnym lub warunkowym, może otrzymać urlop bądź powtarzać rok. Prowadzący rejestruje w systemie fakt przeprowadzenia zajęć i wpisuje oceny cząstkowe dla studentów. Rejestruje również obecność. Prowadzący ma obowiązek przeprowadzić egzaminy czy też zaliczenia końcowe zgodnie z parametrami przedmiotu. Wystawia również ocenę końcową biorąc pod uwagę wszystkie semestry na których był prowadzony dany przedmiot. Student może za pomocą systemu poznawać własne oceny, sprawdzać swoje obecności itp. Istnieje też możliwość wysyłania mailingów od prowadzących bądź użytkowników do wybranych grup studentów. System umożliwia wydruki odpowiednich raportów.

### 4.1. Ogólne spojrzenie na produkt
System dziekanatowy jest aplikacją webową, składającą się z trzech modułów, odpowiadających trzem rodzajom użytkowników (pracownik administracyjny, prowadzący, student). Każdy z użytkowników może wykonywać innego rodzaju operacje. Więcej informacji nt. funkcjonalności i wymagań opisano w punkcie 5. i 6. poniższego dokumentu.

### 4.2. Założenia i zależności
System ma zastąpić aktualnie obowiązujące rozwiązanie, przez co znacząco zmniejszy się ilość pracy manualnej.
System umożliwia danemu użytkownikowi korzystanie z funkcjonalności przypisanych do jego profilu np. student nie będzie miał możliwości wprowadzania danych innych studentów i prowadzących.
System udostępnia funkcjonalności tylko zalogowanym użytkownikom.
System zapewnia bezpieczeństwo danych oraz użytkowników.
System z założenia ma być intuicyjny i prosty w obsłudze.

## 5. Wymagania funkcjonalne i ich priorytety
Poniżej umieszczono podsumowanie sugerowanych funkcjonalności, z podziałem na użytkowników. Kolejnym krokiem jest ustalenie z Klientem ich priorytetów.
Funkcjonalności  przypisywane pracownikowi administracyjnemu: 
* możliwość wprowadzenia oraz modyfikacji danych użytkowników (studentów, prowadzących)
* możliwość generowania raportów

Funkcjonalności przypisywane prowadzącemu:
* możliwość wprowadzenia ocen dla poszczególnych studentów
* możliwość wprowadzenia obecności na zajęciach

Funkcjonalności przypisywane studentowi:
- możliwość sprawdzenia ocen oraz obecności z poszczególnych przedmiotów

Możliwość wysyłania wiadomości e-mail to funkcjonalność przewidziana dla wszystkich profili użytkownika, jednak ze względu na niski priorytet zostanie wprowadzona po spełnieniu powyższych wymagań.

## 6. Wymagania jakościowe
System jest w stanie obsłużyć dużą ilość użytkowników w tym samym czasie. (należy dopytać klienta o liczby)
System zapewnia stabilną pracę w czasie sesji użytkownika, bez zakłóceń, bezpodstawnego przerwania połączenia itd.
System jest przyjazny użytkownikowi, umożliwia intuicyjne nawigowanie po zakładkach
System jest kompatybilny z najbardziej popularnymi przeglądarkami internetowymi tj. Mozilla Firefox, Internet Explorer, Chrome

## 7. Inne wymagania
System zapewnia bezpieczeństwo danych poufnych (ochrona danych osobowych)
System chroni przechowywane dane przed ich utratą, zniszczeniem z powodu awarii i katastrof, zabezpiecza przed błędami człowieka, wandalizmem.

### 7.1. Stosowane standardy
**Nasza aplikacja spełnia następujące normy, regulacje i standardy:**

**Polskie regulacje prawne**
  * Rozporządzenie Prezesa Rady Ministrów z 25.02.1999 w sprawie podstawowych wymagań bezpieczeństwa systemów i sieci teleinformatycznych
  * Rozporządzenie ministra spraw wewnętrznych i administracji z dnia 29 kwietnia 2004 r. w sprawie dokumentacji przetwarzania danych osobowych oraz warunków technicznych i organizacyjnych, jakim powinny odpowiadać urządzenia i systemy informatyczne służące do przetwarzania danych osobowych (Dz. U. z 2004 r. Nr 100, poz. 1024)
  * Ustawa z dnia 5 sierpnia 2010 r. o ochronie informacji niejawnych
  * Ustawa z dnia 29 sierpnia 1997 r. o ochronie danych osobowych (znowelizowana: Dz.U. z 2010r. nr 229, poz. 1497)

**Normy bezpieczeństwa aplikacji internetowych**
  * Standard BS 7000-1:2008, Design management systems. Guide to managing innovation, wyd. BSI, Wielka Brytania 2008
  * Norma ISO 15408, Common Criteria
  * Polska Norma PN-ISO/IEC 11799:2007
  * Polska Norma PN-ISO/IEC 27001:2007
  * Polska Norma PN-ISO/IEC 27001:2014

**Standardy dostępności zawartości serwisów**
  * WCAG 2.0

**Standardy jakości oprogramowania przeznaczonego do sieci WWW**

  Walidacja według zaleceń konsorcjum W3C przy pomocy ogólnodostępnych walidatorów w ramach programu W3C Validator Suite:
  * Markup Validator (https://validator.w3.org/)
  * CSS Validator (https://jigsaw.w3.org/css-validator/)
  * Link Checker (https://validator.w3.org/checklink)

### 7.2. Wymagania systemowe i technologiczne

  * **Zalecane** – oznacza najlepszy wybór dla poprawnego funkcjonowania aplikacji Dziekanat.
  * **Wspierane** – oznacza, że testujemy taką konfigurację i staramy się rozwiązać zgłoszone problemy.
  * **Niewspierane** – dana konfiguracja nie była testowana i nie będziemy mogli pomóc w niedogodnościach.

**Rozdzielczość ekranu**
  * Zalecana rozdzielczość: 1440 x 900 lub wyższa
  * Wspierana rozdzielczość: 1280 x 800 lub wyższa

**Przeglądarki internetowe**

  Formularze i strony WWW opublikowane przy użyciu aplikacji Dziekanat powinny funkcjonować prawidłowo w każdej przeglądarce obsługującej CSS3 / HTML5. Uwzględnia to też przeglądarki internetowe w systemach operacyjnych Android i iOS.
Niektóre przeglądarki, np. starsze wersje Internet Explorer, mają problemy z obsługą standardów CSS, w związku z czym wygląd strony WWW może ulec pogorszeniu w IE, treść strony WWW powinna jednak pozostać w pełni czytelna i widoczna.

**Systemy operacyjne**

Testujemy program w najnowszych wersjach systemów operacyjnych Mac OS X i Windows, jak również we wcześniejszych ich wersjach. Na chwilę obecną są to systemy Windows 7, Windows 8 i Windows 10, Mac OS X 10.10.x, 10.11.x i 10.12.x

Dziekanat powinien działać prawidłowo pod każdą wersją Windows począwszy od Vista i każdą wersją Mac OS X od wersji 10.1, lecz nie gwarantujemy bezbłędnego działania, gdyż aplikacja nie była testowana na starszych wersjach systemów.

Nie wspieramy żadnej z wersji systemu operacyjnego Linux. Aplikacja Dziekanat działa prawidłowo w niektórych wersjach systemu Linux, ale podkreślamy, że aplikacja nie była testowana w tym środowisku, w związku z czym nie będziemy w stanie zaoferować pomocy w razie zaistnienia niedogodności.

**Wymagania sprzętowe**

| Podzespół komputera | Minimalne | Rekomendowane |
 |------|----------|-------| 
| Procesor | 800 MHz | 1 GHz |
| Pamięć RAM | 512 MB | 1 GB |
| Karta graficzna | Super VGA | WDDM 1.0 |
|                 |           | 32 bity kolorów |
|                 |           | DirectX 9.0 |
|                 |           | Pixel Shader 2.0 |

Wymagania powyższe pokrywają się z wymaganiami dla systemu operacyjnego Windows Vista.

## 8. Wymagania stawiane dokumentacji
Dokumentacja ma opisywać zagadnienia w sposób zrozumiały dla odbiorcy. Dokumentacja może być modyfikowana w razie potrzeby w celu odzwierciedlenia aktualnego stanu projektu oraz wymagań Klienta.

### 8.1. Podręcznik użytkownika
  * Prosta instrukcja użytkowania dla pracowników dziekanatu (dodawanie użytkowników, nadawanie uprawnień)
  * Prosty interfejs nie wymagający podręcznika dla pozostałych użytkowników

### 8.2. Podręcznik instalacji i konfiguracji
Zespół dostarczający oprogramowanie jest odpowiedzialny za instalację systemu u Klienta. W zależności od oczekiwań Klienta system może być utrzymywany przez dostawcę oprogramowania lub przez administratorów systemów uczelnianych (należy skonsultować z Klientem).
W przypadku wybrania drugiej opcji, odpowiedni podręcznik zostanie zaprezentowany przed ostateczną instalacją systemu.

### 8.3. Dokumentacja techniczna
Dokumentacja tworzona podczas poszczególnych faz projektu:
  * Specyfikacja software'owa
  * Szczegółowa koncepcja software'owa
  * Testy jednostkowe
  * Fazy testów software'owych