# Despliegue del backend en una instancia ARM compartida

Strapi corre en Docker en una instancia ARM de Oracle Cloud que ya tiene n8n. El Caddy de n8n resuelve el certificado TLS. La base de datos vive en Neon (ver [migracion-bd-neon.md](migracion-bd-neon.md)) y las imágenes en Cloudinary, así que Strapi no guarda estado en la instancia.

| | |
|---|---|
| Backend | `https://api.ecommerce.iasmtech.com` |
| Frontend (Vercel) | `https://e-commerce-multivendor-vert.vercel.app` |
| Compose | `deploy/docker-compose.compartido.yml` |
| Imagen | `linux/arm64`, construida por GitHub Actions y publicada en GHCR |

## 1. DNS

Registro `A` de `api.ecommerce.iasmtech.com` hacia la IP pública de la instancia, antes de recargar Caddy.

## 2. Código y configuración

```bash
git clone https://github.com/IvanSolis2003/e-commerce-multivendor.git
cd e-commerce-multivendor/deploy
cp .env.example .env
chmod 600 .env
nano .env
```

Además de las variables de `.env.example`:

- `COMPOSE_FILE=docker-compose.compartido.yml`
- `CORS_ORIGINS` con la URL exacta del frontend, sin barra final.
- Los secretos de Strapi se copian sin regenerarlos.

## 3. Levantar

```bash
docker compose pull strapi
docker compose up -d
```

La instancia no compila la imagen. El contenedor tiene un límite de 1 GB de memoria para no afectar a n8n.

## 4. Caddy

Agregar a `/opt/n8n/Caddyfile`:

```
api.ecommerce.iasmtech.com {
  encode gzip
  request_body {
    max_size 50MB
  }
  reverse_proxy strapi-ecommerce:1337
}
```

Validar y recargar:

```bash
cd /opt/n8n
docker compose exec caddy caddy validate --config /etc/caddy/Caddyfile
docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile
```

## 5. Verificar y conectar el frontend

```bash
curl -I https://api.ecommerce.iasmtech.com/_health
curl -s "https://api.ecommerce.iasmtech.com/api/products?pagination[pageSize]=100" | head -c 400
```

En Vercel, cambiar `NEXT_PUBLIC_API_URL` a `https://api.ecommerce.iasmtech.com` y redesplegar.

## Actualizar

```bash
cd ~/e-commerce-multivendor/deploy
./actualizar.sh
```
