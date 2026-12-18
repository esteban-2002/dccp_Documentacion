---
resumen: "El PC de Alejandro: Windows 10, Node 24 (el proyecto pide 20), pnpm 9.15.4, PostgreSQL 18, la identidad esteban-2002 por carpeta, los hooks de app/, el .env local y cómo se montan el espacio de trabajo y las bases."
tipo: arquitectura
origen: "configuración hecha con Alejandro el 2026-12-17 y comprobada ese día"
actualizado: 2026-12-18
revisado: 2026-12-18
verificado: false
---

# Entorno local

## Este PC

| Pieza | Valor | Ojo |
|---|---|---|
| Sistema | Windows 10 IoT Enterprise LTSC 2021 | Rutas con espacios: `C:\Users\Alejandro\Documents\P R O Y E C T O S\dccp`. Siempre entre comillas |
| Node.js | 24.15 | El proyecto pide 20 o superior y producción usa 20. Con 24 todo instaló, compiló y probó bien el 2026-12-17. Si algo falla por versión, instalar Node 20 con nvm |
| npm | 11.12 | |
| pnpm | 9.15.4, instalado global con `npm install --global pnpm@9.15.4` | Es la versión que fija Financiera |
| corepack | 0.34 | Lo usa `npm run dev:local` |
| PostgreSQL | 18.4, servicio `postgresql-x64-18`, puerto 5432 | `psql`, `pg_dump` y `pg_isready` en el `PATH`. Hay una carpeta `C:\Program Files\PostgreSQL\16` sin servicio |
| Git Bash | `C:\Program Files\Git\bin\bash.exe` | Hace falta para los scripts `.sh` y para `pnpm build` |

## Identidad de Git por carpeta

Todo lo que esté dentro de `dccp/` usa la cuenta `esteban-2002`; fuera, la identidad personal. La cuenta personal `ZeroFour-04` no se usa nunca en este proyecto.

| Archivo | Qué hace |
|---|---|
| `~/.gitconfig` | Dos `includeIf "gitdir/i:…/dccp/"` y `…/dccp/app/` al final (respaldo previo: `~/.gitconfig.bak-proyecto-juan`) |
| `~/.gitconfig-esteban` | Nombre, correo noreply de `esteban-2002` y la llave `~/.ssh/id_ed25519_esteban` para todo `dccp/` |
| `~/.gitconfig-juan-app` | Solo para `app/`: `core.hooksPath` hacia `~/.git-hooks-juan` |
| `~/.git-hooks-juan/commit-msg` | Bloquea commits con marcas de IA |
| `~/.git-hooks-juan/pre-push` | Bloquea archivos de IA versionados, ramas `lab/*`, correos que no sean el de `esteban-2002` y marcas de IA |
| `app/.git/info/exclude` | Ignora en local `CLAUDE.md`, `AGENTS.md`, `CLAUDE.local.md`, `.claude/`, `.cursor/` |

- **Al clonar** el `includeIf` todavía no aplica la llave: se clona con `GIT_SSH_COMMAND="ssh -i C:/Users/Alejandro/.ssh/id_ed25519_esteban -o IdentitiesOnly=yes" git clone …`.
- `gh` (GitHub CLI) está con la sesión de `ZeroFour-04`: no se usa para escribir en este proyecto. Los PR se hacen desde la web con un navegador donde solo esté `esteban-2002`.
- Si algún día el repositorio de Juan usa husky, sus hooks no corren: `core.hooksPath` manda sobre `.git/hooks`.

## El espacio de trabajo `dccp/`

```text
dccp/
├── CLAUDE.md               ← local, importa @dccp_Documentacion/AGENTS.md
├── .claude/
│   ├── settings.local.json ← sin firmas de IA en commits ni PR
│   └── commands  →  enlace (junction) a dccp_Documentacion/.claude/commands/
├── app/                    ← repo de Juan
└── dccp_Documentacion/     ← esta documentación
```

Para rehacer el enlace en Windows (PowerShell, desde `dccp/`): `New-Item -ItemType Junction -Path .claude\commands -Target dccp_Documentacion\.claude\commands`. En macOS o Linux: `ln -s ../dccp_Documentacion/.claude/commands .claude/commands`. Claude Code reconoció los tres comandos a través del enlace el 2026-12-17.

## Correr el proyecto aquí

1. **Dependencias** (hecho el 2026-12-17): `npm ci` en la raíz de `app/`, en Comunicaciones y en LICENSE_API; `pnpm install --frozen-lockfile` en Financiera.
2. **`.env` local** (hecho): `app/.env`, generado desde `app/.env.example` con secretos aleatorios de desarrollo y el administrador de prueba `admin@dccp.test`. Está ignorado por Git. Agrega `PORT=3000` y los nombres `DCCP_FINANCIERA_APP_PASSWORD` y `DCCP_IDENTITY_APP_PASSWORD`, que pide `create-postgres-dbs.sh` y que `.env.example` llama distinto. Le falta `CONTAWEB_INTERNAL_URL` para LICENSE_API.
3. **Bases y roles** (hecho el 2026-12-18): `financiera`, `dccp_identity` y `dccp_comunicaciones`, con los roles `dccp_owner`, `dccp_migrator` y uno por servicio. Se crean con `app/scripts/create-postgres-dbs.sh` y el usuario administrador `postgres`, cuya contraseña da Alejandro y no se guarda en ningún archivo. Desde Git Bash, en `app/`: `set -a; source .env; set +a; PG_ADMIN_USER=postgres PGHOST=127.0.0.1 bash scripts/create-postgres-dbs.sh`. No borra nada.
4. **Migraciones** (hecho el 2026-12-18): `npm run db:migrate:all` desde `app/`, con Git Bash. Aplica las 50 y luego falla en el build de la API (P-32), que no hace falta para desarrollo.
5. **Superadministrador de prueba** (hecho el 2026-12-18): `pnpm --filter @conta-cloud/api prisma:seed:identity` en Financiera, con el `.env` cargado. Crea `admin@dccp.test` solo en Identity: no puede crear comprobantes en un cliente (P-40); para eso se usa el administrador del cliente.
6. **Arrancar las APIs solo en este PC:** con el `.env` cargado y `FINANCIERA_HOST=127.0.0.1 IDENTITY_HOST=127.0.0.1` (el `.env` trae `0.0.0.0`, que las abre a la red local), en `Financiera/apps/api`: `../../node_modules/.bin/tsx src/identity-server.ts` y `../../node_modules/.bin/tsx src/server.ts`. Responden en `http://127.0.0.1:4001/health` y `:4000/health`.
7. **Pruebas y app:** ver [pruebas_y_ejecucion](pruebas_y_ejecucion.md).

## Ver también

- [pruebas_y_ejecucion](pruebas_y_ejecucion.md) — comandos y último resultado
- [stack](stack.md) — las versiones que pide el proyecto
- [git](../03_Reglas/git.md) — las reglas detrás de la identidad y los hooks
- [despliegue](despliegue.md) — cómo es el mismo montaje en el servidor
- `app/scripts/`
