# MCT Timeline — Catalogo OTA (`mcu-timeline-data`)

Questa directory contiene il manifest JSON distribuito Over-The-Air (OTA) e caricato dall'app **MCT Timeline** tramite:

```text
https://raw.githubusercontent.com/colino/mcu-timeline-data/main/catalog.json
```

(definito in `DEFAULT_CATALOG_OTA_URL` dentro `src/services/catalogOtaService.ts`).

---

## Formato richiesto (`CatalogOtaPayload`)

L'app valida il file remoto con `parseCatalogOtaPayload()` (`src/services/catalogOtaService.ts`):

- `version`: intero positivo **strettamente maggiore** di `BUNDLED_CATALOG_VERSION` (attualmente `1`) e della versione già in cache sui dispositivi degli utenti.
- `updatedAt`: timestamp ISO-8601 (es. `"2026-11-30T09:00:00.000Z"`).
- `items`: array non vuoto di `ContentItem` con `id` univoci, `title` non vuoto, `contentType` (`movie` | `tv` | `special`), `franchise` e `studio` validi.

> **Nota**: il servizio OTA controlla gli aggiornamenti in background al massimo **una volta ogni 6 ore** (`CATALOG_OTA_CHECK_INTERVAL_MS`), con timeout di 5 secondi e fallback silenzioso sul catalogo bundled in caso di offline o HTTP 404.

---

## Rigenerare `ota-dist/catalog.json` dal catalogo bundled

Dalla root del progetto `mcu-timeline`:

```bash
node scripts/export_ota_catalog.mjs
```

Opzioni utili:

```bash
# Specifica una nuova versione OTA (es. 3)
node scripts/export_ota_catalog.mjs --version 3

# Output minificato
node scripts/export_ota_catalog.mjs --version 3 --compact
```

Lo script legge `src/features/timeline/data/catalog.json`, valida tutti gli item e i campi richiesti da `catalogOtaService.ts` e scrive `ota-dist/catalog.json`.

---

## Aggiornamento rapido (es. *Avengers: Doomsday* post-uscita / spoiler / metadati)

Per aggiornare rapidamente un titolo già presente (ad es. `id: "avengers-doomsday"`) senza attendere una nuova release sugli store:

1. **Aggiorna i dati** in `src/features/timeline/data/catalog.json` (oppure direttamente in `ota-dist/catalog.json` se stai pubblicando una hotfix sul repo `mcu-timeline-data`):
   - Per aggiornare trama, durata, voto o spoiler (es. note sulle scene post-credit di *Avengers: Doomsday* nella scheda titolo): modifica `overview`, `runtimeMinutes`, `voteAverage`, `releaseDate` o l'array `spoilers` dell'oggetto con `"id": "avengers-doomsday"`.
   - *(Nota tecnica: la sezione dedicata alle scene post-credit `src/features/timeline/data/postCreditScenes*.json` è attualmente separata da `CatalogOtaPayload` ed è bundled nell'app; tramite OTA sui `ContentItem` puoi aggiornare subito l'array `spoilers`, `overview` e tutti i metadati del titolo).*
2. **Incrementa `version`** (es. da `2` a `3`) e aggiorna `updatedAt` con la data/ora corrente ISO-8601:
   ```bash
   node scripts/export_ota_catalog.mjs --version 3
   ```
3. **Verifica la validità del JSON** (anche tramite la suite di test dell'app):
   ```bash
   npm run typecheck && npm test
   ```
4. **Pubblica su GitHub (`colino/mcu-timeline-data`, branch `main`)**:
   - L'app scarica da `https://raw.githubusercontent.com/colino/mcu-timeline-data/main/catalog.json`.
   - Fai commit & push di `catalog.json` (e opzionalmente di questo `README.md`) sul branch `main` del repository `colino/mcu-timeline-data`.

---

## Verifica rapida post-pubblicazione

```bash
curl -fsSL https://raw.githubusercontent.com/colino/mcu-timeline-data/main/catalog.json | node -e '
const fs = require("fs");
const data = JSON.parse(fs.readFileSync(0, "utf8"));
console.log({ version: data.version, updatedAt: data.updatedAt, items: data.items?.length });
'
```
