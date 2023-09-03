# neuer Order webbaki-dev

 - im opt-Verzeichnis wird ein neuer Order `webbaki-dev` angelegt

 - alle Inhalte von `webbaki-admin` werden in `webbaki-dev` kopiert

 - `webbaki-dev` übernimmt den build-Prozess und `webbaki-admin` bekommt einen neuen Ordner zum hochladen auf Github

In webbaki-admin wird ein neuer Ordner `testgit` angelegt.

in `testgit`

 - teste mit `git --version` ob git installiert ist, ansonsten installieren mit `sudo apt install git`

danach in `testgit` den befehl `git init` ausführen

der Ordner müssten jetzt `testgit.git` heißen

Danach git einrichten:

`git config --global user.name "Your Name"`
 
`git config --global user.email "youremail@domain.com"`

und mit `git config --list` prüfen

Wenn man jetzt ein Repository klont, kann man da auch vom Server aus reinpuschen, sofern Berechtigungen vorhanden sind.

in webbaki-dev wird das `autodeploy.sh` jetzt erweitert

Vorher erstellen wir ein expect-Script. Wenn wir pushen, braucht git ein Passwort, das manuell eingegeben werden soll.

Das Expect-Script kann das für uns erledigen

`sudo nano expect.exp`

#!/bin/expect

set timeout -1
spawn ./push_script.sh
`
expect "Password for 'https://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@github.com':"

send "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\n"

expect eof`




