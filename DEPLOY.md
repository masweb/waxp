# WAXP Deployment Plan — guillecore VPS Integration

> Integración de WAXP CMS (admin + render) en la infraestructura Docker existente de guillecore.

## Dominio principal

- **guillermovalentin.es** → guillecore (desktop OS + CV)
- **waxp.guillermovalentin.es** → WAXP render (site 23, público)
- **admin.waxp.guillermovalentin.es** → WAXP admin (vuebo + echo admin, demo mode)

---

## Estado actual del VPS

| Recurso | Estado |
|---|---|
| Disco | 38G total, **21G libre** (46% uso) |
| RAM | 1.9G total, **~855M disponible** (swap 4G, 645M usado) |
| Docker | 8 contenedores, ~175M RAM activos |
| Docker disk | 7.7G imágenes + 8G build cache (7.4G reclamable) |
| UFW | Inactivo |
| PostgreSQL | 18-alpine, DB `guillecore_prod` |

## Arquitectura propuesta

```
guillermovalentin.es (nginx) → guillecore backend:8080 + frontend:3000
waxp.guillermovalentin.es (nginx) → waxp-render:3001 → PostgreSQL (waxp_prod)
admin.waxp.guillermovalentin.es (nginx) → waxp-vuebo:80 → waxp-admin:8081 → PostgreSQL (waxp_prod)
```

Ambos servicios echo comparten el mismo contenedor PostgreSQL pero con database separada (`waxp_prod`).

---

## Fases

### Fase 1: Demo mode en backend (echo) ✅ EN PROGRESO

**Objetivo**: Flag `DEMO_MODE=true` bloquea POST/PUT/DELETE excepto login y lectura.

**Archivos**:
- `echo/internal/config/config.go` — `DemoMode bool` en `AdminConfig`
- `echo/internal/middleware/demomode.go` — middleware que devuelve 403 en writes
- `echo/internal/admin/server.go` — registrar middleware en grupo `protected`

### Fase 2: Demo mode en frontend (vuebo) ✅ EN PROGRESO

**Objetivo**: `VITE_DEMO_MODE=true` deshabilita visualmente todos los botones de guardar.

**Archivos**:
- `vuebo/src/composables/useDemoMode.ts` — composable con `isDemo`
- `vuebo/src/components/MainBar.vue` — ocultar floppy, translate; deshabilitar undo/redo
- `vuebo/src/components/editor/settings/PageSettings.vue` — disable save
- `vuebo/src/components/editor/settings/routing/PageForm.vue` — disable save
- `vuebo/src/components/editor/settings/FontManager.vue` — disable save
- `vuebo/src/components/editor/blocks/LanguageSwitcher.vue` — disable save
- `vuebo/src/components/manager/SiteManager.vue` — disable save

### Fase 3: Dockerfile para echo

Multi-stage, compila ambos binarios (admin + render):

```dockerfile
FROM golang:1.24-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o /admin ./cmd/admin
RUN CGO_ENABLED=0 GOOS=linux go build -o /render ./cmd/render

FROM alpine:3.21
RUN apk add --no-cache ca-certificates
COPY --from=builder /admin /usr/local/bin/admin
COPY --from=builder /render /usr/local/bin/render
COPY db/migrations /migrations
```

### Fase 4: Dockerfile para vuebo

Multi-stage, Vite build + nginx:

```dockerfile
FROM node:22-alpine AS builder
WORKDIR /app
COPY package.json pnpm-lock.yaml ./
RUN corepack enable && pnpm install --frozen-lockfile
COPY . .
ENV VITE_END_POINT=https://admin.waxp.guillermovalentin.es
ENV VITE_DEMO_MODE=true
RUN pnpm build

FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
```

### Fase 5: docker-compose.prod.yml (añadir a guillecore)

```yaml
  # WAXP Admin Backend
  waxp-admin:
    build:
      context: ./waxp/echo
      dockerfile: Dockerfile.prod
    command: /usr/local/bin/admin
    container_name: waxp_admin_prod
    env_file:
      - ./waxp/echo/.env.prod
    environment:
      - DB_HOST=postgres
      - DEMO_MODE=true
    volumes:
      - waxp_uploads:/app/uploads
    networks:
      - guillecore_network
    depends_on:
      postgres:
        condition: service_healthy
    restart: always

  # WAXP Render Service
  waxp-render:
    build:
      context: ./waxp/echo
      dockerfile: Dockerfile.prod
    command: /usr/local/bin/render
    container_name: waxp_render_prod
    env_file:
      - ./waxp/echo/.env.prod.render
    volumes:
      - waxp_uploads:/app/uploads
    networks:
      - guillecore_network
    depends_on:
      postgres:
        condition: service_healthy
    restart: always

  # WAXP Vuebo (Admin UI)
  waxp-vuebo:
    build:
      context: ./waxp/vuebo
      dockerfile: Dockerfile.prod
    container_name: waxp_vuebo_prod
    networks:
      - guillecore_network
    restart: always
```

RAM estimada: admin (~10M) + render (~8M) + vuebo/nginx (~5M) = ~23M adicionales.

