# Datenbank-Migrationen

Die Datenbank Struktur wird sich während der Entwicklung immer wieder verändern. Hat man z.B. im Code weitere Datenbank Elemente hinzugefügt (Spalten/Tabellen), dann muss man ein Migrationsskript erzeugen und mit der Änderung einchecken. Ausserdem muss man die lokale Datenbank auch anpassen, indem man dieses Skript ausführt. Das geht wie folgt:

Stand der Datenbank aktualisieren (zur Sicherheit)
```
$ flask db upgrade
```
Migrationsscript erzeugen:
```
$ flask db migrate -m "Sinnvolle/knappe Beschreibung"
```
Das erzeugte Skript anwenden:
```
$ flask db upgrade
```

Weitere technische Informationen zur Migration findet man [in der Flask Migrate Dokumentation](https://flask-migrate.readthedocs.io/en/latest/index.html). Benötigt wird insbesondere `flask db migrate` um Änderungen an der Struktur automatisiert zu erkennen.

Wichtig ist, dass nicht mehrere Anpassungen gleichzeitig passieren, deshalb sollten alle Änderungen **vorher** mit Peter abgesprochen werden.
