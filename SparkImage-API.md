Każdy node wystartowany z przygotowanego obrazu wystawia dwa skrypty dostępne w jego PATHie.

Każdy skrypt kończy się kodem błędu 0 w przypadku powodzenia lub innym w przypadku błędu. W obu przypadkach zwracana wartość / komunikat błędu jest wypisywany na standardowe wyjście.

Skrypt _node-admin.sh_ pozwala na włączanie/wyłączenie mastera/slave'a aplikacji Apache Mesos. Argument _MASTER_HOSTNAME_ jest wymagany w przypadku włączanie slave'a.

Skrypt _job.sh_ służy do zarządzania zadaniami. Może być wywoływany na dowolnej maszynie. _JAR_PATH_ w obecnej wersji obsługuje ścieżki lokalne (plik musi być widoczny na każdym slave'ie) lub ścieżki HDFS - "hdfs://".

W przypadku wysyłania Job'a, skrypt wypisuje na standardowe wyjście FRAMEWORK_ID które może być potem użyte do pobrania statusu przy pomocy `job.sh status FRAMEWORK_ID`. 
Status jest zwracany w postaci JSON'owej listy obiektów. Każdy obiekt tej listy odpowiada jednemu "task"'owi w danym "frameworku". Dostępne pola to: "id" oraz "state". Przykładowe użycie `job.sh status FRAMEWORK_ID`:

    root@ubuntu:~# job.sh status 20150504-120428-251789322-5050-1672-0020
    [{"state": "TASK_STAGING", "id": "1"}, {"state": "TASK_RUNNING", "id": "0"}]

Użycie skryptów:

    node-admin.sh start|stop master|slave [MASTER_HOSTNAME]
    job.sh (submit CLASS JAR_PATH)|(status FRAMEWORK_ID)