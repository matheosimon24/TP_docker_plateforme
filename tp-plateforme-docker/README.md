# TP — Mini plateforme Docker

Ce dossier contient une stack Docker Compose répondant au sujet du TP :
- Nginx (port 8080) : page d’entrée + reverse proxy `/whoami`
- whoami : backend de test
- Uptime Kuma : supervision
- Dozzle : logs
- Redis : service interne non exposé

Lancez :
```bash
docker compose up -d
```

Accès :
- `http://localhost:8080/`
- `http://localhost:8080/whoami/`
- `http://localhost:3001/` (Uptime Kuma)
- `http://localhost:9999/` (Dozzle)

