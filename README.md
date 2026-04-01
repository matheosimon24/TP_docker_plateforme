# TP — Plateforme Docker (HETIC)

Ce dépôt contient le rendu du **TP "Mini plateforme Docker prête à l’emploi"**.

## Dossier du rendu

Le projet demandé par le sujet se trouve dans :

- `tp-plateforme-docker/`
  - `compose.yml`
  - `nginx/conf.d/default.conf`
  - `nginx/html/index.html`

## Lancer la stack

```bash
cd tp-plateforme-docker
docker compose up -d
```

## Accès

- Page d’accueil (Nginx) : `http://localhost:8080/`
- Whoami via reverse proxy : `http://localhost:8080/whoami/`
- Uptime Kuma : `http://localhost:3001/`
- Dozzle : `http://localhost:9999/`

## Captures attendues (checklist)

- `docker ps`
- `docker network ls`
- `docker volume ls`
- Dozzle (logs visibles)
- Uptime Kuma (monitors visibles)

