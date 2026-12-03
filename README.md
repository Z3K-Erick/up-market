# Merca UP

Merca UP es una plataforma de mercado compuesta por una API backend en FastAPI y una SPA frontend.

## Estructura

```
up-market/
├── backend/    # API de Merca UP (FastAPI)
├── frontend/   # SPA de Merca UP
├── docs/       # Documentación del proyecto
├── .env.example
└── .gitignore
```

## Flujo de ramas

- `main`: rama estable; solo recibe merges desde `develop`.
- `develop`: rama de integración.
- `feat/backend`: desarrollo del backend (sale de `develop` y se integra en `develop`).
- `feat/frontend`: desarrollo del frontend (sale de `develop` y se integra en `develop`).

## Configuración

Copia `.env.example` a `.env` y completa las variables necesarias.
