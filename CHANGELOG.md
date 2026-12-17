# Changelog

## Version 2.7 – 17.12.2026
- Die Auswahl «Grundtöne» bei «Akkorde» ist weg: Es sind immer alle 12 Grundtöne dabei.
- Theorie «Umkehrungen»: Erklärtext neu formuliert.
- Version 2.6 liegt unter `versions/v2.6/`.

## Version 2.6 – 17.12.2026
- Neu bei «Akkorde»: **Akkordarten** frei wählbar (Dur, Moll, vermindert, übermässig, Septakkord; Standard Dur und Moll) und **Lage** frei wählbar (Grundstellung, 1. Umkehrung, 2. Umkehrung; Standard nur Grundstellung). Grundtöne: weisse Tasten oder alle 12.
- Bei mehreren Arten oder Lagen steht in jeder Aufgabe, was gesucht wird (z. B. «Gesucht: C-Dur, 1. Umkehrung»). Bei Name → Tasten zählt der tiefste Ton, bei Töne/Notenbild → Name wählst du Grundton und Art.
- Umkehrungen sauber im Notenbild (benachbarte Töne nebeneinander) und auf der Klaviatur. Eis, His, Fes, Ces und Doppelvorzeichen werden als F, C, E, H bzw. einfachere Töne geschrieben.
- Theorie: Seite 5 «Akkorde» neu mit farbigem Mini-Klavier, vier Karten (Dur, Moll, vermindert, übermässig) plus Septakkord und Auswahl des Grundtons. Neue Seite 6 «Umkehrungen». Jede Karte ist antippbar und wird gross mit Noten, Klavier und «hören» gezeigt. Farben: Grundton orange, Terz blau, Quinte grün, Septime violett. Keine Songnamen mehr.
- Die bisherige Auswahl «Lieder / + Septakkorde / Alle Dur/Moll» ist durch Arten, Lage und Grundtöne ersetzt.
- Version 2.5 liegt unter `versions/v2.5/`.

## Version 2.5 – 17.12.2026
- Neu: **Übungsart «Akkorde»** auf dem Startbildschirm (neben «Noten lesen»). Drei Aufgaben: **Name → Tasten** (Akkordname steht da, alle Töne auf der Klaviatur drücken), **Töne → Name** (Töne stehen da, Akkordname wählen) und **Notenbild → Name** (Akkord im Notensystem, Akkordname wählen).
- Neu: Akkordauswahl **Lieder** (C, F, G, A, Am, Cm, Em, Hm), **+ Septakkorde** (E7, G7, Ab7) oder **Alle Dur/Moll** (24 Akkorde).
- Neu: Theorie-Seite **5. Akkorde** (Dur, Moll, Septakkord, wie man den Namen liest) mit den Akkorden der Lieder zum Hören.
- Punkte, Zeit, Auswertung und Bestwerte funktionieren wie bei den Noten, Bestwerte getrennt pro Aufgabe und Akkordauswahl. «Noten lesen» ist unverändert.
- Version 2.4 liegt unter `versions/v2.4/`.

## Version 2.4 – 25.11.2026
- Neu: **Offline nutzbar.** Die App wird beim ersten Öffnen auf dem Gerät zwischengespeichert und läuft danach auch ohne Netz. Ist Netz da, kommt immer die neueste Version.
- Das Design (Tailwind) liegt jetzt als Datei `tailwind.css` in der App statt von `cdn.tailwindcss.com` geladen zu werden: keine Verbindung zu fremden Servern mehr, kein Ausfallrisiko. Nur der Knopf «💬 Feedback» braucht Netz.

## Version 2.3 – 22.11.2026
- Neu: Fortschritt und Bestwerte (Punkte, Genauigkeit, Zeit pro Note) pro Einstellung, nur auf diesem Gerät gespeichert. Auf dem Startbildschirm, mit Zurücksetzen-Knopf.
- Neu: Meldung in der Auswertung bei neuer Bestleistung.
- Neu: «🖨 Arbeitsblatt zum Ausdrucken»: Noten nach den aktiven Einstellungen (8–18 Noten), Seite 1 Aufgaben mit Namen/Datum, Seite 2 Lösungen.

## Version 2.2 – 21.11.2026
- Neu: Zurück-Geste / Zurück-Taste (Handy, Tablet) geht einen Schritt zurück (Training → Start, Theorie/Einstellungen → Üben, Auswertung schliessen) statt die App zu schliessen.

## Version 2.1 – 21.11.2026
- Neuer Knopf «💬 Feedback» in der Navigation: öffnet ein anonymes Formular für Fehler, Inhaltsfehler und Wünsche. Version und Gerät werden automatisch mitgegeben; es werden keine Namen abgefragt.

## Version 2 – 17.11.2026
- **Fehler behoben:** Im Bassschlüssel standen alle Noten eine Stufe zu tief (unterste Linie war A statt G). Betraf Training und Bass-Übersicht.
- Zoomen mit zwei Fingern auf Handy/Tablet wieder möglich.
- Klaviertasten klingen in der Oktave der angezeigten Note.
- Vorzeichen-Wahl wirkt während einer laufenden Runde sofort auch auf die Kreuz-/B-Knöpfe.
- Gemischter Modus: Zusammenfassung zeigt beide Tonumfänge.
- Nachschlage-Übersicht: Schweizer Oktavschreibweise (c, c', c'') statt C3/C4.
- Als App installierbar (Chrome auf Android, Tablet, Mac): Manifest, Service Worker (speichert nichts zwischen), Achtelnoten-Icon.

## Version 1
- Archiv unter `versions/v1/`.