### Fase 6: PostgreSQL — nueva database `waxp_prod`

No tocamos `guillecore_prod`. Nueva DB en el mismo contenedor:

```bash
docker exec -it guillecore_postgres_prod psql -U guillecore_prod -c "CREATE DATABASE waxp_prod;"
```

DATABASE_URL de echo: `postgres://guillecore_prod:***@postgres:5432/waxp_prod?sslmode=disable`

### Fase 7: Migrar datos del site 23

```bash
# Local: exportar datos
pg_dump -U user -d echo_db --data-only > waxp_seed.sql

# VPS: importar
cat waxp_seed.sql | ssh vps "docker exec -i guillecore_postgres_prod psql -U guillecore_prod -d waxp_prod"
```

Verificar consistencia de IDs: site 23, pages, slugs, SEO, media.

### Fase 8: Nginx — nuevos server blocks

Añadir a `/opt/guillecore/nginx/nginx.conf`:

```nginx
# WAXP Admin - HTTP
server {
    listen 80;
    listen [::]:80;
    server_name admin.waxp.guillermovalentin.es;
    location /.well-known/acme-challenge/ { root /var/www/certbot; }
    location / { return 301 https://$host$request_uri; }
}

# WAXP Admin - HTTPS
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name admin.waxp.guillermovalentin.es;
    ssl_certificate /etc/letsencrypt/live/admin.waxp.guillermovalentin.es/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/admin.waxp.guillermovalentin.es/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384';
    ssl_prefer_server_ciphers off;

    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;

    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;

    client_max_body_size 10M;

    location /api/ {
        proxy_pass http://waxp-admin:8081;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_cache_bypass $http_upgrade;
    }
    location /media/ {
        proxy_pass http://waxp-admin:8081;
    }
    location / {
        proxy_pass http://waxp-vuebo:80;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_cache_bypass $http_upgrade;
    }
}

# WAXP Render - HTTP
server {
    listen 80;
    listen [::]:80;
    server_name waxp.guillermovalentin.es;
    location /.well-known/acme-challenge/ { root /var/www/certbot; }
    location / { return 301 https://$host$request_uri; }
}

# WAXP Render - HTTPS
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name waxp.guillermovalentin.es;
    ssl_certificate /etc/letsencrypt/live/waxp.guillermovalentin.es/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/waxp.guillermovalentin.es/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384';
    ssl_prefer_server_ciphers off;

    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;

    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;

    location / {
        proxy_pass http://waxp-render:3001;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_cache_bypass $http_upgrade;
    }
}
```

### Fase 9: Certificados SSL

```bash
sudo certbot certonly --nginx -d waxp.guillermovalentin.es
sudo certbot certonly --nginx -d admin.waxp.guillermovalentin.es
```

Antes: apuntar DNS records al VPS.

### Fase 10: deploy.sh actualizado

Añadir al script existente los pasos de build/pull de waxp.

---

## Orden de ejecución

| Paso | Qué | Dónde |
|---|---|---|
| 1 | Demo mode middleware + config | `echo/` (local) |
| 2 | `useDemoMode` composable + deshabilitar botones | `vuebo/` (local) |
| 3 | Tests locales (go test + vitest) | local |
| 4 | Commit + push | ambos repos |
| 5 | Crear DB `waxp_prod` en VPS | VPS |
| 6 | Importar datos del site 23 | VPS |
| 7 | Config DNS (subdominios) | DNS |
| 8 | Clonar repos en VPS + `.env.prod` | VPS |
| 9 | Actualizar `docker-compose.prod.yml` + `nginx.conf` | VPS |
| 10 | Certbot SSL | VPS |
| 11 | Build + up | VPS |
| 12 | Verificar render site 23 | Browser |
| 13 | Verificar admin demo mode | Browser |

## Riesgos y mitigaciones

| Riesgo | Mitigación |
|---|---|
| RAM insuficiente | Solo ~23M extra. Libre ~855M + swap 4G |
| Datos inconsistentes al migrar | `pg_dump --data-only` + verificar IDs |
| Disco lleno durante build | Limpiar 7.4G build cache antes |
| `GetLiveSite()` solo retorna 1 site | Correcto, site 23 será el único en `waxp_prod` |
| Media uploads roto | Volumen compartido `waxp_uploads` entre admin y render |

## .env.prod para echo admin

```env
DATABASE_URL=postgres://guillecore_prod:<password>@postgres:5432/waxp_prod?sslmode=disable
JWT_SECRET=<generated-secret>
ADMIN_PORT=:8081
MEDIA_DIR=./uploads
ENV=production
DEMO_MODE=true
DEEPSEEK_API_KEY=<key>
DEEPSEEK_MODEL=deepseek-chat
```

## .env.prod para echo render

```env
DATABASE_URL=postgres://guillecore_prod:<password>@postgres:5432/waxp_prod?sslmode=disable
RENDER_PORT=:3001
MEDIA_DIR=./uploads
ENV=production
```

## Acceso VPS

```bash
ssh vps
cd /opt/guillecore
docker compose -f docker-compose.prod.yml ps
docker stats --no-stream
```
