# trainerbankplus-web

Statische Ablage für `trainerbankplus.de`. Die Datei `.well-known/apple-app-site-association` ordnet die
Trainerbank-Apps der Domain zu, damit die Anmeldung mit Passkeys funktioniert.

`spieler/` ist die Seite hinter dem Einladungslink der Spieler-App. `applinks` in der Apple-Datei und `assetlinks.json` für Android
sorgen dafür, dass der Link direkt die App öffnet. Eingetragen ist bisher nur die Probe-App. Das Geheimnis im Link steht hinter dem `#`
und erreicht diesen Server nie.

Hier liegen nur öffentliche Angaben: keine Schlüssel, keine persönlichen Daten.
