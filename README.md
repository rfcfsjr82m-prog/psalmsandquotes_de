# Geistliche Anker — Deutsch

Inhalts-Bibliothek für die tägliche "Geistlicher Anker"-Anzeige in der Cadence Gebets-App.
Die App lädt `anker.json` beim Start von diesem Repo — Änderungen hier erscheinen
in der App **ohne App-Store-Update** (beim nächsten App-Start).

## Inhalt bearbeiten

`anker.json` direkt auf GitHub bearbeiten und committen. Felder pro Eintrag:

| Feld | Bedeutung |
|---|---|
| `id` | Eindeutige ID, z.B. `psalm_23` oder `quote_002` |
| `type` | `psalm` oder `quote` |
| `number` | Psalmnummer (nur Psalmen) |
| `title` | Anzeigetitel (Psalm: Thema, Zitat: Autor) |
| `text` | Der Inhalt (Absätze mit `\n\n` trennen) |
| `date` | *Optional:* Wiederkehrender Festtag `MM-TT`, z.B. `"12-25"` für Weihnachten. Eintrag erscheint **nur** an diesem Tag. |
| `dates` | *Optional:* Liste konkreter Tage `JJJJ-MM-TT` für bewegliche Feste, z.B. Karfreitag: `["2026-04-03", "2027-03-26"]` |

## Auswahl-Logik (in der App)

1. Gibt es für heute einen Eintrag mit passendem `date`/`dates` → dieser wird angezeigt.
2. Sonst: deterministische Tages-Zufallsauswahl aus allen Einträgen **ohne** Datumsfelder
   (jeden Tag ein anderer, alle Nutzer sehen am selben Tag denselben).

## Beispiel: Weihnachten

```json
{
  "id": "psalm_98",
  "type": "psalm",
  "number": 98,
  "title": "SINGT DEM HERRN EIN NEUES LIED",
  "text": "...",
  "date": "12-25"
}
```
