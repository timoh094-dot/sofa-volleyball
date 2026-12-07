# Sofa-Volleyball als App

Beachvolleyball für zwei Spieler: lokal an einer Tastatur, per Touch am Handy oder online mit einem Freund.

## Auf dem Handy installieren (Android, Chrome)
1. Lege alle Dateien aus diesem Ordner in ein GitHub-Repository (zum Beispiel `sofa-volleyball`).
2. Auf GitHub: Settings, Pages, Branch `main`, Ordner `/ (root)`, Save.
3. Nach ein paar Minuten ist die Seite unter `https://timoh094-dot.github.io/sofa-volleyball/` erreichbar.
4. Öffne den Link in Chrome auf dem Handy, Menü (drei Punkte), „App installieren“. Danach gibt es ein Icon auf dem Startbildschirm, die App öffnet im Querformat ohne Browserleiste und läuft nach dem ersten Laden auch offline (lokal).

## Als echte APK (optional)
Auf pwabuilder.com die Pages-Adresse eintragen, „Package for stores“, Android. Das erzeugt eine APK, die du direkt installieren kannst.

## Online spielen
Einer tippt auf „Online spielen“ und „Raum erstellen“ und sagt den Code. Der andere gibt den Code ein und tippt auf „Beitreten“. Beide brauchen Internet. Die Verbindung läuft direkt zwischen den Geräten (PeerJS), der Host rechnet das Spiel.

## Steuerung
- Spieler 1: A D laufen, W hoch, S runter, E Schmetterball, Q Lob
- Spieler 2: J L laufen, I hoch, K runter, O Schmetterball, U Lob
- Online gelten für den eigenen Spieler beide Belegungen. Am Handy gibt es Touch-Tasten.
- P Pause, M Ton an/aus
