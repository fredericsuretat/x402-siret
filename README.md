# 🏢 x402 SIRET / SIREN API

Service de lookup d'entreprises françaises via la base **SIRENE officielle** (data.gouv.fr), monétisé par micropaiements **x402** en USDC sur le réseau Base.

## Comment ça marche — le protocole x402

Le protocole x402 réutilise le code HTTP **402 Payment Required** (inutilisé depuis 1997) pour permettre aux agents IA de payer automatiquement des services sans compte, sans clé API, et sans intervention humaine.

```
Agent IA                          Service x402-siret
    │                                     │
    │──── POST /siret ─────────────────► │
    │                                     │  (pas de X-PAYMENT header)
    │◄─── 402 Payment Required ─────────│
    │     {                               │
    │       "x402Version": 1,             │
    │       "accepts": [{                 │
    │         "scheme": "exact",          │
    │         "network": "base",          │
    │         "maxAmountRequired": "0.003"│
    │         "payTo": "0x6458...1A12b",  │
    │         "asset": "0x8335...2913"    │  ← USDC sur Base
    │       }]                            │
    │     }                               │
    │                                     │
    │  (l'agent signe une transaction EIP-3009 et l'encode en base64)
    │                                     │
    │──── POST /siret ─────────────────► │
    │     X-Payment: <base64-proof>       │
    │                                     │
    │                              ┌──── vérifie via x402.org/facilitator
    │                              └──── settle (transfert USDC)
    │                                     │
    │◄─── 200 OK ───────────────────────│
    │     X-Payment-Response: settled     │
    │     { "siren": "...", "nom": "..." }│
```

**Avantages pour les agents IA :**
- Pas de registration, pas d'API key
- Paiement atomique par appel (pas d'abonnement)
- Vérification cryptographique côté serveur
- Compatible avec tous les wallets EIP-3009 (Coinbase, MetaMask, etc.)

## Endpoints

| Méthode | Route | Description | Prix |
|---------|-------|-------------|------|
| `POST` | `/siret` | Recherche par SIRET (14 chiffres) | **0.003 USDC** |
| `POST` | `/siren` | Recherche par SIREN (9 chiffres) + dirigeants | **0.003 USDC** |
| `GET` | `/health` | Statut du service | Gratuit |
| `GET` | `/stats` | Statistiques de paiements | Gratuit |
| `GET` | `/docs` | Documentation interactive | Gratuit |

## Exemples de réponses

### POST /siret
```bash
curl -X POST https://x402-siret.suretat.com/siret \
  -H "Content-Type: application/json" \
  -H "X-Payment: <base64-proof>" \
  -d '{"siret": "55208131766522"}'
```

```json
{
  "siret": "55208131766522",
  "siren": "552081317",
  "nom": "ELECTRICITE DE FRANCE",
  "sigle": "EDF",
  "nom_complet": "ELECTRICITE DE FRANCE (EDF)",
  "adresse": "22-30 22 AVENUE DE WAGRAM 75008 PARIS",
  "code_postal": "75008",
  "ville": "PARIS",
  "coordonnees": "48.876235098,2.2979350788",
  "activite_principale": "35.11Z",
  "categorie": "GE",
  "etat": "A",
  "est_siege": true,
  "date_creation": "1955-01-01",
  "nb_etablissements": 9154,
  "nb_etablissements_ouverts": 3594,
  "dirigeants": [
    { "nom": "CHABANEL", "prenoms": "MATTHIEU", "qualite": "PDG", "type": "personne physique" }
  ]
}
```

### POST /siren
```bash
curl -X POST https://x402-siret.suretat.com/siren \
  -H "Content-Type: application/json" \
  -H "X-Payment: <base64-proof>" \
  -d '{"siren": "552081317"}'
```

### Sans paiement → 402
```json
HTTP/1.1 402 Payment Required

{
  "x402Version": 1,
  "accepts": [{
    "scheme": "exact",
    "network": "base",
    "maxAmountRequired": "0.003",
    "resource": "https://x402-siret.suretat.com/siret",
    "description": "Recherche établissement français par SIRET — Base SIRENE",
    "mimeType": "application/json",
    "payTo": "0x6458941857a70C6cA18c440a316035A21901A12b",
    "maxTimeoutSeconds": 300,
    "asset": "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913"
  }],
  "error": "Payment required"
}
```

## Source des données

- **API :** [recherche-entreprises.api.gouv.fr](https://recherche-entreprises.api.gouv.fr) (DINUM)
- **Base :** SIRENE (INSEE) — mise à jour quotidienne
- **Couverture :** toutes les entreprises françaises (actives et fermées)
- **Auth requise :** non (API publique officielle)

## Infrastructure

- **Runtime :** Node.js 20 + Express
- **Hosting :** Docker sur Freebox VM (192.168.0.94)
- **Port interne :** 3031
- **URL publique :** https://x402-siret.suretat.com (via Traefik + Let's Encrypt)
- **Wallet récepteur :** `0x6458941857a70C6cA18c440a316035A21901A12b`
- **Réseau :** Base (USDC)
- **Facilitateur :** https://x402.org/facilitator (Coinbase, gratuit jusqu'à 1000 tx/mois)

## Variables d'environnement

| Variable | Défaut | Description |
|----------|--------|-------------|
| `PORT` | `3031` | Port d'écoute |
| `PAYMENT_ADDRESS` | `0x6458...` | Wallet USDC destinataire |
| `PRICE_USDC` | `0.003` | Prix par appel |
| `FACILITATOR_URL` | `https://x402.org/facilitator` | URL du facilitateur |
| `TEST_MODE` | `false` | Bypass vérification paiement (dev) |
| `DATA_FILE` | `/app/data/stats.json` | Fichier stats persisté |

## Développement local

```bash
# Clone + install
cd x402-siret/app
npm install

# Mode test (paiement non vérifié)
TEST_MODE=true node server.js

# Test SIRET
curl -X POST http://localhost:3031/siret \
  -H "Content-Type: application/json" \
  -H "X-Payment: dGVzdA==" \
  -d '{"siret": "55208131766522"}'
```

## Déploiement

```bash
# Sur la Freebox VM
cd /home/frederic/Documents/Dev/docker_install/x402-siret
docker compose up -d --build
```

## Intégration client (agent IA)

Pour utiliser ce service depuis un agent IA Node.js avec le SDK x402 :

```javascript
import { wrapFetchWithPayment } from '@x402/fetch';
import { CdpWalletProvider } from '@coinbase/cdp-sdk';

const wallet = await CdpWalletProvider.configure({ /* ... */ });
const fetch402 = wrapFetchWithPayment(fetch, wallet);

const res = await fetch402('https://x402-siret.suretat.com/siret', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ siret: '55208131766522' }),
});
const data = await res.json();
// → { siren, nom, adresse, dirigeants, ... }
```
