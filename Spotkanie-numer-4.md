Czy Sahara monitoruje proces

Rozdzielić co robi się na poziomie pluginu, a czym zajmuje się OpenShift. 

Logika ubijania clastrów: 
- zakładając nową aplikację użytkownik zakłada claster o jakiejś specyfikacji; nawet jak zmieni specyfikację to nic nie robimy
- cleenup timeoutem / specjalny manifest
- ALBO:  przy usunięciu i tworzeniu aplikacji tworzymy lub usuwamy cluster; tworze aplikacje, pierwszy push, obliczenia, poprawiam aplikację, push do tej samej aplikacji -> ten sam cluster, usuwam aplikację -> usuwam cluster

**to ma być w use case**

Więcej rzeczy ma być w githubie. 

Uzupełniamy confluenca o diagramy, przepływ danych w systemie, komponenty w systemie, jakie są między modułami interfejsy. 

**Kolejny etap**: implementacja -> tworzenie pluginu
a) openShift -> tworzenie manifestu, komunikacja z Sharą (można na razie odłożyć)
b) openSpark -> komunikacja z saharą
c) sahara    -> iterfejs z openShiftem (tworzenie clustra, usunięcie) template z którego ma poestać cluster
połączenie tego z 