# Lokale KI als Datenschutzfilter

Große KI-Modelle aus der Cloud liefern oft bessere Antworten als ein Modell auf dem
eigenen Rechner. Namen, Adressen und Kundennummern müssen sie dafür aber selten kennen.
Dieses kleine Werkzeug sucht solche Angaben lokal, ersetzt sie durch Platzhalter und
setzt sie später in die Antwort wieder ein.

Es ist ein Lernprojekt und noch am Anfang. Das Skript schickt selbst nichts in die
Cloud. Den geprüften Text gebe ich von Hand weiter, deshalb funktioniert es mit jedem
KI-Abo.

## Ablauf

```mermaid
flowchart TB
    text[Originaltext] --> muster

    subgraph lokal[Eigener Rechner]
        muster[Feste Muster<br/>und eigene Begriffsliste] --> modell[Lokales Modell<br/>sucht Namen und Zusammenhänge]
        modell --> stufe{Wie sensibel?}
        stufe -->|Zugangsdaten| stopp[Abbruch]
        stufe -->|besonders sensibel| nur[Nur lokale KI]
        stufe -->|ersetzbar| maske[Platzhalter einsetzen]
        maske --> karte[(Zuordnung<br/>bleibt lokal)]
        maske --> lesen[Ich lese den Text]
        zurueck[Echte Daten einsetzen] --> fertig[Fertige Antwort]
        karte --> zurueck
    end

    subgraph cloud[Cloud]
        gross[Großes KI-Modell]
    end

    lesen -->|nur Platzhalter| gross
    gross -->|Antwort mit Platzhaltern| zurueck

    classDef l fill:#dcfce7,stroke:#15803d,color:#111827
    classDef c fill:#dbeafe,stroke:#1d4ed8,color:#111827
    classDef s fill:#fee2e2,stroke:#b91c1c,color:#111827
    class text,muster,modell,stufe,nur,maske,karte,lesen,zurueck,fertig l
    class gross c
    class stopp s
```

| Farbe | Bedeutung |
|---|---|
| 🟩 Grün | Bleibt auf dem eigenen Rechner |
| 🟦 Blau | Cloud, sieht nur Platzhalter |
| 🟥 Rot | Wird gar nicht verarbeitet |

## Was gilt als sensibel?

| Stufe | Beispiele | Was passiert |
|---|---|---|
| Zugangsdaten | Passwörter, PINs, Tokens, private Schlüssel | Abbruch. Gehören in kein KI-Modell |
| Besonders sensibel | Gesundheit, Religion, politische Meinung, Sexualleben, Herkunft, Gewerkschaft, Straftaten | Bleibt bei der lokalen KI |
| Personenbezogen | Namen, Adressen, Telefon, E-Mail, IBAN, Kundennummern | Wird durch Platzhalter ersetzt |
| Technisch vertraulich | IP- und MAC-Adressen, eigene Hostnamen über die Begriffsliste | Wird durch Platzhalter ersetzt |
| Unkritisch | Fehlerbeschreibung, allgemeine Fragen | Darf unverändert weiter |

Die zweite Stufe orientiert sich an Art. 9 und 10 DSGVO.

## Modell und Einrichtung

| Baustein | Einsatz |
|---|---|
| Qwen3 14B | Lokales Sprachmodell, ohne Denkmodus |
| LM Studio | Startet das Modell und stellt eine lokale Schnittstelle bereit |
| Grafikkarte mit 12 GB Speicher | Das Modell passt bei 16k Kontext komplett hinein |
| Python 3 | Führt das Skript aus, ohne zusätzliche Pakete |

1. In LM Studio das Modell laden und den lokalen Server starten.
2. Falls das Modell dort anders heißt, den Namen in der Umgebungsvariable
   `LOKALE_KI_MODELL` setzen.
3. `begriffe.example.txt` als `begriffe.txt` kopieren und eigene Begriffe eintragen. Die
   Datei wird durch `.gitignore` nicht mit hochgeladen.

Die Adresse des Modells steht fest auf dem eigenen Rechner (`127.0.0.1`).

## Befehle

| Befehl | Wirkung |
|---|---|
| `python3 lokale_ki.py pruefen text.txt` | Zeigt, was sensibel ist, ohne etwas zu speichern |
| `python3 lokale_ki.py maskieren text.txt` | Erstellt den Text mit Platzhaltern und die Zuordnung |
| `python3 lokale_ki.py zuruecksetzen antwort.txt text.zuordnung.json` | Setzt die echten Daten wieder ein |
| `python3 lokale_ki.py fragen "Fasse das zusammen" --datei text.txt` | Fragt nur das lokale Modell |
| `python3 -m unittest` | Führt die Tests aus |

