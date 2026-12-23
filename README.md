# TTCL Merchandising

Tienda de camisetas y artículos de TTCL. Proyecto pequeño de 2024: Angular con Material en la web y Express con MongoDB en el servidor. Todo en español.

## Estructura

- `frontend/ttclMerchApp/`: web en Angular. `backend/`: API de Express con un modelo (`Product`) y sus rutas.
- `*.m3u` y `tv*.xml`: listas de televisión que no son de este proyecto.

## Preparar el entorno

```bash
(cd backend && npm ci && cp .env.example .env)
(cd frontend/ttclMerchApp && npm ci && npm start)
```

## Más

[Cómo contribuir](CONTRIBUTING.md) · [Siguientes pasos](docs/SIGUIENTES_PASOS.md) · [Changelog](docs/CHANGELOG.md)
