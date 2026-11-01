# VdS-Sternwarte

Webapplikation für die VdS-Remotesternwarte(n): Beobachtungsanträge stellen und verwalten.

[Quellcode](https://github.com/peter-englmaier/vds-sternwarte) · [Issues](https://github.com/peter-englmaier/vds-sternwarte/issues) · [Pull Requests](https://github.com/peter-englmaier/vds-sternwarte/pulls)

## Funktionen

Gewünschte Funktionen (noch nicht im Detail besprochen/beschlossen):

* Login mit üblichen Funktionen wie z.B. Password Reset
* Rollen für Antragsteller, Betreuer und Genehmiger
* Ablauf Steuerung (Antrag -> Genehmigt -> Betreuer zugeordnet -> Durchgeführt -> Dokumentiert)
* Kalender - freie Termine, Prioritäten, ggf. neuen Termin, Folgetermin, nächster freier Termin mit/ohne Randbedingung wie z.B. Mond, Zeitraum
* Email Erinnerungen
* Ankündigungen / Infos

Das konkrete [Pflichtenheft](https://github.com/peter-englmaier/vds-sternwarte/blob/main/docs/pflichtenheft.md) befindet sich noch im Aufbau.

## Technik

| Bereich | Einsatz |
|---|---|
| Sprache | Python 3.14 |
| Web-Framework | Flask |
| Oberfläche | Bootstrap, HTMX |
| Datenbank | SQLAlchemy, Flask-Migrate, lokal Sqlite |
| Hintergrundaufgaben | Celery, Redis |
| Tests | behave |

## Schnellstart

Für macOS und Linux, mit einem eigenen Fork (`GITHUBUSER` ersetzen):

```bash
git clone git@github.com:GITHUBUSER/vds-sternwarte.git
cd vds-sternwarte
python3 -m venv venv
source venv/bin/activate
pip3 install -r requirements.txt
cp config.json-dist config.json
python3 init-db.py
python3 app.py
```

Der Server ist dann unter http://localhost:5000/ erreichbar. Die vollständige Anleitung, auch für Windows, steht unter [Entwicklungsumgebung einrichten](Entwicklungsumgebung-einrichten).

## Dokumentation

**Einstieg**

- [GitHub-Account einrichten](GitHub-Account-einrichten)
- [Entwicklungsumgebung einrichten](Entwicklungsumgebung-einrichten)
- [Datenbank initialisieren](Datenbank-initialisieren)
- [Anwendung starten](Anwendung-starten)

**Entwicklung**

- [Code aktualisieren](Code-aktualisieren)
- [Datenbank-Migrationen](Datenbank-Migrationen)
- [Flask-Befehle](Flask-Befehle)
- [Tests](Tests)

**Mitwirken**

- [Pull Request einreichen](Pull-Request-einreichen)
- [Feature-Branch anlegen und Pull Request stellen](Feature-Branch-und-Pull-Request)

**Architektur**

- [Data Model](Data-Model)
- [Routing](Routing)

## Mitwirken

Änderungen kommen per Pull Request aus einem eigenen Fork in das Haupt-Repository. Der Ablauf steht unter [Pull Request einreichen](Pull-Request-einreichen).

## Lizenz

[GNU General Public License v3.0](https://github.com/peter-englmaier/vds-sternwarte/blob/main/LICENSE)

## Grundlage

Grundlage dieser Software ist das Schulungsmaterial von [Corey Schafer](https://github.com/CoreyMSchafer/code_snippets/tree/master/Python/Flask_Blog) zu seinem [YouTube Flask Tutorial](https://www.youtube.com/@coreyms/playlists).
