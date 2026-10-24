# proyectos-microfrontend-dotnet

Aplicación web de gestión de proyectos con una API en **.NET** y un frontend **React** que actúa de host de microfrontends.

## Estructura
- `backend/`: API ASP.NET (`src/`), con registro de logs y almacenamiento en un bucket de AWS.
- `frontend/`: React 18 + Vite + Tailwind CSS, con TanStack Query y Axios.
- `docker-compose.yml`: levanta backend y frontend desde sus Dockerfiles.
- `.github/workflows/`: pipeline de CI/CD.

## Configuración
Las credenciales y cadenas de conexión se pasan por variables de entorno (base de datos, clave JWT, bucket y región de AWS). Nunca se versionan: usar un `.env` local.

## Ejecución
```bash
docker compose up -d --build
```
