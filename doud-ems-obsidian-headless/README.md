# Obsidian Headless — paquet umbrelOS « doud-ems »

Client de synchronisation [obsidian-headless](https://www.npmjs.com/package/obsidian-headless) (`ob`) en tâche de fond pour umbrelOS. **Aucune interface web** : tout se configure depuis le terminal de l'app.

- App id : `doud-ems-obsidian-headless`
- Image : `ghcr.io/d0ou-tigrea/obsidian-headless` (build CI, voir `.github/workflows/obsidian-headless.yml` à la racine du store)
- obsidian-headless **0.0.14** (exact), Node 22 (`node:22-slim` épinglé par digest)

## Premier lancement

1. Installez l'app depuis le community store « Mon Store Umbrel_EMS ».
2. Le conteneur démarre `ob sync --continuous`, qui échoue tant qu'aucun jeton n'existe — c'est normal.
3. Ouvrez le **terminal de l'app** (Apps → Obsidian Headless → terminal).
4. Lancez `ob login` → email, mot de passe, code 2FA si votre compte en a un. Le jeton est écrit dans `/data/config/obsidian-headless/auth_token` (0600), sur le volume persistant.
5. Lancez `ob sync-setup` → choisissez le vault distant et le mot de passe de chiffrement de bout en bout du vault. **Quand `ob` demande le dossier local, répondez `/data/vault`** : c'est le seul emplacement persistant et inscriptible (l'utilisateur du conteneur est l'UID 1000, la racine `/` ne l'est pas). Créez-le d'abord si besoin : `mkdir -p /data/vault`.
6. Redémarrez l'app (ou attendez le prochain redémarrage automatique) : `ob sync --continuous` tourne et synchronise en continu.

Si le jeton est révoqué (mot de passe changé, révocation côté Obsidian), refaites l'étape 4.

## Ce que l'image ne contient PAS

Aucun identifiant, aucun jeton, aucun mot de passe. Tout vit dans le volume `data/` de l'app, jamais dans l'image ni dans le dépôt.

## Port fictif

umbrelOS exige un port dans le manifeste. Celui-ci (4582) est **fictif** : rien n'écoute dedans, `app_proxy` pointe vers un port conteneur sans service. Même solution que maple-proxy. N'ouvrez pas 4582 sur votre reverse proxy.

## Publication (fait par le mainteneur du store, pas ici)

1. La CI (`.github/workflows/obsidian-headless.yml`) construit l'image sur tag `obsidian-headless-v*` ou push sur `master` touchant `doud-ems-obsidian-headless/**`, pour `linux/amd64` et `linux/arm64`, et pousse `ghcr.io/d0ou-tigrea/obsidian-headless:<version>` + `latest` et un digest.
2. Reporter le digest publié dans `docker-compose.yml` (`image: ghcr.io/d0ou-tigrea/obsidian-headless:0.1.0@sha256:…`).
3. Ajouter une `icon.png` (placeholder accepté ? non — fournir une icône réelle avant publication).
4. Commit dans `D0ou-TigreA/mon-umbrel-store` sous `doud-ems-obsidian-headless/`.

## Limites connues

- Pas de build local possible dans l'environnement de production (pas de socket Docker) : la CI fait foi.
- `docker-compose.yml` référence l'image **par tag** tant que la CI n'a pas publié le premier digest ; à épingler par digest avant publication dans le store.
- Le 2FA TOTP ne peut pas être stocké ; aucun re-login automatique n'est possible si le jeton est révoqué.
- Obsidian Sync est un service payant d'Obsidian ; ce paquet n'inclut aucun abonnement.