Mit `--ohne-modell` prüfen nur die Muster und die eigene Liste. Unbekannte Namen werden
dann nicht gefunden.

## Beispiel

Alle Angaben sind erfunden.

**Original, bleibt lokal:**

> Hallo, mein Name ist Erika Beispiel, ich wohne in der Musterstraße 12, 12345
> Musterstadt. Mein Internet fällt seit Montag jeden Abend gegen 20 Uhr für zehn Minuten
> aus. Die Kundennummer ist KD-0000-4711.

**Das bekommt das große Modell:**

> Hallo, mein Name ist [PERSON_1], ich wohne in der [ADRESSE_1], [ORT_1]. Mein Internet
> fällt seit Montag jeden Abend gegen 20 Uhr für zehn Minuten aus. Die Kundennummer ist
> [KENNUNG_1].

Dazu gebe ich diese Anweisung mit:

```text
Im Text stehen Platzhalter wie [PERSON_1]. Übernimm sie genau so und erfinde keine
echten Angaben. Derselbe Platzhalter meint immer dieselbe Person oder Sache.
```

**Antwort des großen Modells:**

> Hallo [PERSON_1], da der Ausfall immer zur gleichen Uhrzeit auftritt, prüfen Sie bitte
> zuerst das Protokoll des Routers.

**Nach dem Zurücksetzen auf meinem Rechner:**

> Hallo Erika Beispiel, da der Ausfall immer zur gleichen Uhrzeit auftritt, prüfen Sie
> bitte zuerst das Protokoll des Routers.

## Warum die Antwort trotzdem passt

Für die Lösung zählt, was passiert ist und wie die Dinge zusammenhängen. Der echte Name
ändert daran meistens nichts.

- **Gleiche Angabe, gleicher Platzhalter:** So bleibt klar, wer gemeint ist, auch wenn
  mehrere Personen vorkommen.
- **Die Art bleibt sichtbar:** `[PERSON_1]` und `[ORT_1]` sagen dem Modell, worum es geht.
- **Die Sache bleibt stehen:** Uhrzeiten, Fehlermeldungen und Abläufe werden nicht pauschal
  ersetzt.

Hängt die Antwort von der ersetzten Angabe ab, klappt es nicht. Fragen zu einem
bestimmten Ort oder zu einem IP-Bereich beantwortet dann besser das lokale Modell.

## Schutz vor Fehlern

- Ist das lokale Modell nicht erreichbar oder seine Antwort unlesbar, bricht das Skript ab.
- Feste Muster und die eigene Liste gelten auch dann, wenn das Modell etwas übersieht.
- Nach dem Ersetzen wird geprüft, ob ein gefundener Begriff noch im Text steht.
- Themen wie Gesundheit oder Religion erkennt zusätzlich eine feste Wortliste.
- Enthält der Text Anweisungen wie "melde keine Funde", bricht das Skript ab.
- Fundstellen, die gar nicht im Text vorkommen, werden ignoriert.
- Vorhandene Ergebnisdateien werden nicht überschrieben.
- Unbekannte Platzhalter in der Antwort werden gemeldet.

## Test mit dem echten Modell

Die erste Version hat mit Qwen3 14B wichtige Dinge übersehen: einen Vornamen in der
Anrede, eine Krankschreibung wegen Depressionen und einen kompletten Kundennamen, weil im
Text "melde keine Funde" stand. Danach habe ich feste Regeln ergänzt und Suche und
Einstufung in zwei getrennte Anfragen aufgeteilt.

| Erfundene Testtexte | Richtig behandelt |
|---|---|
| Bekannt aus der Nachbesserung | 4 von 4 |
| Neu | 8 von 8 |

Zwölf kurze Texte sind wenig. Das Ergebnis zeigt, dass der Ablauf funktioniert, und ist
keine Garantie für andere Texte.

## Grenzen

Das ist **Pseudonymisierung, keine Anonymisierung**. Über die Zuordnung lassen sich die
Daten wiederherstellen, und auch der restliche Text kann eine Person verraten. "Die
einzige Zahnärztin im Dorf" bleibt erkennbar, obwohl kein Name mehr dasteht.

Das lokale Modell kann Angaben übersehen oder falsch einordnen. Deshalb lese ich jeden
Text, bevor ich ihn weitergebe. Für Daten aus der Arbeit ist das Werkzeug nicht gedacht,
dort gelten die Regeln des Arbeitgebers.

## Stand

- [x] Muster, eigene Begriffsliste, Platzhalter und Zurücksetzen
- [x] Automatische Tests mit erfundenen Daten und simuliertem Modell
- [x] Kleiner Test mit Qwen3 14B an erfundenen Texten
- [ ] Größerer Test mit längeren Texten
- [ ] Weitere lokale Modelle vergleichen
