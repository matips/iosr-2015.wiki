Każdy node wystartowany z przygotowanego obrazu wystawia dwa skrypty dostępne w jego PATHie.

Skrypt _node-admin.sh_ pozwala na włączanie/wyłączenie mastera/slave'a aplikacji Apache Mesos. Argument _MASTER_HOSTNAME_ jest wymagany w przypadku włączanie slave'a.

Skrypt _job.sh_ służy do zarządzania zadaniami. Może być wywoływany na dowolnej maszynie. _JAR_PATH_ w obecnej wersji obsługuje ścieżki lokalne (plik musi być widoczny na każdym slave'ie) lub ścieżki HDFS - "hdfs://".

    node-admin.sh start|stop master|slave [MASTER_HOSTNAME]
    job.sh submit CLASS JAR_PATH