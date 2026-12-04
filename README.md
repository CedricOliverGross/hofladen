# Hofladen

Dieser Docker-Compose-Stack startet die Hofladen-Webanwendung mit PostgreSQL. Quellcode, Migrationen und Image-Build liegen im separaten [App-Repository](https://github.com/CedricOliverGross/hofladen-app).

## Starten

Du brauchst Docker mit Compose. Klone dieses Repo und erstelle deine lokale Konfiguration:

```bash
git clone https://github.com/CedricOliverGross/hofladen.git
cd hofladen
cp .env.example .env
```

Setze in `.env` ein eigenes `POSTGRES_PASSWORD`. Wähle dafür ein langes, zufälliges Passwort aus Buchstaben und Ziffern, da Compose es direkt in die Datenbank-URL einsetzt. `POSTGRES_USER` und `POSTGRES_DB` kannst du aus der Vorlage übernehmen.

```bash
docker compose up -d
```

Compose startet PostgreSQL, führt offene Migrationen aus und startet dann die Web-App. Öffne auf dem Docker-Rechner [http://localhost:8080/products](http://localhost:8080/products). Eine leere Produktliste ist beim ersten Start normal.

## Stoppen und aktualisieren

Mit `docker compose down` stoppst du den Stack. Die Daten bleiben im Ordner `postgres_data/` erhalten.

Standardmäßig verwenden App und Migration das Image mit dem Tag `latest`. Für eine feste Version kannst du in `.env` zum Beispiel `HOFLADEN_IMAGE_VERSION=v0.2.0` setzen. So lädst du das konfigurierte Image und übernimmst es in den Stack:

```bash
docker compose pull && docker compose up -d
```

Den Status siehst du mit `docker compose ps -a`. Wenn eine Migration fehlschlägt, zeigt `docker compose logs hofladen-migrate` den Fehler.
