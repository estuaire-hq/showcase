# Setup dev — une fois par machine

Ce que le dépôt suppose déjà en place avant le premier `npm run dev`.

## 1. Clé git-crypt

`.env.development` est chiffré dans git par git-crypt, en **clé symétrique** (pas de trousseau GPG
dans le dépôt) : un clone neuf ne l'a pas et le fichier reste illisible.

```bash
git-crypt unlock <chemin de la clé>   # sauvegardée hors dépôt
```

Si le dépôt est utilisé avec des worktrees git, deux ajustements, **après** l'`unlock` (qui réécrit
les filtres). git-crypt range et cherche sa clé dans le git-dir du worktree courant : la clé posée
par l'`unlock` n'est donc visible que de ce worktree, et `git worktree add` avorte sur le smudge.
On déplace la clé dans le git-dir commun, puis on fait pointer les filtres de la config **locale**
vers lui (`required` reste à `true`, aucun affaiblissement ; CI et autres clones intacts) :

```bash
mv "$(git rev-parse --git-dir)/git-crypt" "$(git rev-parse --git-common-dir)/"   # sauf clone classique
git config filter.git-crypt.smudge 'GIT_DIR="$(git rev-parse --path-format=absolute --git-common-dir)" git-crypt smudge'
git config filter.git-crypt.clean  'GIT_DIR="$(git rev-parse --path-format=absolute --git-common-dir)" git-crypt clean'
git config diff.git-crypt.textconv 'GIT_DIR="$(git rev-parse --path-format=absolute --git-common-dir)" git-crypt diff'
```

Le `mv` ne sert que si l'`unlock` a été lancé depuis un worktree lié (dépôt bare + worktrees) :
dans un clone classique, les deux chemins sont identiques.

## 2. portless (prérequis de `npm run dev`)

`npm run dev` est câblé sur `portless run next dev` : le serveur est servi par le proxy local sous
un nom stable, `https://estuaire.localhost`, plutôt que sur un port. Sans portless installé, la
commande échoue — sortie de secours `PORTLESS=0 npm run dev` (classique `localhost:3000`).

```bash
npm i -g portless
portless service install   # réglage par défaut : HTTPS sur 443, démon global, demande sudo
```

Le dépôt suppose ce réglage par défaut (URL de `wt list`, CORS ci-dessous). Un proxy réglé
autrement marche aussi : `portless list` donne alors l'URL, et ses origines sont à déclarer au CORS.

## 3. CORS du projet Sanity *dev*

Le Studio embarqué (`/studio`) est servi via ces URLs → les origines doivent être déclarées dans les
CORS du projet Sanity **dev** (credentials requis). Via l'UI manage.sanity.io (projet dev → API →
CORS origins), ou en CLI après `npx sanity login` :

```bash
node --env-file=.env.development ./node_modules/.bin/sanity cors add https://estuaire.localhost --credentials
node --env-file=.env.development ./node_modules/.bin/sanity cors add 'https://*.estuaire.localhost' --credentials
```

(le wildcard demande une confirmation interactive → répondre oui ; `allowedDevOrigins` dans
`next.config.ts` couvre déjà ces hôtes côté Next)

## Au quotidien (portless)

- **Un 404 sur `estuaire.localhost` n'est pas une app cassée** : le proxy renvoie 404 pour tout
  nom dont il n'a pas de route vivante. Vérifier `portless list` ; si la route manque, relancer
  proprement (couper le serveur, puis `npm run dev` — ce qui ré-enregistre la route de façon
  fiable). `portless run --force next dev` peut laisser la route **non enregistrée** : le serveur
  répond alors sur son `localhost:<port>` brut pendant que le nom 404e. Post-mortem 0011.
- **Sous-domaine d'un worktree** : portless le tire du dernier segment de la branche
  (`fix/foo` → `https://foo.estuaire.localhost`).
- **Nettoyage** : `portless prune` tue les serveurs orphelins laissés par des sessions plantées.
