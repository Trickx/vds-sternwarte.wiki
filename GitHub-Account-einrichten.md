# GitHub-Account einrichten

Zunächst erstellt man sich auf seinem Entwicklungs-PC einen ssh Key. Das geht unter Windows, Linux und MacOS ganz gleich. Zuerst öffnet man ein Terminal Fenster (in Windows Powershell) und gibt folgenden Befehl ein:

```
$ ssh-keygen -t ed25519
```
Ich empfehle keine Passphrase einzugeben, ausser man kann die Sicherheit des Entwickler-PCs nicht garantieren.

Anschliessend befindet sich im `.ssh` Verzeichnis der öffentliche Schlüssel in der Datei `id_ed25519.pub`. Die gleichnamige Datei ohne `.pub` extension ist der private Schlüssel.

[Jetzt einen Github Account anlegen](https://github.com/signup) und dann [hier](https://github.com/settings/key/new) den **öffentlichen** Schlüssel als `Authentication Key`  in euren Github Account hochladen. 

Hat das geklappt, muss man später bei der Arbeit mit dem Repository niemals sein Passwort eingeben.

Als nächstes könnt ihr einen [Fork erstellen](https://docs.github.com/de/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo). 
Dazu einfach oben auf den Knopf "Fork" klicken. 

Wahrscheinlich brauchst du auch eine kleine Einführung in Git:
* [Tutorial](https://git-scm.com/docs/gittutorial)
* [Git Buch](https://git-scm.com/book/de/v2)

Weiter geht es mit [Entwicklungsumgebung einrichten](Entwicklungsumgebung-einrichten).
