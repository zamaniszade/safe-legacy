# Mein Git-Cheat-Sheet

## git clone
git clone kopiert ein Repository von GitHub auf meinen Rechner. Dabei entsteht ein neuer Ordner mit allen Dateien und der Verbindung zu GitHub (versteckter Ordner .git).
Beispiel:
git clone https://github.com/zamaniszade/xxxxn-personal-info.git
Danach: cd xxx-xxx-personal-info

## git status
git status zeigt, in welchem Zustand meine Dateien gerade sind. Es verändert nichts.
Beispiel:
git status
Ausgabe aus meiner Übung:
Untracked files:
        index.html
- Untracked: Git kennt die Datei noch nicht.
- Changes to be committed: Die Datei ist staged (vorgemerkt).
- ahead of 'origin/main' by 1 commit: Ich habe einen Commit, der noch nicht auf GitHub ist.
- up to date with 'origin/main': Lokal und GitHub haben denselben Stand.

## git add
git add legt eine Datei in die Staging Area (vorgemerkt für den nächsten Commit). Gespeichert ist sie damit noch nicht.
Beispiel:
git add index.html images/
Danach steht die Datei bei git status unter "Changes to be committed".
Wichtig: Ohne Dateiname passiert nichts. "git add ." würde alles hinzufügen.

## git commit
git commit speichert alles aus der Staging Area als Commit im lokalen Repository. Der Commit ist nur auf meinem Rechner, nicht auf GitHub.
Beispiel:
git commit -m "Add personal information page"
- -m steht für message (Nachricht).
- Die Nachricht sollte beschreiben, was sich geändert hat.

## git log
git log zeigt den Verlauf meines Repositorys: eine Liste aller Commits, der neueste steht oben. Es ist wie das Tagebuch meines Projekts.
zB.:
commit aec16b4a...
Author: zamaniszade <xxxxxx@xxxx>
Date:   Thu Nov 19 01:16:44 2026 +0100

    Add personal information page
- commit + Hash: die eindeutige Kennung dieses Commits.
- Author: wer ihn gemacht hat.
- Date: wann.
- Eingerückter Text: die Commit-Nachricht. Deshalb sollte sie beschreiben, was sich geändert hat.

## git push
git push schickt meine lokalen Commits zu GitHub. Erst danach sind sie dort sichtbar.
Beispiel:
git push
Ausgabe aus meiner Übung:
   7c23f73..aec16b4  main -> main
Das heißt: Mein neuer Commit aec16b4 liegt jetzt auf GitHub.
Danach sagt git status: "Your branch is up to date with 'origin/main'".

## git pull
git pull holt neue Commits von GitHub auf meinen Rechner und fügt sie in meinen lokalen Stand ein. Nützlich, wenn jemand anderes oder ich selbst woanders etwas hochgeladen habe.
Beispiel:
git pull
Wenn nichts Neues da ist: "Already up to date."

## Ablauf: neue Datei auf GitHub bringen
git add index.html
git commit -m "Add personal information page"
git push

## git remote add origin

git remote add origin https://github.com/benutzername/projekt.git
git remote add: Legt eine neue Remote-Verbindung an.

origin: Der Name (Kurzform/Alias) für dieses Remote-Repository. origin ist kein magisches Schlüsselwort von Git, sondern die weltweite Standard-Konvention für das Haupt-Remote (ähnlich wie main beim Branch). Du könntest es theoretisch auch upstream oder github nennen.

<URL>: Die Adresse zum Ziel-Repository (entweder per HTTPS oder SSH, z. B. git@github.com:benutzername/projekt.git).

