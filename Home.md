Welcome to the WebBaKI wiki!

Einrichtung des Webservers

# 1. MariaDB aufsetzen

 ## 1.1 Installation
  _sudo apt-get install mariadb-server_

  _sudo systemctl start mariadb.service_

 ## 1.2 Konfiguration
  (Standart setup-script zur Einrichtung; Fragen nach gebrauch beantworten)

  _sudo mysql_secure_installation_

 ## 1.3 DB-User anlegen
  _sudo mariadb_
  

(öffnet MariaDB Konsole)
  (neuen localhost user zum benutzen der Datenbank erstellen)

  Folgenden command eingeben:

  _GRANT ALL ON . TO 'hier kommt der username'@'localhost' IDENTIFIED BY 'hier das PW' WITH GRANT OPTION;_

  (Anmeldung: mysql -u hier kommt der username -p (mit Anschließender passwd-Eingabe) (-u option für Angabe eines users; -p option für Angabe des Passworts; passwd nicht im Command benutzen, da ‘bad practice’; commands und dadurch passwd könnte eventuell in log files eingesehen werden)

## 1.4 DB aufsetzen
beim erstellten mysql-nutzer anmelden, die neue Datenbank erstellen und setup.sql und initial.sql ausführen:

_mysql -u hierDerBenutzername -p_

_create database name der Datenbenk;_

_use name der Datenbank;_

_source ./relative/path/to/setup.sql;_

_source ./relative/path/to/initial.sql;_

(setup.sql und initial.sql sind in notion)


# 2. SpringBoot und Maven

Es werden Java und JDK benötigt

_sudo apt install openjdk-17-jdk_

prüfen ob vorhanden mit:

_java -version_

Maven installieren (zum bauen der .jar)

_sudo apt-get install maven_

Sollte Fehler werfen, deshalb:

application.properties anlegen und in WebBaKI-Order ablegen

pom.xml bearebeiten (siehe Notion WEB-Deployment PDF)

# 3. Application starten

Code von Git auf Server in opt-Verzeichnis klonen

mit maven die .jar bauen

_sudo mvn clean package_

jar ausführen:

_java -jar NameDerJar.jar_

# 4. Autodeploy

