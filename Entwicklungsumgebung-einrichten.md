# Entwicklungsumgebung einrichten

Zunächst sollte die aktuelle Version von Python installiert sein (Version 3.14.3). Das in der Regel ebenfalls vorhandene Python 2.x.x kann man ignorieren und man sollte es auch nicht aus dem System entfernen. Download von Python von: [www.python.org](https://www.python.org/downloads/release/python-3143/).

Um zum Source Code beitragen zu können, muss man zunächst einen Github Account anlegen, seinen public SSH key in github hinterlegen und das Repository in Github "Forken". Dadurch erhält man einen eigenen Arbeitsbereich bei Github, in dem man den Sourcecode munter anpassen und Änderungen später per "Pull Request" in das Haupt-Repository einfügen kann. Wie das geht, steht unter [GitHub-Account einrichten](GitHub-Account-einrichten).

Python kann man hier lernen:
* https://docs.python.org/3/tutorial/
* https://wiki.python.org/moin/BeginnersGuide/Programmers

## Anleitung für MacOS

Nachdem man dieses Repository 'geforked' hat, kann man seine Version in ein lokales Verzeichnis clonen (bitte `GITHUBUSER` durch euren github User ersetzen!):

```
  $ cd work
  $ python --version
  Python 2.7.15
  $ python3 --version
  Python 3.14.3
  $ git clone git@github.com:GITHUBUSER/vds-sternwarte.git
  $ cd vds-sternwarte
  $ python3 -m venv venv
  $ source venv/bin/activate
  (venv) $ pip3 install --upgrade pip
  (venv) $ pip3 install -r requirements.txt
```

Mit dem Befehl `source venv/bin/activate` begibt man sich in das Python Environment der Applikation. Man sieht das im Prompt (oder so ähnlich):

```bash
(venv) $
```

**WICHTIG:**
Alle `python3` und `pip3` müssen immer in diesem Environment ausgeführt werden. Falls ihr den Prompt nicht mehr seht, einfach erneut `cd vds-sternwarte` und `source venv/bin/activate` ausführen!

Dann weiter mit den folgenden Schritten [Datenbank initialisieren](Datenbank-initialisieren).

## Anleitung für Windows

Fork (Name Repository unverändert) erstellen wie unter [GitHub-Account einrichten](GitHub-Account-einrichten) beschrieben.

```
>git clone https://github.com/GITHUBUSER/vds-sternwarte.git
>cd vds-sternwarte
>python -m venv venv
(venv)...>venv\Scripts\activate
(venv)...>python.exe -m pip install --upgrade pip
(venv)...>pip install -r requirements.txt
(venv)...>pip list
```

Update pip nur wenn nötig (pip list zeigt eine entsprechende Meldung). Danach weiter in VSCode, die PowerShell zeigt allerdings kein "(venv)" im Prompt. Am besten mit pip list testen, dass das venv tatsächlich aktiviert ist. Dann weiter mit den folgenden Schritten [Datenbank initialisieren](Datenbank-initialisieren).

## Anleitung für Linux

Die Anleitung für Linux ist ähnlich der bereits o. g. Anleitung für MacOS.

Voraussetzung ist dabei, dass git, github und python bereits installiert sind.

```
cd savefolder
mkdir workspace
cd workspace
git clone git@github.com:GITHUBUSER/vds-sternwarte.git
cd vds-sternwarte
# Neue Datei erstellen oder vorhandene bearbeiten ... danach muss diese Online gestellt werden
git add filename
git commit -m "Kommentar"
# Übergabe der eigenen bearbeiteten / erstellten Datei an ursprünglichen Ersteller
git push origin 
```

Dann weiter mit den folgenden Schritten [Datenbank initialisieren](Datenbank-initialisieren).
