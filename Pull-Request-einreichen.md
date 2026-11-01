# Pull Request einreichen

Hat man seinen eigenen Github Fork erstellt und lokal einen clone (ausgecheckt), dann kann man Änderungen mit einem PR "einreichen". 

Hat man Änderungen gemacht, kann man diese mit folgendem Befehl auflisten

```
  (venv) $ git status
```

Es empfiehlt sich in einem eigenen "Branch" zu arbeiten, aber es ist kein Muss. Wer will, kann die [git flow Erweiterung installieren](https://skoch.github.io/Git-Workflow/) und damit arbeiten. Die [Anleitung von Atlassian](https://www.atlassian.com/de/git/tutorials/comparing-workflows/gitflow-workflow) ist ganz gut.

Nachdem man lokal einen 'git commit' gemacht hat, kann man diesen in sein eigenes Repository mit 'git push' hochladen. Dann auf github.com einen 'Pull Request' (PR) einreichen. In der Regel werde ich eine Korrektur vorschlagen oder ihr habt selbst noch etwas "vergessen". Ihr könnt dann den Commit lokal noch ergänzen. Mit `git push --force-with-lease` könnt ihr diese Ergänzungen hochladen. Sie sind dann automatisch im Pull Request inkludiert.

Erklärungen zu diesem `--force-with-lease` findet man [hier](https://blog.adamspiers.org/2015/03/24/why-and-how-to-correctly-amend-github-pull-requests/).

Die Schritte im Einzelnen stehen in der Anleitung [Feature-Branch anlegen und Pull Request stellen](Feature-Branch-und-Pull-Request).
