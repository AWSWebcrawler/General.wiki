Git kann über eine Kommandozeile bzw. über einen GUI-Client (wie z.B. Sourcetree), oder direkt integriert in der IDE verwendet werden.

# Installation für Kommandozeile
Die Git-Bash kann über die folgende [Seite](https://git-scm.com/downloads) für alle gängigen Betriebssysteme heruntergeladen werden.
Die dort heruntergeladene Git*.exe muss dann ausgeführt und die Installation beendet werden. Das genaue Customizing ist euch überlassen, es wird aber empfohlen einfach die Standardeinstellungen zu übernehmen. Nach der Installation sollte die GIT Bash im Startmenü zu finden sein. Dabei handelt es sich um eine Shell, die eine simple Nutzung von Git ermöglicht.

Mit `git --version` kann die aktuelle Git-Version angezeigt werden.

Als erstes sollte mit `git config --global user.name` der voreingestellte Name überprüft und gegebenenfalls mit `git config --global user.name "<name>"` angepasst werden.

Anschließend sollte mit `git config --global user.email` die voreingestellte E-Mail überprüft werden und gegebenenfalls mit `git config --global user.email "<email>"` durch z.B. die THI-Mail geändert werden.

Nun kann die eigentliche Arbeit durch das Initiieren eines neuen bzw. Klonen eines bestehenden Projekts beginnen.

# Klonen eines Remote-Repositories

Mit den Befehlen `pwd` zum Anzeigen des aktuellen aktiven Verzeichnisses, `cd <path name>` zum Navigieren in andere Ordner und `mkdir <folder name>` zum Erstellen eines Ordners kann zum gewünschten Pfad navigiert werden.

Mit `git init` wird der aktive Ordner dafür vorbereitet Repositories zu speichern.

Anschließend kann mit `git remote add <name> <url>` ein Remote-Repository in Git registriert werden. Bei \<name> handelt es sich um einen Namen, der lokal vergeben wird. Bei \<url> handelt es sich um den Web-Pfad zum Repository.

`git clone <url / name> [<target folder>]` klont dann das Projekt in den gewünschten Ordner. Dabei wird immer der main/master Branch geklont. Um einen anderen Branch zu klonen muss die variable `-b <branchname>` zum Befehl hinzugefügt werden. `git clone -b <branchname> <url/repository name> [<target folder>]`