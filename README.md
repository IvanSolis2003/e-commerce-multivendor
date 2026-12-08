# E-Shop Multivendedor

Marketplace donde varias tiendas publican sus productos y los clientes compran en un solo lugar.

**[Ver la demo](https://ecommerce.iasmtech.com)**

## Qué se puede hacer

- Recorrer productos, categorías y tiendas.
- Ver la ficha de cada producto, con especificaciones y reseñas.
- Registrarse, iniciar sesión y armar un carrito.
- Crear un pedido y revisar el historial.
- Postular como vendedor.
- Administrar catálogo, vendedores y pedidos desde el panel de Strapi.

Es un proyecto de portafolio con datos de demostración. No tiene pasarela de pago: los pedidos quedan registrados como pendientes.

## Tecnologías

| Parte | Tecnologías |
|---|---|
| Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS 4 |
| Backend | Strapi 5, Node.js, TypeScript |
| Datos | PostgreSQL (Neon), imágenes en Cloudinary |
| Infraestructura | Docker, Caddy, Oracle Cloud (ARM), Vercel |
| Automatización | GitHub Actions y GitHub Container Registry |

## Arquitectura

```mermaid
flowchart LR
    U[Navegador] --> F[Next.js en Vercel]
    F --> C[Caddy con HTTPS]
    U --> C
    C --> S[Strapi en Docker]
    S --> D[(PostgreSQL en Neon)]
    S --> I[Cloudinary]
    G[GitHub Actions] -->|imagen ARM| R[GHCR] --> S
```

## Decisiones técnicas

- **Los importes se calculan en el servidor.** El precio, el total y el estado de pago que envíe el navegador se descartan, para que nadie pueda registrar un pedido pagado en cero.
- **Cada usuario ve solo sus pedidos**, incluidas las líneas de cada uno.
- **El stock se descuenta** al agregar líneas a un pedido.
- **El servidor no compila.** GitHub Actions construye la imagen y la instancia solo la descarga.
- **La base puede suspenderse** cuando no hay visitas, para no gastar cómputo de más.

## Ejecutar en local

Necesitas Node.js 20 o superior, una base PostgreSQL que acepte conexiones SSL (por ejemplo, una gratuita de Neon) y una cuenta de Cloudinary.

**Backend**

```bash
cd backend
cp .env.example .env
npm install
npm run develop
```

Completa el `.env` antes de arrancar y agrega también `ENCRYPTION_KEY`. El panel queda en `http://localhost:1337/admin`.

Con una base nueva, habilita en **Settings → Users & Permissions → Roles** las lecturas públicas de productos, categorías, vendedores y reseñas.

**Frontend**

```bash
cd frontend
cp .env.local.example .env.local
npm install
npm run dev
```

En `.env.local`, usa `NEXT_PUBLIC_API_URL=http://localhost:1337`. La tienda queda en `http://localhost:3000`.

## Estructura

```
backend/    API y panel de administración (Strapi)
frontend/   Tienda (Next.js)
deploy/     Docker Compose, Caddy y script de actualización
docs/       Guías de despliegue y migración
```

## Documentación

- [Despliegue en Oracle Cloud](docs/despliegue-oracle.md)
- [Migración de la base de datos a Neon](docs/migracion-bd-neon.md)
- [Despliegue anterior en AWS EC2](docs/despliegue-ec2.md)

## Autor

**Iván Solís** · [Portafolio](https://dev.iasmtech.com) · [GitHub](https://github.com/IvanSolis2003)
