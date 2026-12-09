# System Concept — Show Me That You Can Solve It

[Zurück zum Inhaltsverzeichnis](pitch-deck.md)

## Wie SafeLegacy die Lücken schließt

Die Website bringt an einem Ort zusammen, was bisher verstreut ist: eine **verständliche Erklärung** zu Verschlüsselung, eine **Anleitung zur Auswahl von Vertrauenspersonen** und eine **Checkliste für wichtige Dokumente**. Sie ist anbieterübergreifend und richtet sich an Privatpersonen und Angehörige. Später soll ein kleines Werkzeug dazukommen, mit dem man persönliche Nachrichten verschlüsselt und auf Papier weitergeben kann (auch ohne Internet).

## Geplante Seiten


### Startseite

![Skizze der Startseite mit Einstieg für Privatpersonen und Angehörige](./img/startseite.jpg)

**Zweck:** Besucher erkennen sofort, worum es geht, und wählen ihren Weg.

**Inhalt:** Kurzer Einführungssatz, zwei große Einstiege ("Ich möchte vorsorgen" und "Ich bin Angehörige/r"), Liste der wichtigsten Artikel.

**Navigation:** Von hier geht es zu den Artikeln und zur Checklisten-Seite.

### Checkliste wichtige Dokumente

![Skizze der Checklisten-Seite mit Abschnitten für Vollmachten und Zugangsdaten](./img/checkliste.jpg)

**Zweck:** Besucher sehen, welche Dokumente und Informationen sie festhalten sollten.

**Inhalt:** Abschnitte wie Vollmachten, Konten und Zugangsdaten, Versicherungen, Wünsche zur Bestattung. Zu jedem Punkt eine kurze Erklärung. Es werden nur Arten von Informationen genannt, **nie echte Passwörter**.

**Navigation:** Verlinkt zum Artikel "Vertrauensperson auswählen" und zurück zur Startseite.


### Notfall-Botschaft (Werkzeug, später)

![Skizze der Werkzeug-Seite zum Verschlüsseln und Ausdrucken einer Nachricht](./img/notfall-botschaft.jpg)

**Zweck:** Besucher verschlüsseln eine kurze Nachricht im Browser und drucken sie mit einem zweiteiligen Code aus.

**Inhalt:** Textfeld, Button "Verschlüsseln", Anzeige der Codeteile, Druckansicht, zweiter Bereich zum Entschlüsseln.

**Navigation:** Verlinkt zum Artikel über Verschlüsselung (Erklärung) und zur Anleitung für Vertrauenspersonen (Wer bekommt Code Teil B?).

## Weg eines Besuchers

So kommt ein Besucher zu einem nützlichen Ergebnis:

1. Er öffnet die **Startseite** und wählt "Ich möchte vorsorgen".
2. Er liest den Artikel **"Vertrauensperson auswählen"** und entscheidet, wem er vertraut.
3. Er öffnet die **Checkliste wichtige Dokumente** und notiert, welche Unterlagen er zusammenstellen muss.
4. Er liest den Artikel **"Sicher verschlüsseln"**, um zu verstehen, wie sensible Daten geschützt werden.
5. Optional (spätere Version) nutzt er das **Notfall-Botschaft-Werkzeug**, verschlüsselt eine Nachricht und gibt sie mit Codeteil A an die Vertrauensperson.

Ergebnis: Er hat eine **Vertrauensperson**, eine **Liste seiner Unterlagen** und optional eine **verschlüsselte Botschaft**, die sich auch ohne Internet lesen lässt.

## Erwartete Technologien

- **Markdown** für alle Artikel und Checklisten, damit Inhalte einfach zu schreiben sind.
- **GitHub und GitHub Pages** für Versionskontrolle und kostenloses Hosting.
- **Jekyll** (von GitHub Pages unterstützt), damit Markdown-Dateien als Webseiten angezeigt werden.
- **HTML und JavaScript (Web Crypto API)** für das spätere Werkzeug. Ein Prototyp existiert bereits.

## Was noch zu lernen oder zu entscheiden ist

- Wie GitHub Pages mit Jekyll Navigation und Layout darstellt.
- Wie die Web Crypto API genau funktioniert und wie sicher mein Ansatz ist.
- Ob Artikel einheitlich aufgebaut sein sollen (z. B. feste Gliederung).
- Wie ich Rechtsthemen so formuliere, dass es **keine Rechtsberatung** ist (siehe [Constraints](constraints.md)).
- Welche Quellen ich für die Artikel verwende und wie ich sie angebe.
