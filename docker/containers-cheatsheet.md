# Docker & Compose Operations Cheat Sheet

## Lifecycle & Health
```bash
docker compose up -d --build
docker compose ps
docker compose logs -f --tail=100 <service>
docker inspect --format='{{json .State.Health}}' <container>
```

## Resource & Disk Hygiene
```bash
docker stats --no-stream
docker system df
docker image prune -f
```
