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

![UML Class Diagram](https://github.com/MWO-team2/Dziekanat/blob/documentation/docs/DeanOffice.png)

## 4. Model implementacji

## 5. Model wdrożenia
Opsiuje różne fizyczne komponenty potrzebne do skonfigurowania platformy. Dodatkowo jest odpisana realizacja zadań przez poszczegolne komponenty. 