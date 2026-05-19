# 🧠 Produktbewertung – KI Sentiment-Analyse mit n8n

Ein n8n-Workflow zur automatischen Sentiment-Analyse von Kundenbewertungen via OpenAI GPT-4o-mini. Ergebnisse werden in Google Sheets gespeichert und per Gmail benachrichtigt.

## Features

- **Webformular**: Kunde gibt Name, Produkt und Bewertungstext ein
- **KI-Analyse**: OpenAI klassifiziert die Stimmung als `positiv`, `negativ` oder `neutral`
- **Automatisches Speichern**: Alle Daten landen direkt in Google Sheets
- **E-Mail-Benachrichtigung**: Das Team wird sofort per Gmail informiert

## Flow-Diagramm

```
On form submission (Webformular)
        │
        ├──────────────────────────┐
        ▼                         ▼
Basic LLM Chain (OpenAI)        Merge (Input 0: Formulardaten)
        │                         ▲
        └──── Sentiment-Wort ─────┘
                                  │
                                  ▼
                           Google Sheets
                           (Zeile anhängen)
                                  │
                                  ▼
                               Gmail
                          (Team-Benachrichtigung)
```

## Tech Stack

| Tool | Zweck |
|---|---|
| **n8n** | Workflow-Automatisierung |
| **OpenAI GPT-4o-mini** | Sentiment-Analyse |
| **Google Sheets** | Datenspeicherung |
| **Gmail** | E-Mail-Benachrichtigung |

## Google Sheets – Spalten anlegen

Die verknüpfte Tabelle benötigt folgende **4 Spalten** (Namen müssen exakt stimmen):

| Spalte | Inhalt | Beispiel |
|---|---|---|
| `Name` | Name des Kunden | Max Mustermann |
| `Produkt` | Name des Produkts | iPhone 15 |
| `Bewertungstext` | Originaler Bewertungstext | "Super Akku, tolles Display..." |
| `Sentiment` | KI-Ergebnis | positiv / negativ / neutral |

## Setup

### 1. Voraussetzungen
- n8n Instanz (Self-hosted oder n8n Cloud)
- OpenAI API Key
- Google Sheets (mit den 4 Spalten aus der Tabelle oben)
- Gmail-Account

### 2. Workflow importieren
1. `workflow/Bewertung.json` in n8n importieren
2. Credentials in den Nodes neu verbinden:

| Node | Credential |
|---|---|
| `Basic LLM Chain` / `OpenAI Chat Model` | OpenAI API |
| `Google Sheets` | Google Sheets OAuth2 |
| `Gmail` | Gmail OAuth2 |

### 3. Konfiguration anpassen
- **Google Sheets Node**: Eigene Tabellen-URL eintragen
- **Gmail Node** (`sendTo`): Empfänger-E-Mail-Adresse anpassen

### 4. Aktivieren
Workflow in n8n aktivieren – das Formular ist danach unter der n8n-Webhook-URL erreichbar.

## Beispiel-Output

**Google Sheets Eintrag:**
| Name | Produkt | Bewertungstext | Sentiment |
|---|---|---|---|
| Max Mustermann | iPhone 15 | Tolle Kamera, super Akku! | positiv |
| Lisa Müller | Kopfhörer XY | Ton ist okay, aber unbequem. | negativ |

**E-Mail:**
```
Betreff: Sentimentanalyse: Neue Kundenbewertung eingegangen

Hallo Team,

eine neue Kundenbewertung wurde eingereicht und ausgewertet:

Name: Max Mustermann
Produkt: iPhone 15
Bewertungstext: Tolle Kamera, super Akku – bin sehr zufrieden!
Sentiment: positiv

Die vollständige Übersicht findet ihr im Google Sheet.
```

## Dateistruktur

```
sentiment-bewertung-n8n/
├── README.md
└── workflow/
    └── Bewertung.json
```

## Lizenz

MIT
