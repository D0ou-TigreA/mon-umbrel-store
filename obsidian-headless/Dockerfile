# Obsidian Headless — image pour le community store umbrelOS (« doud-ems »).
#
# Client de synchronisation Obsidian Headless (`ob`) : aucun frontend, aucun
# port écouté. La configuration se fait via le terminal de l'app
# (`ob login`, `ob sync-setup`) — voir README.md.
#
# Épinglage :
#   - image de base par DIGEST (index multi-arch, node:22-slim, relevé le
#     2026-12-12 sur registry-1.docker.io) ;
#   - obsidian-headless par VERSION EXACTE (0.0.14, vérifiée sur npm le
#     2026-12-12). Pas de lockfile : installation `-g` d'un seul paquet sans
#     dépendances directes déclarées ici ; le pin de version joue le rôle du
#     verrou. Si on passe un jour à un package.json local, `npm ci` + lockfile
#     deviendra obligatoire.
#
# AUCUN secret dans cette image : ni identifiant Obsidian, ni token. Le token
# est créé par l'utilisateur via `ob login` et vit dans /data/config (volume).

FROM node:22-slim@sha256:bb1bfa8eeb0ecbb463fc52f1b689d147b73f53cc57ab6cf0d22eb27504e27070

# obsidian-headless exige Node >= 22 (OK avec node:22-slim).
RUN npm install -g obsidian-headless@0.0.14 \
    && npm cache clean --force

# L'utilisateur `node` (uid/gid 1000) existe déjà dans l'image officielle.
# /data est le point de montage du volume app (XDG_CONFIG_HOME=/data/config).
RUN mkdir -p /data/config && chown -R 1000:1000 /data

USER 1000:1000
ENV XDG_CONFIG_HOME=/data/config

# `ob sync --continuous` est le CMD par défaut (surchargé possible dans le
# compose). Si aucun token n'existe encore, `ob` échoue proprement ; l'utilisateur
# fait `ob login` via le terminal de l'app, le conteneur redémarre et sync.
CMD ["ob", "sync", "--continuous"]
