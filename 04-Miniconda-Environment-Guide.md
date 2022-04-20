Downloadlink: [Miniconda](https://docs.conda.io/en/latest/miniconda.html)

# Was ist Conda(MiniConda)
Conda ist ein sprachunabhängiger und plattformübergreifender Paketmanager der standardmäßig mit der Python-Distribution Anaconda ausgeliefert wird. Bei Miniconda handelt es sich um eine minimal Installation von Conda. Paketmanager kümmern sich um Installieren, Aktualisieren und Entfernen von Bibliotheken von Drittanbietern. Eine Besonderheit an Conda ist, dass sich damit auch virtuelle Umgebungen für Anwendungen verwalten lassen. Das ist besonders hilfreich wenn für eine Anwendung bestimmte Versionsabhängigkeiten zu Bibliotheken bestehen, da man einfach eine dedizierte Ablaufumgebung mit passenden Versionen bereitstellen kann.   

## Environment erstellen: 
`conda create --name <environment name> <program name>`

## Environment wechseln:
**Linux, OS X:** ``source activate snowflakes``

**Windows:**  ``activate snowflakes``

## Environments auflisten:
`conda info --envs` oder `conda env list`

\* markiert das aktuelle Environment

## Environment exportieren
``conda env export --name <Environment name> > environment.yml``

Die .yml Datei kann dann über GitHub für andere bereitgestellt werden.


## Environment importieren
``conda env create -f environment.yml``

# Weitere hilfe im Cheat Sheet
[Cheat Sheet](https://docs.conda.io/projects/conda/en/latest/_downloads/843d9e0198f2a193a3484886fa28163c/conda-cheatsheet.pdf)
