# Virtual Binder

Virtual Binder es una plataforma para **escanear, catalogar y vender cartas coleccionables** (por ahora Pokémon TCG). Fotografías una carta o una página de carpeta 3×3, el sistema detecta cada carta, la identifica por OCR y muestra su ficha y precios de referencia. Cada usuario tiene una colección pública desde la que otros pueden contactarlo para comprar cartas o lotes.

## Repositorios

| Repositorio | Descripción | Stack |
| --- | --- | --- |
| [`virtual-binder-api`](https://github.com/virtual-binder/virtual-binder-api) | Detección y recorte de cartas, OCR, ficha y precios (TCGplayer y Cardmarket). Migraciones de Supabase. | Python, FastAPI, OpenCV, Tesseract |
| [`virtual-binder-web`](https://github.com/virtual-binder/virtual-binder-web) | Marketplace web y colecciones públicas por usuario (`/[username]`). | Next.js, React, TypeScript, Tailwind |
| [`virtual-binder-mobile`](https://github.com/virtual-binder/virtual-binder-mobile) | App para fotografiar cartas con cámara guiada, revisar fichas y gestionar el perfil. | Expo, React Native, EAS |
| [`virtual-binder-infra`](https://github.com/virtual-binder/virtual-binder-infra) | Infraestructura como código, CI/CD y orquestación del entorno local. | Terraform, AWS, Docker Compose |

## Arquitectura

```mermaid
flowchart LR
    Usuario --> Web[Web · Next.js en Netlify]
    Usuario --> Mobile[App · Expo Android]
    Web -->|HTTPS| API[API FastAPI · AWS Lambda]
    Mobile -->|HTTPS| API
    API -->|Ficha y precios| TCG[TCGdex · Pokémon TCG]
    Web -->|Catálogo público| Supabase[(Supabase)]
    Mobile -->|Perfil y auth| Supabase
    ECR[(Amazon ECR)] -->|Imagen| API
```

El detalle completo está en [`virtual-binder-infra/docs/architecture.md`](https://github.com/virtual-binder/virtual-binder-infra/blob/main/docs/architecture.md).

## Desarrollo local

Clona los cuatro repositorios como directorios hermanos y usa la orquestación de `virtual-binder-infra`:

```bash
mkdir virtual-binder && cd virtual-binder
for r in api web mobile infra; do
  git clone https://github.com/virtual-binder/virtual-binder-$r.git
done

cd virtual-binder-infra
cp .env.example .env
make install
make dev
```

`make dev` levanta PostgreSQL y la API con Docker Compose, y ejecuta Next.js (`http://localhost:3000`) y Expo en el host. La documentación de la API queda en `http://localhost:8000/docs`.

Requisitos: Docker Compose, Node.js, npm, Make y, para ejecutar la API fuera de Docker, Python 3.12+ y Tesseract OCR.

## Contribuir

Los issues y pull requests son bienvenidos. Haz un fork, crea una rama y abre un PR contra `main`. Solo el mantenedor puede aprobar y fusionar cambios. Consulta [CONTRIBUTING.md](https://github.com/virtual-binder/.github/blob/main/CONTRIBUTING.md).

Nunca incluyas claves privadas ni claves `service_role` de Supabase en un PR; la clave `anon` es pública y está limitada por RLS.
