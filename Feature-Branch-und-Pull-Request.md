# Feature-Branch anlegen und Pull Request stellen

Diese Anleitung zeigt, wie du eine Änderung in einem eigenen Branch entwickelst und als Pull Request (PR) einreichst.

**Voraussetzung:** Du hast das Repository auf GitHub geforkt und deinen Fork lokal geklont, wie in der [README](https://github.com/peter-englmaier/vds-sternwarte/blob/main/README.md) beschrieben.

Zwei Namen kommen immer wieder vor:

| Name       | Bedeutung                                                   |
|------------|-------------------------------------------------------------|
| `origin`   | dein Fork, also `github.com/GITHUBUSER/vds-sternwarte`      |
| `upstream` | das Haupt-Repository, `github.com/peter-englmaier/vds-sternwarte` |

## 1. Haupt-Repository einmalig als `upstream` eintragen

Prüfe, welche Remotes vorhanden sind:

```bash
git remote -v
```

Fehlt `upstream`, trage es ein:

```bash
git remote add upstream https://github.com/peter-englmaier/vds-sternwarte.git
```

## 2. Feature-Branch anlegen

Starte jeden Branch vom aktuellen Stand des Haupt-Repositorys:

```bash
git checkout main
git pull upstream main
git push origin main
git checkout -b feature/mein-feature
```

Der Befehl `git push origin main` bringt auch den `main` deines Forks auf den neuen Stand.

Wähle einen kurzen, sprechenden Namen, zum Beispiel `feature/status-flow` für neue Funktionen oder `fix/mail-task-retry` für Fehlerkorrekturen. Lege für jedes Thema einen eigenen Branch an und arbeite nicht direkt auf `main`.

## 3. Änderungen committen

```bash
git status
git add PFAD/ZUR/DATEI
git commit -m "Kurze Beschreibung der Änderung"
```

## 4. Branch in den Fork hochladen

Beim ersten Push verknüpft `-u` deinen lokalen Branch mit dem Branch im Fork:

```bash
git push -u origin feature/mein-feature
```

Danach genügt `git push`.

## 5. Pull Request stellen

1. Öffne deinen Fork auf GitHub und klicke auf **Compare & pull request**.
2. Prüfe die Einstellungen:
   - **base repository:** `peter-englmaier/vds-sternwarte`, **base:** `main`
   - **head repository:** dein Fork, **compare:** `feature/mein-feature`
3. Beschreibe, was sich ändert und warum. Bezieht sich der PR auf ein Issue, schreibe zum Beispiel `fixes #124` in die Beschreibung.
4. Klicke auf **Create pull request**.

## 6. Änderungen nach dem Review nachreichen

Committe auf demselben Branch und pushe erneut. Der PR übernimmt die neuen Commits automatisch:

```bash
git add PFAD/ZUR/DATEI
git commit -m "Review-Anmerkungen umgesetzt"
git push
```

Hast du einen vorhandenen Commit nachträglich geändert (`git commit --amend`), lade ihn so hoch:

```bash
git push --force-with-lease
```

## 7. Branch auf den neuesten Stand bringen (Rebase)

Hat sich `main` inzwischen geändert oder meldet der PR Konflikte, setze deinen Branch auf den aktuellen Stand:

```bash
git checkout main
git pull upstream main
git checkout feature/mein-feature
git rebase main
```

Gibt es keine Konflikte, mache direkt mit dem Push am Ende dieses Abschnitts weiter.

### Merge-Konflikte lösen

Git hält beim ersten Konflikt an und nennt die betroffenen Dateien. Für jeden Halt gilt:

1. Bearbeite die Dateien und entferne die Markierungen `<<<<<<<`, `=======` und `>>>>>>>`.
2. Markiere die Dateien als gelöst und setze den Rebase fort:

   ```bash
   git add PFAD/ZUR/DATEI
   git rebase --continue
   ```

Wiederhole das, bis der Rebase abgeschlossen ist. Mit `git rebase --abort` brichst du ab und kehrst zum Stand vor dem Rebase zurück.

### Branch hochladen

Ein Rebase schreibt die Commits deines Branches neu, deshalb ist ein Force-Push nötig:

```bash
git push --force-with-lease
```

`--force-with-lease` bricht ab, wenn im Fork Commits liegen, die du lokal noch nicht kennst. Verwende deshalb nicht `--force`.

## 8. Aufräumen nach dem Merge

Wurde der PR übernommen, kannst du den Branch löschen:

```bash
git checkout main
git pull upstream main
git push origin main
git branch -d feature/mein-feature
git push origin --delete feature/mein-feature
```

Meldet `git branch -d`, der Branch sei nicht vollständig gemergt, wurde der PR vermutlich per Squash oder Rebase übernommen. Prüfe auf GitHub, ob er wirklich gemergt ist, und lösche den Branch dann mit `git branch -D feature/mein-feature`.
