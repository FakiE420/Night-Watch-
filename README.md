# Nachtwache 1945

Zombie-Survival fürs Handy, läuft im Browser.

## Spielen
Adresse in Safari öffnen, dann Teilen › Zum Home-Bildschirm.

## Auf GitHub Pages stellen
1. Neues Repository anlegen (öffentlich) und alle Dateien hochladen.
2. Settings › Pages › Branch `main`, Ordner `/ (root)` › Save.
3. Nach kurzer Zeit steht dort die Adresse.

## Rangliste einschalten (kostenlos, Firebase Spark)
1. Auf console.firebase.google.com ein Projekt anlegen.
2. Authentication › Sign-in method › **Anonym** einschalten.
3. Realtime Database anlegen, im Reiter **Regeln** den Inhalt von `firebase-regeln.json` einfügen und veröffentlichen.
4. Projekteinstellungen › Allgemein: Web-App hinzufügen, `apiKey` und `databaseURL` in `netz.js` eintragen.

Der `apiKey` ist kein Passwort, er darf öffentlich sein. Geschützt wird über die Regeln: jeder ändert nur seine eigene Zeile.

## Bewegungsdaten
CMU Graphics Lab Motion Capture Database (mocap.cs.cmu.edu)

## Lizenz
Alle Rechte vorbehalten, siehe `LIZENZ.md`.
