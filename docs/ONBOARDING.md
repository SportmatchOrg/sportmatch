# docs/ONBOARDING.md

## 1. Qué es SportMatch

SportMatch es una aplicación web responsiva que conecta usuarios que quieren practicar deportes. Incluye autenticación, perfiles, creación y descubrimiento de partidos, solicitudes para unirse, invitaciones, calificaciones, notificaciones push, reportes y moderación. El MVP cubre los requisitos RF‑01 a RF‑06 definidos en [AGENTS.md](../AGENTS.md).

## 2. Requisitos previos

- Node.js 24 (ver `.nvmrc`).
- npm instalado junto con Node.js.
- Docker y Docker Compose para PostgreSQL 18.
- Git configurado con usuario y email.
- Prisma 7 y PostgreSQL 18.
- Firebase para autenticación.
<!-- TODO: verificar si existen archivos de entorno específicos en `front/.env.example` o `back/.env` -->

## 3. Setup paso a paso

Desde la raíz del repositorio:

nvm use
npm install
npm --prefix front ci
npm --prefix back ci
docker compose up -d db

Desarrollo en segundo plano:

npm --prefix front run dev
npm --prefix back run start:dev

Construir y lanzar el frontend:

npm --prefix front run build
npm --prefix front run start

Aplicar formateo de Prettier en el backend:

npm --prefix back run format

Verificación completa antes de cualquier commit o PR:

npm run verify

## 4. Tests y lint

Ejecuta `npm run verify` para ejecutar lint, las pruebas unitarias (`npm --prefix back run test`) y los builds de ambos proyectos. Las pruebas e2e se ejecutan por separado con `npm --prefix back run test:e2e`. El proyecto no genera suites `.spec.ts` automáticamente; usa siempre `--no-spec` al crear recursos y no agregue infraestructura de testing sin un ticket explícito.

## 5. Flujo de trabajo

- Ramas principales: `main` (entrega) y `dev` (integración). Siempre crea ramas desde `dev` y abre PRs hacia `dev`.
- Formatos de ramas:
  - `feature/SPO-###-descripción`
  - `fix/SPO-###-descripción`
  - `chore/SPO-###-descripción`
- Commits: `tipo(SPO-###): mensaje`, ej: `feat(SPO-150): agregar recurso de deportes`.
- Incluir `SPO-###` en el título de la PR y mantener un único objetivo por PR.
- Definition of Done (DoD): completar las cuatro capas (module, controller, service, repository) para cada recurso modificado, correr `npm run verify`, pasar lint y contar con tests unitarios (si existen). Los criterios están en [AGENTS.md §6](#6-mapa-del-codigo) y el checker automático en `.github/workflows/dod-checker.yml`.

## 6. Mapa del código

- `front/`: Next.js 16 con App Router, React 19, TypeScript y Tailwind CSS 4.
- `back/`: NestJS 11 con TypeScript.
  - `prisma/`: Schema, migraciones y seed de Prisma 7.
  - `src/generated/prisma`: cliente generado (no editar manualmente).
  - `src/<resource>/`: módulos con las cuatro capas (module, controller, service, repository).
  - Recursos existentes: `users`, `matches`, `join-requests`, `ratings`, `sports`, `notifications`, `reports`, `moderation-actions`, `reminders`, `user-blocks`, `push-subscriptions`, `storage`, `auth`, `firebase`, `config`, `health`, `kpis`, `ai`, `utils`.
- `docker-compose.yml`: PostgreSQL 18 + backend.
- `package.json` raíz: coordina comandos de ambas apps y configura Husky.
- `.github/`: workflow de CI, automatizaciones y plantilla de PR.

## 7. Primer día: primera contribución

1. Configura el entorno siguiendo el **Setup paso a paso**.
2. Crea una rama desde `dev`:

   ```bash
   git checkout dev
   git pull
   git checkout -b feature/SPO-EXAMPLE-primera-contribucion
   ```

3. Implementa un cambio pequeño, por ejemplo, añade un campo al esquema de Prisma:
   - Edita `back/prisma/schema.prisma` (ejemplo: agrega `preferredSport String` al recurso `matches`).
   - Ejecuta en `back/`:

     ```bash
     npm run db:generate
     npm run db:migrate
     ```

4. Haz commit con formato correcto:

   ```bash
   git add .
   git commit -m "feat(SPO-EXAMPLE): agregar campo de ejemplo"
   ```

5. Sube la rama y abre una PR hacia `dev` usando `.github/PULL_REQUEST_TEMPLATE.md`.

## 8. Problemas comunes

- **Generación fallida del Prisma client**: Asegúrate de estar en `back/` y haber ejecutado `npm run db:generate` después de modificar `back/prisma/schema.prisma`.
- **CORS rechazado en el frontend**: El backend acepta `http://localhost:3000` como origen por defecto. Verifica la variable `FRONT_URL` en `back/.env`.
- **Puertos ocupados**: Confirma que 3000 (front), 3001 (back) y 5432 (DB) estén libres (`lsof -i :3000`, etc.).
- **Base de datos no lista**: Espera a que el healthcheck de Docker marque `healthy` antes de ejecutar comandos que requieran DB.
- **Error de TypeScript**: Importa tipos de Prisma desde `../generated/prisma/client`, nunca desde `@prisma/client`.
- **Falta de tests**: El proyecto no crea suites `.spec.ts` automáticamente; usa `npm run verify` para lint y builds.
- **Intento de push a `main`**: Solo se permiten PRs desde ramas de `dev`; nunca hagas push directo a `main` o `dev`.

<!-- TODO: verificar si existen comandos específicos de linting por carpeta en `front/` y `back/` -->
