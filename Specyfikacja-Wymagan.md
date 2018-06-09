# Specyfikacja Wymagan

## Wstęp
_Nasz Dziekanat_ to wysokiej klasy system informatyczny stworzony aby ułatwić pracownikom dziekanatu wykonywanie zadań administracyjnych. I o ile są oni najważniejszymi użytkownikami tego systemu, to nie można zapominać o wygodzie pozostałych użytkowników: studentów i prowadzących zajęcia.

### Wymagania uzytkownika:

* System ma na celu wspomaganie pracowników administracyjnych dziakanatu w ich procesach podejmowania decyzji - ważne decyzje (np. zgoda na warunkowe zaliczenie semestru) mają w dalszym ciągu być podejmowane przez pracowników dziekanatu.
* O ile najbardziej cenimy funkcjonalność i nie zależy nam na "fajerwerkach" graficznych, chcemy żeby portal wyglądał schludnie.
* Każdy użytkownik systemu powinien zawierać konkretny zestaw danych osobowych właściciela konta. Do danych wgląd mają tylko pracownicy administracyjni. Dostęp ten jest niezbędny dla pracy uniwersytetu. Studenci i pracownicy wyrazili już zgody na przetwarzanie danych osobowych przy rozpoczęciu studiów lub pracy, więc nowe zgody nie są wymagane. Wymagany zestaw danych:<br><br>
**Student**: Imię, Nazwisko, Numer Albumu, Adres Korespondencyjny, Numer Telefonu, Adres Email, Rok i Kierunek Studiów<br>
**Prowadzący**: Imię, Nazwisko, Adres Korespondencyjny, Numer Telefonu, Adres Email, Katedra, Tytuł Naukowy<br>
**Pracownik Administracyjny**: Imię, Nazwisko, Adres Korespondencyjny, Numer Telefonu, Adres Email

### Wymagania funkcjonalne:

* Użytkownik **Student** powinien być w stanie: 
1. Sprawdzić wykaz swoich zaliczonych semestrów z informacją o przyznanym trybie zaliczenia
2. Sprawdzić wykaz ocen cząstkowych i końcowych (semestralnych) z każdego przedmiotu
3. Sprawdzić wykaz obecności z danego przedmiotu.
4. Wygenerować podsumowanie całkowite ocen końcowych (semestralnych) z danego semestru.
5. Wysłać i odebrać wiadomość do pozostałych użytkowników systemu.
6. Złożyć online wniosek o urlop dziekański, stypendium, lub warunkowe zaliczenie semestru (wniosek i tak będzie wymagał wizyty w dziekanacie żeby złożyć fizyczny podpis).
7. Anonimowo (lub imiennie, wybór użytkownika) wypełnić ankietę jakości dla każdych zajęć na które uczęszczał.

* Użytkownik **Prowadzący** powinien być w stanie:
1. Wpisać oceny cząstkowe i końcowe studentom ze swoich przedmiotów.
2. Zaznaczać obecność studentów na swoich zajęciach.
3. Zarejestrować przeprowadzenie zajęć: temat, kierunek, data, obecność.
4. Przeczytać ankiety jakości wypełnione przez studentów.

* Użytkownik **Pracownik Administracyjny** powinien być w stanie:
1. Tworzyć konta nowym użytkownikom o profilu Prowadzący lub Student.
2. Wprowadzać lub modyfikować dane użytkowników o istniejących kontach.
3. Generować raporty: rankingi ocen w danym semestrze, procent zaliczeń pozytywnych każdego przedmiotu w danym semestrze, procent frekwencji dla każdego prowadzącego.

### Wymagania niefunkcjonalne:
1. System powinien być w stanie obsłużyć 10 jednoczesnych operacji zapisania danych i maksymalnie 60 operacji odczytywania danych.
2. Konserwacja systemu jest dozwolona w wybrane weekendy (w zależności od terminów zjazdów studentów zaocznych, ale nie powinna zająć więcej niż 24h.
3. Największa dostępność systemu jest wymagana w okolicach konca semestru. W takim okresie prace konserwacyjne nie są dozwolone.

## Słownik

## Aktor
Wyróżniono czterech aktorów, którzy używają/wchodzą w skład systemu _Nasz Dziekanat_:
- Pracownik Administracyjny
- Prowadzący
- Student
- Zamknięcie semestru jako użytkownik abstrakcyjny.

### Diagram przypadków użycia
Poniższy diagram przedstawia wszystkie przypadki użycia  zidentyfikowane na tym etapie projektu.
![aktorzy](https://lh6.googleusercontent.com/jC9lyyw8yc8BDEBNFF1y-zpuGgCu51gk8CYwmkQYLFwSlgUMw0z89LNSW1V-PIxBt6LnRWTNp-FM0rCjWZNG=w1366-h662-rw)
### Przypadki użycia
Każdy aktor ma przypisanych kilka przypadków użycia systemu.
Przypadki użycia zostały wymienione na podstawie opisu oraz konsultacji z Klientem.
Pod poniższym linkiem zamieszczono dokumentację uwzględniającą:
- diagramy sekwencji dla poniższych przypadków użycia:
  * Wydrukuj oceny studenta (aktor: Pracownik Administracyjny)
  * Wpisz studentowi ocenę z przedmiotu (aktor: Prowadzący)
  * Sprawdź swoją ocenę (aktor: Student)
- poszczególne kroki, które zostały przewidziane w danym przypadku użycia wraz z oczekiwanym rezultatem (przypadki testowe)

Dokumentacja została utworzona przy pomocy programu Visual Paradigm.

[Przypadki użycia - link](https://drive.google.com/file/d/1w7Ee7Qyl7E4Myw30sWgfKCsJhpbxUD3l/view?usp=sharing)

### Mockupy
Pod poniższym linkiem zamieszczono dokumentację uwzględniającą:
- makiety do poniższych przypadków użycia:
  * Wydrukuj oceny studenta (aktor: Pracownik Administracyjny)
  * Wpisz studentowi ocenę z przedmiotu (aktor: Prowadzący)
  * Sprawdź swoją ocenę (aktor: Student)
- scenariusze testowe dla wyżej wymienionych przypadków użycia
- ogólne zestawienie pozostałych przypadków użycia, które będą rozwijane w kolejnych fazach projektu.

Dokumentacja została utworzona przy pomocy programu Visual Paradigm.

[Makiety i przypadki testowe - link](https://drive.google.com/file/d/1TI8ncyq524aGSnp_IHWg2kSgTUYQRUmg/view?usp=sharing)

**Przykładowa makieta** (aktor: Student, Sprawdź swoją ocenę)
![makieta](https://lh4.googleusercontent.com/txGyQZlUsx4Qnv6dzBcwYQ4aOYxKIBg_xTHiFVgPm_7079jtz6bKfXpTq7JsIUHZZB_rijjwmmfcEEe_cn9Q=w1366-h613)


