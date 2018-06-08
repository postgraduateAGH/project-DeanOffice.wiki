# Architektura systemu (**SAD**)

## Autorzy: 
* Olimp Bockowski
* Jan Jankowski

## 1. Wstęp

### 1.1 Cel
Dostarczenie ogólnego zarysu systemu "Dziekanat" za pomocą rożnych widoków architektonicznych, które mają przedstawić różne aspekty systemu, z ktorych to pryzmatu zostały podjęte znaczące decyzje związane z architekturą

### 1.2 Zakres
Dokument dostarcza ogólny zarys architektury dla systemu "Dziekanat" 



## 2. Cele i ograniczenia architekturalne
Istnieją pewne kluczowe wymagania i związane z nimi ograniczenia, które w sposób znaczący wpływaja na architekture:
* system ma być dostępny za pomocą klasycznych przeglądarek internetowych dla studentów, wykładowców oraz administratorów
* dane, które będą dostarczane do i z systemu, są danymi wrażliwymi, wiec poziom bezpieczeństwa musi być na wysokim poziomie. Kazdy użytkownik musi być zarówno uwierzytelniony, jak i musi posiadać odpowiednie autoryzacje do podejmowanych akcji. 
* system musi byc na tyle wydajmy aby w zmożonych okresach aktywności (koniec semestrów), mógł obsługiwać duży ruch dla kilku tysięcy użytkowników. 

## 3. Model logiczny
Model logiczny opisuje najważniejsze klasy oraz ich organizacje, jak również realizacje najwazniejszych przypadków użycia. 
Logiczny widok systemu sklada się z trzech komponentów: 
* interfejsu użytkownika
* danych przechowywanych w odpowiednim formacie
* logika biznesowa

## 4. Model implementacji

Do wykonania projektu zostały użyte następujące technologie:

 1. **Spring Boot** jest to rozwiązanie convention-over-configuration bazujące na Springu. Główne korzyści jakie dostarcza nam Spring Boot to:
 - Łatwość uruchomienia – paczka Spring Boot posiada wbudowany serwer i inne niezbędne komponenty, które są potrzebne do uruchomienia aplikacji.
- Automatyczna konfiguracja – do uruchomienia zasadniczej aplikacji nie jest wymagana żadna dodatkowa konfiguracja. Dodanie własnej jest opcjonalna dla osiągnięcia innych/nowych korzyści.
- Szybkość – tworzenie aplikacji z wykorzystaniem Spring Boot jest uproszczone co przekłada się szybszy i łatwiejszy proces developmentu.

2. **Spring Web MVC** framework zapewnia architekturę Model-View-Controller i gotowe komponenty, które mogą być wykorzystane do opracowania elastycznych i luźno powiązanych aplikacji internetowych. Wzorzec MVC powoduje oddzielenie różnych aspektów stosowania (logiki wejścia, logiki biznesowej i logiki UI), zapewniając jednocześnie luźne powiązania między tymi elementami.

