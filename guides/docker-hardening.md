# Docker Security Hardening Guide

## 1. Run as Non-Root

```dockerfile
FROM python:3.12-slim
RUN addgroup --system app && adduser --system --ingroup app app
USER app
COPY --chown=app:app . /app
WORKDIR /app
```

## 2. Read-Only Root Filesystem

```yaml
services:
  app:
    image: myapp
    read_only: true
    tmpfs:
      - /tmp
      - /var/run
```

## 3. Drop Capabilities

```yaml
services:
  app:
    cap_drop:
      - ALL
    cap_add:
      - NET_BIND_SERVICE  # Only what's needed
```

## 4. Security Options

```yaml
services:
  app:
    security_opt:
      - no-new-privileges:true
    seccomp: seccomp-profile.json
```

## 5. Resource Limits

```yaml
services:
  app:
    deploy:
      resources:
        limits:
          memory: 512M
          cpus: "0.5"
```

## 6. Use Signed Images

```bash
docker trust sign myapp:latest
docker pull myapp:latest --disable-content-trust=false
```

## 7. Scan for Vulnerabilities

```bash
docker scout quickstart
docker scout cves myapp:latest
trivy image myapp:latest
```
