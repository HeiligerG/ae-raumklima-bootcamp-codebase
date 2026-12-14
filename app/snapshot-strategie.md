# Datei-Fallback (Notiz für Lernende)

Diese Notiz fasst den Datenweg aus
[Tag 3: Integration](https://heiligerg.github.io/ae-raumklima-bootcamp/tag-3/integration/)
zusammen. Der Dateiname bleibt erhalten; im aktuellen Pflichtumfang
gibt es keinen gespeicherten `localStorage`-Snapshot.

## Zwei Stufen

1. **API:** Messwerte von der mit dem Trainer vereinbarten Plattform laden.
2. **Datei:** Bei API-Fehlern `data.json` neben deiner `index.html` laden.

Die Datei enthält vorbereitete Demo-Daten, nicht automatisch die zuletzt
gesehenen Live-Werte. Die App schreibt erfolgreiche API-Antworten nicht
in diese Datei zurück.

## Gleiches Format für API und Hauptprojekt

Beide Antworten sind Objekte mit einer Liste unter `items`.
`getBundles(serial)` gibt in beiden Fällen `data.items` zurück.
Eine Messung enthält:

- `recorded_at`: Zeitstempel des Datenstands;
- `readings.bme680.temp_c`: Temperatur in °C;
- `readings.bme680.hum_pct`: Luftfeuchtigkeit in Prozent.

Die eigenständigen Übungen können einfachere flache Beispieldaten
verwenden. Kopiere sie nicht ungeprüft als Hauptprojekt-Datei.

## Plattform und Demo auswählen

Die vollständige Basisadresse erhältst du vom Trainer, beispielsweise
`http://<host>:8080/api/v1`. Auf deinem Laptop bezeichnet `localhost`
deinen eigenen Rechner, nicht die entfernte Plattform.

Die Tag-3-Anleitung verwendet `DEMO-001` als Beispiel. Gleiche die
Seriennummer mit dem Trainer ab und passe alle dort genannten Stellen
gemeinsam an. Beim Datei-Fallback zeigt die Auswahl den Demo-/Dateieintrag:
Dateidaten dürfen nicht als Messwerte eines anderen Sensors erscheinen.

## Fallback prüfen

Lasse den lokalen Live Server und `data.json` erreichbar. Blockiere nur
die API-Anfragen oder verwende vorübergehend die falsche API-Adresse aus
der Tag-3-Testanleitung. Prüfe sowohl den Ausfall nach einem Live-Lauf
als auch einen frischen App-Start ohne geladene Sensorliste.

Erwartet: Demo-Dateidaten, passender Auswahleintrag und eine Warnung in
der Konsole. Stelle danach die richtige API-Adresse beziehungsweise
die Anfragefreigabe wieder her. Vollständiger Browser-Offline-Modus
ist kein verlässlicher Test, weil er auch den Dateiabruf blockieren kann.

## Weiterführende Anleitung

- [Datei-Fallback](https://heiligerg.github.io/ae-raumklima-bootcamp/projekt/fallback-strategie/)
- [API-Vertrag](https://heiligerg.github.io/ae-raumklima-bootcamp/projekt/api-vertrag/)
