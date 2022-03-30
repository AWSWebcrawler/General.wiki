# Was ist Git?
Git ist ein weit verbreitetes Open-Source-Tool zur Versionierung von Software.

# Allgemeine Regeln
* Es wird **nicht** auf dem Masterbranch gearbeitet
* Pro Issue wird ein neuer Branch erstellt
* Wenn ein Issue bzw. ein Branch fertig ist, wird eine Pull Request auf Github erstellt
* Merges der Pull Request in den Master erfolgen erst am Sprintende (vorheriges Code-Review im Team)
* Bei beendetem Tagwerk soll der Branch ins Remote-Repository gepusht werden um Datenverlust zu vermeiden


# Regeln für Commit-Messages
![](https://cbea.ms/content/images/size/w2000/2021/01/git_commit_2x.png)

* Commit Messages sollten etwa 1-2 Sätze mit ca. 50 Zeichen umfassen und kurz und knapp erläutern, was getan wurde
* Zu Beginn sollte die Github-Issuenummer stehen (z.B. Issue #8)
* Commit Messages werden auf Deutsch verfasst

# Was sind gängige Git-Befehle?
### `git clone <url / repository name> [<target folder>]`
Klont das gewünschte Projekt aus dem Link bzw. hinterlegten Alias und legt es lokal ab
### `git status `
Zeigt Dateien an, die seit der letzten Version geändert wurden
### `git add <file name>`
Legt alle Dateien, die seit der letzten Version geändert wurden, in den Index ab (=> auch  "staged files" genannt), von dem aus dann der Commit (also die Dateiaktualisierung) durchgeführt wird
### `git commit -m <commit message>`
Führt den Commit lokal anhand der Dateien im Index mit der gewünschten Nachricht durch
### `git push [<server name> \<branch name>]`
Sollen die Änderungen nun auch auf das Git-Projekt und nicht nur lokal angewendet werden, muss gepusht werden. Der Push beinhaltet den Servernamen und den Branchnamen (z.B. `git push origin master`)
### `git fetch`
Überprüft das entfernte Repository nach Änderungen, wendet diese aber noch nicht auf den lokalen Code an.
### `git merge`
Merge lädt Änderungen (also macht einen fetch) und synchronisiert diese gegebenenfalls direkt in den lokalen Workspace
### `git pull`
Führt git fetch und git merge direkt zusammen in einem Befehl aus.
### `git branch`
Listet alle Branches auf
### `git branch <branch name>`
Legt einen neuen Branch mit dem angegebenen branch name an
### `git checkout <branch name>`
Wechselt auf den Branch mit dem angegebenen branch name
### `git restore <file name>`
Verwirft Änderungen an der Datei seit der letzten Version
### `git log [-p]`
Anzeige der im Repository vorgenommenen Commits. Mit `-p` wird auch angezeigt welche Zeilen genau geändert wurden. 
### `git log --oneline --graph`
Variante von `git log` bei welcher der Verlauf der der Branches graphisch aufgezeigt wird.
Weitere Infos zu git log unter folgendem Link. [https://git-scm.com/book/de/v2/Git-Grundlagen-Anzeigen-der-Commit-Historie](https://git-scm.com/book/de/v2/Git-Grundlagen-Anzeigen-der-Commit-Historie)

# Was ist ein Git-Tag?
Tags werden genutzt um einen bestimmten Zeitpunkt in der Versionshistorie zu kennzeichnen. Sie beschreiben den derzeitigen "Zustand" des Repositories. z.B. v1.7.3 oder v2.0.0
Tags sollten nicht gelöscht oder geändert werden, da sonst die zeitliche Bedeutung verloren gehen könnte.
### `git tag`
Anzeigen aller Tags
### `git show [-a] <tag>`
Anzeigen einzelner Tags und den damit markierten Commits. `-a` für annotierte Tags (als eigenes Objekt gespeichert; enthalten Daten des Taggers).
### `git tag <tag> [<targetcommit nr.>] [-m "<tag message>"]`
Erstellen von Tags für bestehende Commits. Message kann beschreibend für das Tag sein.
### `git checkout <tag>` 
Repository mit Stand des Tag Zeitpunkts wird angezeigt. **Achtung!** Commits in diesem Zustand erfolgen losgelöst von Branches und HEAD. Will man auf Zustand eines Releases aufsetzen dann bestenfalls Branch erstellen. 
