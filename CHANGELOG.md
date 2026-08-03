# Changelog — SMS en Masse Make Integration

## 1.0.10 (2026-08-05)

### Fixed

- `listCampaigns`: corrected `iterate` path to `body.data`
- `listCampaigns`: corrected pagination condition to `length(body.data) == 100`
- `makeAnApiCall`: improved error message format
- `base.json`: updated error format to use `body.info`

## 1.0.9 (2026-08-04)

### Fixed

- `campaignStatus`: module made private
- `dlrReceiver`: module made private

## 1.0.8 (2026-07-31)

### Fixed

- Fix base.json error format

## 1.0.7 (2026-07-29)

### Added

- Application SMS en Masse disponible via le lien d'invitation sur Make.
- Authentification requérant une clé API utilisateur SMS en Masse (`X-API-KEY`).

### Fixed

- Correction du problème d'affichage du champ Connection en associant explicitement `smsenmasse-gppwdf` à tous les modules.
- Correction de l'erreur "Invalid URL" sur la validation de connexion en passant l'URL absolue `https://api.smsenmasse.fr/api/v1/sms/balance` dans `connections/apiKey/api.json`.

### Verified

- **Get Balance** : Testé avec succès en conditions réelles dans l'éditeur de scénario Make le 29/07/2026 à 16:23. Données reçues avec succès : `"SMS Credits Available: 257"`.

## 1.0.6

### Fixed

- `listCampaigns`: corrected API path from `/sms` to `/v2/sms`
- `listCampaigns`: added pagination using `page` parameter
- `sendCampaignSms`: `sendAt` type fixed to `date` and formatting to `YYYY-MM-DD HH:mm:ss`
- `base.json`: error format fixed to `[statusCode] {{ifempty(body.message; body.errors)}}`

### Added

- **Module**: Make an API Call — new universal module for arbitrary HTTP requests

## 1.0.5

### Make review compliance fixes

- **Connection**: rename label to "SMS en Masse" (matches app name)
- **Connection**: add `x-api-key` header explicitly in validation request (parameter was not used)
- **Connection**: add `"editable": true` on `apiKey` parameter
- **Connection**: add optional `accountLabel` parameter + metadata for connection identification
- **Connection**: add log sanitization for `x-api-key` header
- **Connection**: improve error format to `[statusCode] message`
- **Modules**: set `"public": true` on all 4 modules (Get Balance, List Campaigns, Send SMS Campaign, SMS Campaign Status Updated)
- **Modules**: standardize error format to `[{{statusCode}}] {{body.message}}` across all modules
- **Universal module**: add "Make an API Call" module for custom endpoint access
- **Webhook**: add `detach` RPC on DLR Receiver

## 1.0.4

### Fixed

- `sendCampaignSms`: champs optionnels utilisent désormais `{{if(param; param; omit)}}` — les champs vides ne sont plus envoyés à l'API
- `sendCampaignSms`: type de `sendAt` corrigé de `date` (ISO 8601) à `text`
- `campaignStatus`: suppression de la propriété `statut_labels` invalide

## 1.0.3

Initial release adapted from the Zapier integration v1.0.3.

### Features

- **Module**: Send SMS Campaign — creates and sends an SMS campaign to one or more recipients
- **Module**: Get Balance — retrieves available SMS credits on the account
- **Module**: List Campaigns — lists SMS campaigns with pagination
- **Trigger**: SMS Campaign Status Updated — instant trigger (webhook) for DLR delivery updates
- API Key authentication via `x-api-key` header
