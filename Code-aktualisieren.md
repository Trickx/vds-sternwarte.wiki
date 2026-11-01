# Code aktualisieren

Hat sich der Code im Repository geändert, muss man ihn lokal bei sich mit git aktualisieren. Dafür gibt es zwei Möglichkeiten `merge` und `rebase`.
Wir verwenden `rebase`, weil dadurch die History sauberer aussieht. Weiter ist es nützlich, ev. Änderungen im lokalen
Verzeichnis mit `stash` zu sichern und anschliessend wieder hinzuzufügen. Am besten setzt man diese Parameter global:

```aiignore
   (venv) $ git config --global pull.rebase true
   (venv) $ git config --global rebase.autostash true
```

Diese Einstellung gilt dann auf diesem PC dauerhaft für alle Git repositories. Oder man lässt `--global` weg, dann gilt
es nur für das aktuelle Git Projekt.

Um auf den aktuellen Stand zu kommen, führt man dann einen `git pull` aus:

```
  (venv) $ git pull
```

Eventuell muss man dann auch die requirements updaten
```
  (venv) $ pip install --upgrade -r requirements.txt
```

Auch die Datenbank muss u.U. dem neuen Code angepasst werden:

```
  (venv) $ flask db upgrade
```

Hat man python aktualisiert oder funktioniert der Update der Requirements nicht, kann man das Verzeichnis venv löschen und die Installation wiederholen (aber ohne sein git Verzeichnis komplett zu löschen):

```
  $ cd vds-sternwarte
  $ python3 -m venv venv
  $ source venv/bin/activate
  (venv) $ pip3 install --upgrade pip
  (venv) $ pip3 install -r requirements.txt
```

Ist die lokale Entwicklungs-Datenbank (Sqlite) kaputt, muss man sie löschen und neu initialisieren. In der Produktion sollte man das natürlich verhindern, indem man vorher Backups erstellt.