3. **Spring Security** to framework, który służy do zabezpieczenia aplikacji. Skupia się ona na warstwie samej aplikacji i zajmuje się dwoma zagadnieniami: uwierzytelnianiem (sprawdzenie kim jest użytkownik, czyli logowanie wszelkiego rodzaju) i autoryzowaniem (sprawdzeniem czy użytkownik ma prawa do zasobów (stron, plików, zapytań itd.)

4. **Thymeleaf** jest silnikiem do generowania szablonów Java XML/XHTML/HTML5, który może pracować zarówno w środowisku sieciowym (opartym na Servletach), jak i poza nim. Jest lepiej przystosowany do wyświetlania XHTML/HTML5 w warstwie widoku aplikacji internetowych opartych na MVC, ale może przetwarzać dowolny plik XML nawet w środowiskach offline. Zapewnia pełną integrację ze Spring Framework.

W aplikacjach internetowych Thymeleaf ma być kompletnym substytutem JSP i implementuje koncepcję szablonów naturalnych: pliki szablonów, które można otwierać bezpośrednio w przeglądarkach i które nadal wyświetlają się poprawnie jako strony internetowe.

5. **Bootstrap** framework CSS, rozwijany przez programistów Twittera, wydawany na licencji MIT. Zawiera zestaw przydatnych narzędzi ułatwiających tworzenie interfejsu graficznego stron oraz aplikacji internetowych. Bazuje głównie na gotowych rozwiązaniach HTML oraz CSS  i może być stosowany m.in. do stylizacji takich elementów jak teksty, formularze, przyciski, wykresy, nawigacje i innych komponentów wyświetlanych na stronie. Framework korzysta także z języka JavaScript.

6. **SQLite** system zarządzania bazą danych oraz biblioteka C implementująca taki system, obsługująca język SQL (ang. Structured Query Language). Została stworzona przez Richarda Hippa i jest dostępna na licencji public domain.

7. **Project Lombok** jest biblioteką języka Java, która generuje kod, który programista potrzebuje za każdym razem przy tworzeniu nowych pól - np pola get oraz set. Działa ona w ten sposób, że w trakcie kompilacji, na podstawie określonych adnotacji generuje odpowiedni kod źródłowy.

8. **Hibernate**- framework do realizacji warstwy dostępu do danych (ang. persistence layer). Zapewnia on przede wszystkim translację danych pomiędzy relacyjną bazą danych a światem obiektowym (ang. O/R mapping). Opiera się na wykorzystaniu opisu struktury danych za pomocą języka XML, dzięki czemu można "rzutować" obiekty, stosowane w obiektowych językach programowania, takich jak Java bezpośrednio na istniejące tabele bazy danych. Dodatkowo Hibernate zwiększa wydajność operacji na bazie danych dzięki buforowaniu i minimalizacji liczby przesyłanych zapytań. Jest to projekt rozwijany jako open source. 


## 5. Model wdrożenia
Opsiuje różne fizyczne komponenty potrzebne do skonfigurowania platformy. Dodatkowo jest odpisana realizacja zadań przez poszczegolne komponenty.

Z racji, że aplikacja będzie obsługiwać kluczowe aktywności (t.j. wystawianie ocen, obecności itd.), system musi być wysoko dostępny (**HA** - High Available) i będzie mial dodatkowe infrastruktualne wymagania. 
Podstawą jest **macierz** NAS/SAN z dwoma kontrolerami + odpowiednia polityka **kopii zapasowych** oraz **synchronicznej replikacji**. **RPO** (Recovery Time Objective) wynosi 0, czyli nie mozemy pozwolic sobie na żadną utratę danych. **RTO** (Recovery Time Objective) może być wyższy, kosztem nienegocjowalnego RPO.
Serwer Apache Tomcat będzie udostępniał punkt dostępu do danych, ktore będą pobierane z serwera bazodanego **PostgreSQL**. Zarowno **Apache Tomcat** jak i **PostgrSQL** bedą znajdować się na wysokodostępnych maszynach wirtualnych kontrolowanych przez dedykowana platformę wirtualizacyjną. Opcjonalnie, aplikacja oraz baza danych może być uruchamiana jako tzw. **pod** w postaci dwóch **container**'ów kontrolowanych przez klaster orkiestracyjny. 

![infra](https://github.com/MWO-team2/Dziekanat/blob/documentation/docs/dziekanat.svg)

Mając gotową infrastrukturę, zainstalowanie aplikacji sprowadza się do dostosowania pliku **application-prod.properties** zgodnie z konfiguracją serwera baz danych, t.j. nalezy zmienić odpowiednio użytkownika oraz haslo:
~~~
spring.datasource.url=jdbc:postgresql://localhost:5432/dziekanat
spring.datasource.username=administrator
spring.datasource.password=somePassword
~~~

a następnie dodania pliku w formacie **war** do katalogu /opt/tomcat/webapps/ na serwerze **Apache Tomcat** 
