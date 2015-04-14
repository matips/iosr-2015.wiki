Czy Sahara monitoruje proces

Rozdzielić co robi się na poziomie pluginu, a czym zajmuje się OpenShift. 

Logika ubijania clastrów: 
* zakładając nową aplikację użytkownik zakłada cluster o jakiejś specyfikacji; nawet jak zmieni specyfikację to nic nie robimy
* przy usunięciu i tworzeniu aplikacji tworzymy lub usuwamy cluster:
* Cykl życia clustra:
  1. tworze aplikacje
  * pierwszy push,
    * tworzenie clustra
  * obliczenia, 
  * poprawki w aplikacji aplikację, 
  * push do tego samego repozytorium (ta sama aplikacja)
    * wróć do punktu obliecznia
  * usunięcie aplikacji
    * zniszczenie clustra

**to ma być w use case**

Więcej rzeczy ma być w githubie.  

Uzupełniamy confluenca o diagramy, przepływ danych w systemie, komponenty w systemie, jakie są między modułami interfejsy.  

**Kolejny etap**: implementacja -> tworzenie pluginu  
a) openShift -> tworzenie manifestu, komunikacja z Sharą (można na razie odłożyć)  
b) openSpark -> komunikacja z saharą  
c) sahara    -> iterfejs z openShiftem (tworzenie clustra, usunięcie) template z którego ma poestać cluster  
połączenie tego z 

Na za tydzień:
openSpark -> komunikacja z saharą
sahara -> interjejs z openShiftem (**jak zawołać saharę by utworzyła / zniszczyła cluster i ewentualnie wykonała na nim obliczenia**)
architektura systemu