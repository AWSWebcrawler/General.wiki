Git kann über eine Kommandozeile bzw. über einen GUI-Client (wie z.B. Sourcetree), oder direkt integriert in der IDE verwendet werden.

# Installation für Kommandozeile
Die Git-Bash kann über die folgende [Seite](https://git-scm.com/downloads) für alle gängigen Betriebssysteme heruntergeladen werden.
Die dort heruntergeladene Git*.exe muss dann ausgeführt und die Installation beendet werden. Das genaue Customizing ist euch überlassen, es wird aber empfohlen einfach die Standardeinstellungen zu übernehmen. Nach der Installation sollte die GIT Bash im Startmenü zu finden sein. Dabei handelt es sich um eine Shell, die eine simple Nutzung von Git ermöglicht.

Mit `git --version` kann die aktuelle Git-Version angezeigt werden.

Als erstes sollte mit `git config --global user.name` der voreingestellte Name überprüft und gegebenenfalls mit `git config --global user.name "<name>"` angepasst werden.

Anschließend sollte mit `git config --global user.email` die voreingestellte E-Mail überprüft werden und gegebenenfalls mit `git config --global user.email "<email>"` durch z.B. die THI-Mail geändert werden.