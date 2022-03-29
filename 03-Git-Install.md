Git kann über eine Kommandozeile bzw. über einen GUI-Client (wie z.B. Sourcetree), oder direkt integriert in der IDE verwendet werden.

# Installation für Kommandozeile
Die Git-Bash kann über die folgende [Seite](https://git-scm.com/downloads) für alle gängigen Betriebssysteme heruntergeladen werden.
Die dort heruntergeladene Git*.exe muss dann ausgeführt und die Installation beendet werden. Das genaue Customizing ist euch überlassen, es wird aber empfohlen einfach die Standardeinstellungen zu übernehmen. Nach der Installation sollte die GIT Bash im Startmenü zu finden sein. Dabei handelt es sich um eine Shell, die eine simple Nutzung von Git ermöglicht.

Mit `git --version` kann die aktuelle Git-Version angezeigt werden.

Als erstes sollte mit `git config --global user.name` der voreingestellte Name überprüft und gegebenenfalls mit `git config --global user.name "<name>"` angepasst werden.

Anschließend sollte mit `git config --global user.email` die voreingestellte E-Mail überprüft werden und gegebenenfalls mit `git config --global user.email "<email>"` durch z.B. die THI-Mail geändert werden.

Nun kann die eigentliche Arbeit durch das Initiieren eines neuen bzw. Klonen eines bestehenden Projekts beginnen.

## Klonen eines Remote-Repositories (Kommandozeile)

Mit den Befehlen `pwd` zum Anzeigen des aktuellen aktiven Verzeichnisses, `cd <path name>` zum Navigieren in andere Ordner und `mkdir <folder name>` zum Erstellen eines Ordners kann zum gewünschten Pfad navigiert werden.

Mit `git init` wird der aktive Ordner dafür vorbereitet Repositories zu speichern.

Anschließend kann mit `git remote add <name> <url>` ein Remote-Repository in Git registriert werden. Bei \<name> handelt es sich um einen Namen, der lokal vergeben wird. Bei \<url> handelt es sich um den Web-Pfad zum Repository.

`git clone <url / name> [<target folder>]` klont dann das Projekt in den gewünschten Ordner. Um einen anderen Branch zu klonen muss die variable `-b <branchname>` zum Befehl hinzugefügt werden. `git clone -b <branchname> <url/repository name> [<target folder>]`

# Installation von Sourcetree (Git GUI) (Nur Windows und Mac OS)
Bei Sourcetree handelt es sich um eine kostenlose grafische Oberfläche für Git. Sie bietet hilfreiche Visualisierung der Aufzweigung und des Verlaufs von Branches und ermöglicht einen schnellen Überlick über geänderte Code-Zeilen der jeweiligen Commits. Ebenso ist die Nutzung von Git losgelöst von der Kommandozeile möglich, was für den Otto Normalverbraucher von Vorteil ist. 

Die Anwendung kann auf folgender Seite heruntergeladen werden. [https://www.sourcetreeapp.com/](https://www.sourcetreeapp.com/)

Die heruntergeladene Setup-Datei wie gewohnt ausführen.
Im ersten Dialogschritt einfach auf "Überspringen" klicken, da wir ja nicht mit Bitbucket arbeiten.
![2022-03-27_14h41_21](https://user-images.githubusercontent.com/102309432/160282099-babf81c6-84ff-45af-a7dc-cef9aef68956.png)

In meinem Fall war Git bereits auf meinem Rechner installiert, was vom Installations-Wizard erkannt wurde. Ist das bei euch nicht der Fall, dann einfach das Feld bei Git angehakt lassen und das Versionsverwaltungsprogramm wird automatisch für euch heruntergeladen. Der Haken bei Mercurial kann entfernt werden. Es handelt sich dabei um eine Alternative zu Git, welche jedoch in unserem Fall nicht benötigt wird. Windows Nutzern wird empfohlen unter "erweiterte Optionen" die Funktion zur automatischen Korrektur des Zeilenumbruch-Verhaltens zu aktivieren. Kurz und knapp erklärt: Windows nutzt andere Steuerzeichen für einen Zeilenumbruch als Linux und Mac OS. Ohne die Korrektur kann es auf Windows vorkommen das Dateien, die von Mac/Linux kommen, nicht richtig formatiert werden. 

![2022-03-27_14h46_00](https://user-images.githubusercontent.com/102309432/160282103-8dc1a166-5a68-4039-a712-768ff459ba17.png)

Wie auch schon auf der Kommandozeile muss man einen Namen und eine E-Mail konfigurieren, womit dann die Commits gekennzeichnet werden.
![2022-03-27_14h46_14](https://user-images.githubusercontent.com/102309432/160282107-bf2d236f-f402-4515-9d47-39cd695af141.png)

Die Verbindung zu einem Remote Repository über SSH ist ein Weg um eine authentifizierte Verbindung für push und pull herzustellen und bietet damit eine Alternative zur Authentifizierung über Username und Password (bzw. Personal access token). Ich habe bis jetzt nur Erfahrungen mit dem Github Access Token gemacht, also verzichte ich an dieser Stelle auf den SSH-Key.
![2022-03-27_14h46_30](https://user-images.githubusercontent.com/102309432/160282124-e5bce2d5-1768-485d-8206-7d7ddd8e8665.png)


## Klonen eines Remote-Repositorys (Sourcetree)
Um ein Repository zu klonen ist es gut erstmal euren Github Account in Sourcetree hinzuzufügen. Das geht am einfachsten über OAuth (Open Authorization). Letztendlich öffnet sich ein Browserfenster über das ihr authentifiziert werdet bzw. euch authentifizieren könnt.  
![2022-03-27_15h12_28](https://user-images.githubusercontent.com/102309432/160283351-26ca92cb-688f-46db-a1eb-9c9a30da22a9.png)

![2022-03-27_15h14_07](https://user-images.githubusercontent.com/102309432/160283357-892a6bfa-8cf6-4e0c-a44a-af75820401d8.png)
![2022-03-27_15h14_15](https://user-images.githubusercontent.com/102309432/160283371-11feaea3-6950-4ce8-b020-38008f32415f.png)
##  
Mit verbundenem Account werden euch auch gleich eure eigenen Repos und auch die von euren Organisationen angezeigt. Von dort aus ist das Klonen nur noch ein paar einfache Klicks entfernt (siehe Bilder).
![2022-03-27_15h14_52](https://user-images.githubusercontent.com/102309432/160283376-f1478f5b-8963-4c82-9065-78d7da6f1f97.png)
![2022-03-27_15h15_02](https://user-images.githubusercontent.com/102309432/160283378-32e63c18-b589-43c4-b252-520187d46db2.png)
![2022-03-27_15h16_16](https://user-images.githubusercontent.com/102309432/160283382-dbbabbb8-0065-4177-b507-1570bc954b18.png)
##  
Wenn man das Remote Repository in ein lokales geklont hat bekommt man die selben Optionen wie mit Git auf der Kommandozeile.

![2022-03-27_15h17_08](https://user-images.githubusercontent.com/102309432/160283384-1ac87a80-a8d0-45e4-b30d-50cf060cbddd.png)

So sieht man unter "Commit" diesmal graphisch die staged bzw unstaged Files und bekommt auch ein Textfeld für die Commit Message geboten.

![2022-03-29_15h52_26](https://user-images.githubusercontent.com/102309432/160627495-6d79587a-ce50-4428-ab60-0ceef0eb0717.png)



