# Docker Networking & Container DNS Troubleshooting Runbook

## Inspect Networks & Attached Containers
```bash
docker network ls
docker network inspect monitoring
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}} {{end}}' <container>
```

## DNS & Connectivity Checks From Inside a Container
```bash
docker exec -it <container> getent hosts prometheus
docker exec -it <container> sh -c 'nc -zv prometheus 9090'
```

## Common Host-Level Pitfalls
- Verify `net.ipv4.ip_forward = 1` on the Docker host (`sysctl net.ipv4.ip_forward`).
- When using UFW with Docker, remember Docker inserts NAT/FORWARD rules directly into `iptables`; bind internal ports to `127.0.0.1:PORT:PORT` in `docker-compose.yml` to avoid unintended public exposure.
