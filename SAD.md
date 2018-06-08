# Architektura systemu (**SAD**)

## Autorzy: 
* Olimp Bockowski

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
