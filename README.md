# Seminarkalender

Öffentliche Liste kommender Ausbildungsseminare für Rechtsanwaltsanwärter:innen in Österreich (derzeit AWAK-Termine), die die App **Ausbildungstracker** beim Öffnen lädt.

- Datei: [`seminarkalender.json`](seminarkalender.json)
- Wird wöchentlich (montags) automatisch aus den öffentlichen Seminarseiten aktualisiert.
- Ob ein Seminar auf die verbindlichen Ausbildungsveranstaltungen angerechnet wird, bitte bei der Anmeldung bzw. bei der Rechtsanwaltskammer prüfen.

## Format

```json
{
  "stand": "JJJJ-MM-TT",
  "quelle": "…",
  "seminare": [
    { "id": "Seminarnummer", "titel": "…", "veranstalter": "AWAK", "datum": "JJJJ-MM-TT", "bis": "JJJJ-MM-TT oder null",
      "ort": "…", "halbtage": 1, "ausbildung": true, "link": "https://…", "hinweis": "optional",
      "preis": 330, "preisInfo": "exkl. 20 % USt., Präsenz" }
  ]
}
```

`preis` ist der Seminarbeitrag in Euro ohne USt. laut Veranstalterseite, `null` wenn er nicht abrufbar war.
