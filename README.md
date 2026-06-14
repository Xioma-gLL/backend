# crud_test_backend

Backend Node.js + Express + PostgreSQL listo para desplegar en Render.

## Variables de entorno

En Render configura:

- `DATABASE_URL`: connection string de PostgreSQL en Render.
- `JWT_SECRET`: clave larga y privada para firmar tokens.
- `JWT_EXPIRES_IN`: tiempo de expiracion del token, por ejemplo `8h`.
- `NODE_ENV`: `production`.

Render asigna automaticamente `PORT`, no lo agregues manualmente.

## Despliegue manual en Render

1. Sube esta carpeta a un repositorio de GitHub.
2. En Render crea una base de datos PostgreSQL.
3. Copia el valor `External Database URL` o `Internal Database URL`.
4. Crea un Web Service apuntando al repositorio.
5. Usa estos comandos:
   - Build Command: `npm install`
   - Start Command: `npm start`
6. Agrega las variables de entorno indicadas arriba.
7. Usa `/health` como Health Check Path.

## Despliegue con Blueprint

Tambien puedes usar el archivo `render.yaml` desde Render Blueprints. Este archivo crea:

- Un Web Service Node llamado `crud-test-backend`.
- Una base de datos PostgreSQL llamada `crud-test-db`.
- La variable `DATABASE_URL` conectada automaticamente a esa base de datos.

## Endpoints principales

- `GET /health`
- `POST /api/auth/register`
- `POST /api/auth/login`
- `GET /api/empresas`
- `POST /api/empresas`