```markdown
# Git-Grundbefehle: Remotes, Branches & Synchronisation

Eine objektive Übersicht der wichtigsten Befehle zur Verbindung und Synchronisation eines lokalen Git-Repositories mit einem Remote-Repository.

---

## 1. `git remote add origin <URL>`

Verknüpft das lokale Git-Repository mit einem Remote-Repository (z. B. auf GitHub, GitLab oder einem eigenen Server) und speichert diese Adresse unter dem Namen `origin`.

* **Wirkung:** Es wird lediglich ein Eintrag in der lokalen Konfiguration (`.git/config`) angelegt. Es werden noch keine Daten hochgeladen und keine Commits verändert.
* **`origin`:** Standardbezeichnung für das primäre Remote-Repository. Der Name ist frei wählbar, aber weltweite Konvention.
* **`<URL>`:** Zieladresse per HTTPS (z. B. `https://github.com/org/repo.git`) oder SSH (z. B. `git@github.com:org/repo.git`).

```bash
git remote add origin [https://github.com/org/repo.git](https://github.com/org/repo.git)

```

---

## 2. `git remote get-url origin`

Gibt die aktuell gespeicherte URL des Remotes `origin` aus.

* **Wirkung:** Rein lesender Zugriff auf die Konfiguration; der Repository-Zustand bleibt unverändert.
* **Standardverhalten:** Zeigt standardmäßig die `fetch`-URL an. Mit der Option `--push` lässt sich gezielt die Push-URL abfragen (`git remote get-url --push origin`).

```bash
git remote get-url origin

```

---

## 3. `git branch -M main` und `git push -u origin main`

* **`git branch -M main`:** Benennt den aktuellen lokalen Branch in `main` um (auch falls bereits ein Branch namens `main` existiert).
* **Hinweis zu `git branch origin main`:** Dieser Befehl erzeugt hingegen einen **lokalen Branch** namens `origin`, der auf denselben Commit wie `main` zeigt. Das ist in der Regel nicht gewünscht, da `origin` als Remote-Name dient.
* **`git push -u origin main`:** Überträgt lokale Commits des Branches `main` an das Remote `origin` (dort in den Branch `main`). Die Option `-u` (`--set-upstream`) verknüpft den lokalen Branch `main` dauerhaft mit dem Remote-Tracking-Branch `origin/main`, sodass künftig `git push` ohne Angabe von Remote und Branch ausreicht.

```bash
git branch -M main
git push -u origin main

```

---

## 4. `git pull`

Lädt Änderungen aus einem Remote-Repository herunter und integriert sie direkt in den aktuell ausgecheckten lokalen Branch.

* **Funktionsweise:** `git pull` kombiniert zwei Schritte:
1. `git fetch`: Lädt neue Commits, Branches und Referenzen vom Remote-Repository herunter, ohne den lokalen Arbeitsbereich oder den aktuellen Branch direkt zu verändern.
2. Integration (`merge` standardmäßig, alternativ `rebase`): Führt die heruntergeladenen Änderungen des verknüpften Upstream-Branches in den aktuellen lokalen Branch zusammen.


* **Voraussetzung:** Für den aktuellen Branch muss ein Upstream-Branch konfiguriert sein (z. B. durch `git push -u origin main`). Alternativ lassen sich Remote und Branch explizit angeben:

```bash
git pull origin main

```

* **Wichtige Varianten:**
* `git pull --rebase`: Wendet eigene lokale Commits auf Basis der geholten Remote-Commits erneut an (`rebase`), anstatt einen Merge-Commit zu erzeugen.
* `git pull --ff-only`: Führt das Zusammenführen nur dann aus, wenn ein *Fast-Forward* möglich ist (kein divergierender Verlauf); schlägt bei Konflikten oder parallelen Commits ohne Merge ab.



---

## Zusammenfassung der Rollen

| Befehl | Hauptfunktion | Verändert Remote-Daten? |
| --- | --- | --- |
| `git remote add origin <URL>` | Legt das Remote `origin` lokal an | Nein |
| `git remote get-url origin` | Zeigt die URL von `origin` an | Nein |
| `git branch -M main` | Benennt den lokalen Branch in `main` um | Nein |
| `git push -u origin main` | Lädt `main` auf `origin` hoch und setzt Upstream | Ja (schreibt auf Remote) |
| `git pull` | Holt Remote-Änderungen und integriert sie lokal | Nein (liest nur vom Remote) |

```

```
