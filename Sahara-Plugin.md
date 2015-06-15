Wstępna koncepcja pluginu

![](https://raw.githubusercontent.com/matips/iosr-2015/docs/Sahara_Plugin.png)

https://drive.draw.io/?#G0B-AfIyxSyW94NXRqSnE5cWxJWXM


Stworzony przez nas plugin do Sahary nazywa się `spark_mesos` (pełna nazwa: _Spark + Mesos_). Jest on oparty o istniejący plugin `spark` służący do stawiania Sparka w trybie standalone.

Plugin składa się z czterech skryptów:
* plugin.py - zawiera klasę `SparkMesosProvider` będącą głównym interfejsem pluginu. `SparkMesosProvider` implementuje [Plugin SPI](http://docs.openstack.org/developer/sahara/devref/plugin.spi.html). Metody związane ze skalowaniem klastra - `scale_cluster`, `decommission_nodes`, etc. - są niezaimplementowane i rzucają wyjątek będący częścią interfejsu (jest on rozumiany i odpowiednio przetwarzany przez wyższe warstwy).
* edp_engine.py - zawiera klasę `EdpEngine` która implementuje [Elastic Data Processing SPI](http://docs.openstack.org/developer/sahara/devref/edp.spi.html). `EdpEngine` dziedziczy z podstawowej implementacji EDP dla Sparka (znajdującej się w katalogu `services/edp`. Ponieważ dla połączenia Spark+Mesos to Mesos zajmuje się zarządzaniem zadaniami, a główną rolą EDP jest bycie interfejsem dla zarządzania zadań, większość metod podstawowej implementacji EDP jest tu nadpisana - przystosowana do pracy z Mesosem.
* node_starter.py - zawiera wywołania metod Sahary składające się na uruchomienie elementów klastra, tj. namenode, datanode'ów, mastera i slave'ów.
* config_helper.py - zawiera funkcje pomocnicze dla konfiguracji elementów klastra, jest w znacznej mierze przystosowany z pluginu `spark`.
