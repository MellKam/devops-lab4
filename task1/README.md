## Task 1 — Nginx Dockerfile

```bash
docker build -t moj-nginx:v1 .
docker run -d -p 8080:80 --name web-kontener moj-nginx:v1
curl http://localhost:8080
```