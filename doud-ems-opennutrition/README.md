# doud-ems-opennutrition — paquet Umbrel d'openNutrition

Paquet communautaire **non officiel** d'[openNutrition](https://github.com/DuarteSantos8/openNutrition)
pour le community App Store `doud-ems` (dépôt `D0ou-TigreA/mon-umbrel-store`).
L'amont n'est pas modifié : l'image officielle est épinglée par tag + digest.

## Ce que fait ce paquet

- `app` : `ghcr.io/duartesantos8/opennutrition:0.3.0@sha256:8ec452d8…`
  (digest d'index multi-arch linux/amd64 + linux/arm64), uid 1000.
- `db` : PostgreSQL 17, base `opennutrition`, mot de passe dérivé de
  `${APP_SEED}` (SHA-256) au démarrage — jamais écrit dans le dépôt.
- Volume unique `${APP_DATA_DIR}/data/{db,uploads,next-cache}` ; c'est le
  dossier `db` qui compte pour la sauvegarde.
- Port public `4581`, `requiresHttps: true`.
- Réglages exposés : `APP_URL`, `REGISTRATION_OPEN` (défaut `false`),
  `AI_PROVIDER` (défaut `none`). Leurs défauts vivent dans le
  `docker-compose.yml` (`${VAR:-défaut}`), pas seulement dans le manifeste :
  umbrelOS n'injecte pas le `default:` du manifeste quand rien n'est enregistré.

## ⚠️ DETTE ASSUMÉE — authentification du proxy Umbrel désactivée

**L'authentification du proxy Umbrel est désactivée sur ce paquet parce que
l'app iPhone est une webview ; à réactiver dès que le client iPhone devient
natif comme celui d'openGym.** (Décision d'Édouard, 5 décembre 2026.)

### Pourquoi

L'app iPhone est une coquille Capacitor qui charge l'interface web servie par ce
serveur. Avec le proxy Umbrel actif, `GET /` répond `302` vers
`https://<hôte>:2000/app-auth?…`, un portail que la webview ne peut pas
terminer : iOS ouvre Safari à la place et l'app ne peut pas se connecter.

### Comment (mécanisme repris de `doud-ems-zennotes`)

Dans `docker-compose.yml`, service `app_proxy` :

```yaml
      PROXY_AUTH_ADD: "false"
```

umbrelOS lit cette variable du service `app_proxy` et laisse l'authentification
**active sauf si la valeur est exactement `"false"`** (`getAppProxyAuth()` dans
`packages/umbreld/source/modules/apps/app.ts`, source umbrelOS). C'est le même
mécanisme que `doud-ems-zennotes`.

Ce **n'est pas** un simple élargissement de `PROXY_AUTH_WHITELIST` : la
whitelist ne couvre que des chemins explicites, il faudrait y ajouter `/` et
toutes les routes statiques de Next.js, et le HTML des pages profondes
resterait derrière le portail.

### Ce qui n'est PAS changé (garde-fous conservés)

- L'authentification **propre** d'openNutrition reste active :
  `LOGIN_REQUIRED=true`, sessions + jetons d'intégration. Sans session,
  `/api/v1/foods` répond toujours `401`.
- Les inscriptions restent fermées (`REGISTRATION_OPEN=false`) ; le compte
  administrateur existant est conservé, les ajouts passent par invitation.
- Rien d'autre ne bouge : valeur `requiresHttps`, port `4581`, volumes,
  dérivation du mot de passe PostgreSQL, image amont épinglée.

### Comment revenir en arrière (condition de retour)

1. Dans `doud-ems-opennutrition/docker-compose.yml`, supprimer la ligne
   `PROXY_AUTH_ADD: "false"` du service `app_proxy` (le défaut umbrelOS est
   « authentification active »). Remettre au besoin
   `PROXY_AUTH_WHITELIST: "/api/*"` pour laisser l'API accessible aux clients
   mobiles sans cookie Umbrel.
2. Mettre à jour ce README et la `description`/`releaseNotes` du manifeste
   (la dette disparaît).
3. Bumper la version du paquet (par ex. `0.3.0-3`) et pousser sur `master`.
4. Mettre à jour l'app installée depuis umbrelOS, puis vérifier :
   `GET /` doit redevenir `302` vers `:2000/app-auth` et
   `GET /api/v1/health` rester `200`.

## Versionnement

`version: "0.3.0-2"` est une **révision de paquet**, pas une release amont :
l'image reste 0.3.0. umbrelOS ne compare pas les versions sémantiquement mais
teste l'inégalité (`updateAvailable = latestApp.version !== app.version`), donc
le suffixe suffit à déclencher la mise à jour. Ne pas prétendre qu'une version
amont 0.3.1/0.3.0-2 existe chez l'éditeur.

## Limites connues / non vérifié par le mainteneur du paquet

- Le comportement réel de la webview iOS n'a pas été observé (pas d'iPhone côté
  Umbra) : seule la réponse HTTP du serveur a été mesurée.
- Le jeu de données USDA/DSLD n'est pas importé ; la recherche passe par Open
  Food Facts en direct.
- Une image épinglée par digest d'index couvre amd64 et arm64 de la release
  0.3.0 ; un futur bump amont devra re-résoudre tag **et** digest.
