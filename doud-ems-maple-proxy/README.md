# Maple Proxy — paquet umbrelOS (store `doud-ems`)

Proxy **OpenAI-compatible** de Maple.ai, exposé sur le réseau interne d'umbrelOS
pour que plusieurs apps puissent l'utiliser comme un endpoint `/v1`.

- Image amont : `ghcr.io/mapleprivacylabs/maple-proxy`, version **0.5.1**,
  épinglée par digest d'index multi-arch (amd64 + arm64).
- Paquet : `doud-ems-maple-proxy` dans le community store `doud-ems`.
- App **sans interface web**, sans base de données, sans état applicatif.

## URL d'intégration (le contrat)

Depuis une **autre app du même umbrelOS** (même réseau Docker) :

```
http://doud-ems-maple-proxy_server_1:8080/v1
```

`doud-ems-maple-proxy_server_1` est le nom du conteneur créé par umbrelOS
(`<app_id>_<service>_1`) ; `server` est le nom du service dans
`docker-compose.yml`. Ne pas remplacer par l'id de l'app seul : il ne résout pas.

Exemple :

```sh
curl -sS http://doud-ems-maple-proxy_server_1:8080/v1/models \
  -H "Authorization: Bearer ${MAPLE_API_KEY}"
```

## Authentification : la clé appartient à l'appelant

Le proxy n'embarque **aucune clé**. Chaque requête doit porter
`Authorization: Bearer` suivi de la clé Maple de l'appelant.

| Requête | Réponse |
|---|---|
| sans en-tête `Authorization` | **502** |
| clé Maple invalide | **401** |
| clé valide | réponse de l'enclave Maple |

Conséquence assumée : le quota consommé est celui du porteur de la clé. Une clé
par défaut dans le paquet aurait rendu le quota d'Édouard consommable par
n'importe quelle app du réseau interne.

`GET /health` est le seul endpoint sans clé :
`{"service":"maple-proxy","status":"ok","version":"0.5.1"}`.

Endpoints disponibles : `GET /v1/models`, `POST /v1/chat/completions`,
`POST /v1/embeddings`, `POST /v1/systemone`.

## Réseau

- Le conteneur écoute sur `0.0.0.0:8080` **à l'intérieur** du réseau Docker
  d'umbrelOS : c'est ce qui permet aux autres apps de le joindre.
- Aucun `ports:` publié : l'API n'est **pas** joignable depuis le LAN ni depuis
  l'extérieur, seulement depuis les autres conteneurs de l'Umbrel.
- Aucun service `app_proxy` : il n'y a pas d'interface web à servir.
- Le champ `port: 8080` du manifeste est **obligatoire** dans le schéma
  umbrelOS (`port: z.number().int()` sans défaut). Aucun proxy ne le sert :
  le bouton *Ouvrir* de la tuile ne mène à rien d'utile. C'est une contrainte
  du store, pas une fonctionnalité.

## Données et sauvegarde

Un seul fichier persistant : `${APP_DATA_DIR}/data/cache-namespace-root`.

C'est le secret `MAPLE_CACHE_NAMESPACE_ROOT` — un **secret client** (base64 de
32 octets aléatoires), pas un chemin, voir `proxy/README.md` en amont. Il garde
les entrées de cache provider stables entre redémarrages et mises à jour.

- Généré **une seule fois** au premier démarrage par le service `server`
  (`/dev/urandom`, 32 octets, base64), stocké en `0600`, propriétaire 1001:1001.
- Jamais régénéré : le supprimer vide le cache provider (les requêtes
  fonctionnent toujours, elles repassent simplement par le fournisseur).
- Jamais écrit dans le dépôt ni journalisé.
- Sauvegardé par umbrelOS avec le dossier de données de l'app. Une
  réinstallation (désinstallation puis installation) repart d'un secret neuf.

Aucune base de données, aucun autre état : le conteneur peut être recréé sans
perte.

## Permissions du dossier de données

L'image tourne en `USER maple` (**uid/gid 1001**, lu dans son `/etc/passwd`).
umbrelOS ne chown pas les bind mounts de façon fiable, donc un service `init`
(one-shot, root, `alpine:3.19`) fait `mkdir -p /data && chown -R 1001:1001
/data` et `server` démarre après lui
(`depends_on: init: condition: service_completed_successfully`).

Rien à faire à la main côté utilisateur.

## Mettre à jour la version

1. Résoudre le tag **et** le digest réels, sans recopier les précédents. Depuis
   un hôte qui a Docker (pas ce conteneur-ci, qui n'a pas de démon) :

   ```sh
   docker manifest inspect ghcr.io/mapleprivacylabs/maple-proxy:<tag>
   ```

   Prendre le digest **d'index** (`docker-content-digest` du tag) pour rester
   multi-arch, et noter les digests amd64/arm64 en commentaire.

2. Bump **ensemble**, dans le même commit :
   - `doud-ems-maple-proxy/umbrel-app.yml` → `version:` et `releaseNotes:` ;
   - `doud-ems-maple-proxy/docker-compose.yml` → `image: ...:<tag>@sha256:...`
     et les digests du commentaire au-dessus.
3. Valider avant push (loader strict, test de clé dupliquée, self-test du
   détecteur). Un YAML invalide rend l'app non installable **et** non
   désinstallable.
4. `git add doud-ems-maple-proxy && git commit && git push origin master`.
   umbrelOS lit `master` immédiatement, sans étape de staging.
5. Relire la preuve : contenu du manifest à l'URL raw et `git ls-remote`.

Ne jamais repasser en `latest` ni en 0.4.x (cassé contre l'enclave actuelle :
502 « Encryption error: transport-v2 request is invalid »).
