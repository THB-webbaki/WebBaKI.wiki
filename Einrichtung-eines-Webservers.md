# 1. MariaDB aufsetzen

 ## 1.1 Installation
  `_sudo apt-get install mariadb-server_`

  `_sudo systemctl start mariadb.service_`

 ## 1.2 Konfiguration
  (Standart setup-script zur Einrichtung; Fragen nach gebrauch beantworten)

  `_sudo mysql_secure_installation_`

 ## 1.3 DB-User anlegen
  `_sudo mariadb_`
  

(öffnet MariaDB Konsole)
  (neuen localhost user zum benutzen der Datenbank erstellen)

  Folgenden command eingeben:

  `_GRANT ALL ON . TO 'hier kommt der username'@'localhost' IDENTIFIED BY 'hier das PW' WITH GRANT OPTION;_`

  (Anmeldung: mysql -u hier kommt der username -p (mit Anschließender passwd-Eingabe) (-u option für Angabe eines users; -p option für Angabe des Passworts; passwd nicht im Command benutzen, da ‘bad practice’; commands und dadurch passwd könnte eventuell in log files eingesehen werden)

## 1.4 DB aufsetzen
beim erstellten mysql-nutzer anmelden, die neue Datenbank erstellen und setup.sql und initial.sql ausführen:

`_mysql -u hierDerBenutzername -p_`

`_create database name der Datenbenk;_`

`_use name der Datenbank;_`

`_source ./relative/path/to/setup.sql;_`

`_source ./relative/path/to/initial.sql;_`

(setup.sql und initial.sql sind in notion)


# 2. SpringBoot und Maven

Es werden Java und JDK benötigt

`_sudo apt install openjdk-17-jdk_`

prüfen ob vorhanden mit:

`_java -version_`

Maven installieren (zum bauen der .jar)

`_sudo apt-get install maven_`

Bevor man die .jar baut:

Code von Git auf Server in opt-Verzeichnis klonen

application.properties anlegen und in WebBaKI-Order ablegen

pom.xml bearebeiten (siehe Notion WEB-Deployment PDF)

# 3. Application starten

mit maven die .jar bauen

_sudo mvn clean package_

jar ausführen:

_java -jar NameDerJar.jar_

# 4. Autodeploy

in webbaki-admin: 

`sudo nano autodeploy.sh`

    systemctl stop webbaki

    apt-get update

    apt get upgrade -y

    cd /opt/webbaki-admin

    rm -rf WebBaKi

    git clone https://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@github.com/THB-webbaki/WebBaKI

    cp application.properties /opt/webbaki-admin/WebBaKI/WeBBAKI/src/main/resources

    cd /opt/webbaki-admin/WebBaKI/WeBBAKI

    rm -rf target/WeBBAKI-0.0.1-SNAPSHOT.jar

    mvn clean package

    systemctl start webbaki


## nginx und autodeploy.sh automatisieren

`sudo apt-get install nginx`

nginx anpassen unter /etc/nginx/conf.d/

webbaki.conf anlegen:

    server{
        # ssl config
        listen 443 ssl;
        include snippets/snakeoil.conf;

        server_name webbakiPNT.th-brandenburg.de;
        #root /home/webbaki/WeBBAKI_2.0/WeBBAKI;

        location / {
             proxy_pass <http://localhost:8080/>;
             #proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
             #proxy_set_header X-Forwarded-Proto $scheme;
             #proxy_set_header X-Forwarded-Port $server_port;
        }
    }

nach Fehlern prüfen 

`sudo nginx -t`

und nginx neu starten

`sudo systemctl restart nginx`

# Webbaki Service für systemctl

`sudo nano /etc/systemd/system/webbaki.service`

    [Unit]

    Description=Spring Boot WeBBAKI

    After=syslog.target

    After=network.target

    [Service]

    User=root

    Type=simple

    ExecStart=/usr/bin/java -jar /opt/webbaki-admin/WebBaKI/WeBBAKI/target/WeBBAKI-0.0.1-SNAPSHOT.jar

    Restart=always

    StandardOutput=journal

    StandardError=journal

    SyslogIdentifier=webbaki

    [Install]

    WantedBy=multi-user.target

dann: 

`sudo systemctl daemon-reload`

`sudo systemctl start webbaki`

`sudo systemctl enable webbaki`

# Täglicher Cronjob

`sudo crontab -e`

m h dom mon dow command
0 * * * * /opt/webbaki-admin/autodeploy.sh

# Error Logging

system Error Log:  
sudo cat /var/log/syslog  
(clear the error log: sudo truncate -s 0 /var/log/syslog) 
mögliche nginx Error bei:  
sudo cat /var/log/nginx/error.log  


# Slowloris

## Angriff indentifizieren

`netstat -nalt | grep :80 | grep ESTA -c`

zählt aktive Verbindungen

`netstat -nalt | grep :80 | grep ESTA` gibt die VErbindungen aus


##  NGINX worker connections limit

liegt bei 
    /etc/nginx/nginx.conf

anpassen von

    events {
        worker_connections 768;
    }

zu

    events {
        worker_connections 100000;
    }

## system open file limit
    
überprüfen mit 

`cat /proc/sys/fs/file-max`

    max@webbaki-entwicklung:/etc/nginx$ cat /proc/sys/fs/file-max
    9223372036854775807

ist groß genug...

Wenn nicht, dann in 
    
    /etc/sysctl.conf

auf 

    fs.file-max = 500000

setzen

## user’s open file limit

in www-data console gehen; hat keine shell, deshalb das -s

`sudo su - www-data -s /bin/bash`

Limit: 

`ulimit -n`

Hard Limit: 

`ulimit -Hn`

Soft Limit: 

`ulimit -Sn`

Normalerweise ist das Soft Limit bei 1024 und das Hard Limit bei 4096.

Wenn ja, dann unter 

    /etc/security/limits.conf

anheben auf:

    *                soft    nofile          102400
    *                hard    nofile          409600
    www-data         soft    nofile          102400
    www-data         hard    nofile          409600

## NGINX’s worker number of open files limit

nginx limitiert die Anzahl der open files auch ... also anpassen

`ps aux | grep nginx`

dann kommt etwas ähnliches wie das raus:

    root      1095  0.0  0.0  85880  1336 ?        Ss   18:30   0:00 nginx: master process /usr/sbin/nginx
    www-data  1096  0.0  0.0  86224  1764 ?        S    18:30   0:00 nginx: worker process
    www-data  1097  0.0  0.0  86224  1764 ?        S    18:30   0:00 nginx: worker process
    www-data  1098  0.0  0.0  86224  1764 ?        S    18:30   0:00 nginx: worker process
    www-data  1099  0.0  0.0  86224  1764 ?        S    18:30   0:00 nginx: worker process

Eine www-data id nehmen (z.B. 1095) und benutzen:

`cat /proc/1096/limits`

    Max open files            1024                 4096                 files

Max open files ist noch bei 1024

`/etc/nginx/nginx.conf`

    worker_rlimit_nofile 102400;

einfügen

Sollte ungefähr so aussehen:

    user www-data;
    worker_processes auto;
    pid /run/nginx.pid;
    include /etc/nginx/modules-enabled/*.conf;

    worker_rlimit_nofile 102400; 

    events{ ...

unbedingt am Anfang vor den 
    envents 
eintragen.











    


