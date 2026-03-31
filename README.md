# KI-gestützte Artikeldaten-Verarbeitung

n8n-Workflow zur automatischen Extraktion und Aufbereitung von Daten aus Excel- und PDF-Dateien.

---

## Voraussetzungen

- [Docker](https://docs.docker.com/get-docker/) + [Docker Compose](https://docs.docker.com/compose/)

---

## Setup

### 1. Umgebungsvariablen konfigurieren

Eine `.env`-Datei im Projektordner anlegen oder .env.example umbenennen und anpassen:

```env
N8N_ENCRYPTION_KEY=
```

- `N8N_ENCRYPTION_KEY`: z.B. generiert mit `openssl rand -hex 32`. (Schützt gespeicherte Credentials in n8n)

### 2. Starten

**CPU (Mac, Linux, Windows ohne Nvidia):** _langsamer_

```bash
docker compose up -d
```

**ODER mit Nvidia GPU:** _schneller_

```bash
docker compose -f compose.yml -f compose.gpu.nvidia.yml up -d
```

Beim ersten Start werden automatisch heruntergeladen:

- Ollama-Modell: `ministral-3:8b` (~6 GB)

n8n ist verfügbar unter: `http://localhost:5678`

### 3. Workflow importieren

1. n8n öffnen und Account erstellen
2. **Workflows** → **Import from file**
3. `workflow/workflow.json` auswählen
4. Workflow oben rechts mit **Publish** aktivieren

---

## Testing

### Datei senden

**Bash / Git Bash / WSL im Projekt Ordner:**

```bash
curl -X POST -F "data=@examples/Beispielartikel.pdf" http://localhost:5678/webhook/8268a9bf-03d8-473a-b893-c94ed8c0920a --output ~/Desktop/artikeldaten_test.xlsx
```

Die Response landet auf dem Desktop und enthält die befüllte XLSX-Datei. Beispieldateien liegen unter `examples/`.

---
