# Manuelles Deployment von Dockerimages nach AWS

## Voraussetzung für Docker
Euer PC muss Virtualisierung aktiviert haben. Dazu öffnet ihr den Taskamanager -> Leistung -> CPU -> rechts unten steht Virtualisierung. Falls dort "deaktiviert" steht, googelt bitte euer Mainboard und sucht euch ein Tutorial, wie ihr im BIOS die Virtualisierung aktivieren könnt. Da dieser Schritt höchst individuell ist, muss sich jeder von euch das Tutorial selber suchen. Die Einstellung diesbezüglich heißt häufig SMV.

Um Docker for Desktop nutzen zu können, braucht Ihr noch ein WSL2 "Backend". Ich kann hier Ubuntu empfehlen. Gebt einfach in eure bevorzugte command line "wsl --install" ein und ihr werdet durch die Installation geleitet. Ubuntu wird gleich mitinstalliert.
Hier findet Ihr auch eine Anleitung zum Installieren von WSL:
[WSL Install Guide](https://docs.microsoft.com/en-us/windows/wsl/install)

Manchmal installiert sich WSL1 statt WSL2, unter [WSL Install Guide](https://docs.microsoft.com/en-us/windows/wsl/install) findet ihr auch eine Anleitung wie ihr von Version 1 auf 2 upgraden könnt.
Um zu überprüfen welche Version ihr von WSL installiert habt, könnt "wsl -l -v" in der Windows command line eingeben, dort steht dann die aktuell genutzte Version.

## Installation von Docker for Desktop
Unter folgendem Link findet Ihr die Anleitung für die Installation von Docker für Windows:
[Docker Install Guide](https://docs.docker.com/desktop/windows/install/)
Beim ersten Ausführen der der heruntergeladenen Datei unbedingt den Haken bei "Use WSL2 instead of Hyper-V" setzen! 

## Erste Schritte

Nach der Installation startet ihr Docker, oben Rechts auf Settings -> Ressources -> Advanced -> Ubuntu aktivieren -> Apply and restart.
Daraufhin schließt ihr die Settings,  im "Hauptmenü" seht ihr einen "Get Started" Button, hier werdet ihr durch ein kurzes Tutorial in Docker for Desktop eingeführt und werdet dadurch ein erstes Testimage bauen.

## Klonen aus GIT, build und deploy des Image

1. Schritt: <br>
Ubuntu starten
2. Schritt: <br>
Docker Desktop starten
3. Schritt: <br>
Wechselt in ~ (homedirectory) mittels "cd ~" <br>
dort "mkdir images" ausführen, somit erstellt ihr in ~ ein Directory "images" <br>
dann "cd ~/images" um in den neuen Ordner zu wechseln. 
4. Schritt: <br>
Hier klont ihr unser GIT "AWS Repo" rein. (https://github.com/AWSWebcrawler/ScraperDeploymentTest) - hier Verweise ich auf unsere GIT Anleitung wie man in der Commandline Repositorys klont. <br>
in "~/images" führt ihr folgendes aus: <br>
git clone https://github.com/AWSWebcrawler/ScraperDeploymentTest <br>
Eingabe Username: \<euer GIT-Name> <br>
Eingabe Passwort: hier generiert ihr euch in GIT unter Settings -> ganz links unten Developer Settings -> einen neuen personal Access Token (einfach alles anhaken), diesen Token könnt ihr mittels Rechtsklick (nur 1x ausführen, da das Passwortfeld hidden ist) einfügen -> Enter

5. Schritt: <br>
Wechsel in ~ (homedirectory) "cd ~" <br>
Erstellen awsdir "mkdir awsdir" <br>
Wechsel in awsdir "cd awsdir" <br>
Hier folgende Befehle nacheinander ausführen um die AWS CLI herunterzuladen: <br> <br>
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip" <br>
unzip awscliv2.zip <br>
sudo ./aws/install <br> <br>
Um jetzt eure Logindaten zu hinterlegen "aws configure" ausführen. <br>
(steht alles in der "new_user_credentials.csv" die uns Philipp in Keybase hinterlegt hat - nutzt bitte wieder nur eure Daten!) <br>
- AWS Access Key einfügen <br>
- Secret Access Key einfügen <br>
- "eu-central-1" einfügen <br>
- einfach Enter zum überspringen drücken <br>

6. Schritt:
Sobald ihr die Schritte durchgeführt habt, geht ihr in AWS -> Elastic Container Registry -> scraperdeploymenttest
Rechts oben ist ein Button "View Push Commands".
Ihr wechselt jetzt wieder in den Ordner, in den ihr das GIT geklont habt. Dort führt Ihr die Schritte aus, die euch unter "View Push Commands" angezeigt werden.

**Bei jeder Codeänderung müsst ihr diese natürlich wieder in euer lokales Repository klonen und dann ab Schritt 6 weitermachen.**

Sobald Ihr diese Schritte durchlaufen habt, sollte ein neues Image in ECR/scraperdeploymenttest entstehen.
