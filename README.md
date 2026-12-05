# ABAQ — Manuales de usuario (sitio público)

Sitio público con los manuales de usuario de la **Plataforma ABAQ** y del **Organizador ABAQ**, construido con [Zensical](https://zensical.org).

El sitio se publica en Railway.

## Contenido

```
docs/
├── index.md                     # Página de inicio
├── guias/
│   ├── index.md                 # Índice de manuales de la plataforma
│   └── usuario/                 # Manuales para Servicio Social y Voluntario General
└── organizador-colaborador/            # Manual del colaborador de Organizador ABAQ
```
*(El Manual para Administrador reside en el repositorio independiente `docs-admin/`).*

## Desarrollo local

Requiere Python 3.12 o superior.

```bash
pip install zensical
zensical serve
```

El sitio queda disponible en `http://localhost:8000` con recarga en vivo.

## Build

```bash
zensical build --clean
```

El sitio generado se guarda en `site/`, que no se versiona.

## Publicación

Cada push a la rama `dev` despliega el sitio en Railway con `.github/workflows/deploy.yml` (secreto `RAILWAY_TOKEN`, usando `Dockerfile` y `railway.json`).

> **Importante:** este repositorio es público. Solo deben vivir aquí los manuales de usuario: Zensical publica cualquier archivo `.md` dentro de `docs/`, aunque no aparezca en el menú.
