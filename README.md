# Estuaire

Site vitrine pour Mosaique Production / marque Estuaire. Construit avec Next.js 15, Sanity Cloud et Tailwind CSS v4, deploye via Coolify sur VPS OVH.

## Prerequis

- **Node.js** 20+ (LTS)
- **npm** 10+
- **git-crypt** (`sudo apt install git-crypt` ou `brew install git-crypt`)
- Cle symetrique git-crypt (demander au lead dev)
- **portless** (`npm i -g portless`) — proxy de dev requis par `npm run dev` (voir [`docs/dev-setup.md`](docs/dev-setup.md))

## Installation

```bash
# 1. Cloner le depot
git clone <repo-url> estuaire
cd estuaire

# 2. Deverrouiller les fichiers chiffres (une seule fois)
git-crypt unlock /chemin/vers/estuaire.key

# 3. Installer les dependances
npm install

# 4. Installer portless (proxy de dev) et son proxy local, une seule fois
npm i -g portless
portless service install --port 8443   # HTTPS sur 8443

# 5. Lancer le serveur de developpement
npm run dev
```

Le serveur démarre sur **`https://estuaire.localhost:8443`** (via portless, réglage décrit dans [`docs/dev-setup.md`](docs/dev-setup.md)). Le Studio Sanity est à `https://estuaire.localhost:8443/studio`. Avec un proxy portless réglé autrement, `portless list` donne l'URL. Pour revenir au classique `localhost:3000` (ou si portless n'est pas installé) : `PORTLESS=0 npm run dev`.

## Scripts disponibles

| Commande | Action |
|----------|--------|
| `npm run dev` | Serveur de dev avec Turbopack |
| `npm run build` | Build de production (sortie standalone) |
| `npm run start` | Demarrer le serveur de production |
| `npm run lint` | Verification Biome (lint + format) |
| `npm run format` | Correction automatique Biome |

## Structure du projet

```
src/
  app/                    # Routes App Router
    (site)/               # Pages publiques
    studio/[[...tool]]/   # Sanity Studio embarque
    api/                  # Routes API (revalidation)
  lib/
    sanity/               # Client, fetch wrapper, requetes GROQ
  sanity/
    schemas/              # Schemas Sanity (document & object)
```

## Gestion des secrets

| Environnement | Source des variables | Mecanisme |
|---------------|---------------------|-----------|
| Local (dev) | `.env.development` | git-crypt (clair sur disque, chiffre dans git) |
| Production | UI Coolify | Variables injectees dans le conteneur Docker |

Voir [`.env.example`](.env.example) pour la liste des variables attendues.

## Deploiement

Le push sur `main` declenche un deploiement automatique via Coolify sur le VPS OVH. Le `Dockerfile` multi-stage est fourni a la racine du projet.
