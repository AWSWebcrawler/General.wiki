# Einfacheres Tutorial zum Builden und Deployen unserer Applikation aus GIT nach AWS
Es wird der Code aus unserem privaten AWS Engineering Repo genommen, dahin müssten die Änderungen übernommen werden (hat bisher Matthias W. gemacht, ggf. mit ihm absprechen) Link zum Repo: https://github.com/AWSWebcrawler/ScraperDeploymentTest
## Build des Image + Ablage in ECR
1. AWS CodeBuild öffnen <br>
2. Build projects -> scraperdeploymenttest <br>
3. oben rechts "start build" <br>
4. Wenn der build erfolgreich durchgelaufen ist, wird automatisch in ECR ein neues Image abgelegt <br>

## Überprüfen ob das neue Image in ECR liegt
1. AWS Elastic Container Registry öffnen <br>
2. Repositories -> scraperdeploymenttest <br>
3. hier in Spalte "image tag" in die Zeile "latest" schauen, dort in die Spalte "pushed at" schauen -> Datum + Uhrzeit passend? <br>
## Update der Lambdafunktion <br>
Damit die Lambdafunktion die neue Version des Image zieht, folgende Schritte ausführen: <br>
1. Lambda -> Functions -> RealScraperDeploymentTest <br>
2. Unter dem Reiter "Image" rechts "deploy new image" drücken <br>
3. Im neuen Fenster "browse new image" drücken <br>
4. in Dropdown Liste "scraperdeploymenttest" wählen <br>
5. in der Liste unten dann das gewünschte Image (idR. "latest") auswählen, auswahl mit "select image" bestätigen <br>
6. Mit "save" Änderungen speichern und warten bis die Lambdafunktion upgedatet ist :) <br>

