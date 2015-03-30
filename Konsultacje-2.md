# Notakta ze spotkania numer 2: 

Będziemy rozwijać integrację z jarl

3 tygodnie na kolejny etap. Określimy wymagania i projekt systemu. 

## Rzeczy do przygotowania na 31/03:
- Zalogoawć się na przesłane dane. 

### Mateusz:
- napisać "Feke'owy Cardrige"
- zbadać sposób deploymentu OpenShift'a

### Rafał: 
- architektura Sparka, typy węzła, procesy
- deployment sparka (już nie tylko lokalnie, ale na tych danych)

### Konrad:
- demo OpenStacka
- wstępna propozycja architektury (czy to co jest poniżej ma sens)



# Architektura systemu
Spark -–[cardige]--> OpenShift (tworzy cluster) –-> Sahara deploy'uje z templatu

OpenShift przesyła przez EDP do Sparka zadanie do policzenia stworzone przez użytkownika
Należy podjąć decyzję skąd zaciągamy dane - ze Swifta czy z Data Source Sahary. Należy zadbać o integracja z kontami użytkownika. Swift? 
Itegracja ze storeagem, API

Upstream: integracja Sahara+Spark ze Swiftem:
https://blueprints.launchpad.net/sahara/+spec/edp-spark-swift-integration

## Cardrige 
Zawiera metadane takie jak:
- rozmiar clastra, 
- położenie danych wejściowych i wyjściowych, 
- czas życia clastra 
- sposób niszczenia clastra
- sposób reużywania clastrów
