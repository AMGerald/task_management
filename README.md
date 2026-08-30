# Task Management

Repositorio unificado del sistema **Task Management**: gestión colaborativa de proyectos y tareas, con backend en **.NET 10 / Clean Architecture** y aplicación de escritorio en **WPF**.

Este repo no contiene código propio: agrupa mediante **git submodules** los dos repositorios del proyecto para poder clonarlos, versionarlos y navegarlos juntos.

| Submódulo | Descripción | Repositorio |
|---|---|---|
| [`backend/`](backend) | API REST (.NET 10, Clean Architecture) con auth JWT, notificaciones en tiempo real (SignalR) y correo (SMTP) | [task_management_backend](https://github.com/AMGerald/task_management_backend) |
| [`desktop_app/`](desktop_app) | Cliente de escritorio (WPF / .NET 10, MVVM) que consume la API | [task_management_desktop_app](https://github.com/AMGerald/task_management_desktop_app) |

---

## Clonar el repositorio (con submódulos)

```bash
git clone --recurse-submodules https://github.com/AMGerald/task_management.git
cd task_management
```

Si ya lo clonaste sin `--recurse-submodules`:

```bash
git submodule update --init --recursive
```

Para actualizar ambos submódulos a la última versión de su rama:

```bash
git submodule update --remote --merge
```

---

## Arquitectura general

```
task_management/
├── backend/            API REST — .NET 10, Clean Architecture (Domain/Application/Infrastructure/Api)
│                        PostgreSQL · JWT · SignalR (WebSocket) · SMTP (MailKit)
└── desktop_app/        Cliente de escritorio — .NET 10, WPF, MVVM
                         CommunityToolkit.Mvvm · DI (Microsoft.Extensions.Hosting) · Serilog · DPAPI
```

El desktop app consume el backend exclusivamente vía **API REST** (`ApiBaseUrl` en su configuración); no comparten proceso ni base de código. Cada submódulo es autocontenido y puede ejecutarse/desplegarse de forma independiente.

---

## Puesta en marcha rápida (entorno local)

### 1. Backend

```bash
cd backend
cp .env.example .env
docker compose up -d          # levanta PostgreSQL

dotnet restore
dotnet user-secrets init --project src/TaskManagement.Api
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Host=localhost;Port=5432;Database=task_management;Username=postgres;Password=postgres" --project src/TaskManagement.Api
dotnet user-secrets set "Jwt:Key" "UNA_CLAVE_LARGA_Y_ALEATORIA_DE_AL_MENOS_32_CARACTERES" --project src/TaskManagement.Api

dotnet ef database update --project src/TaskManagement.Infrastructure --startup-project src/TaskManagement.Api
dotnet run --project src/TaskManagement.Api
```

La API queda en `http://localhost:5023` (HTTP) / `https://localhost:7019` (HTTPS), con documentación OpenAPI en `/scalar` en modo `Development`.

> Guía completa (SMTP, migraciones, configuración de adjuntos, endpoints, reglas de negocio): [`backend/README.md`](backend/README.md)

### 2. Desktop app

```bash
cd desktop_app
dotnet restore TaskManagement.Desktop.slnx
```

Ajusta `ApiBaseUrl` en `src/TaskManagement.Desktop/appsettings.json` para que apunte al backend levantado en el paso anterior (por defecto `http://localhost:5023`), y ejecuta:

```bash
dotnet run --project src/TaskManagement.Desktop/TaskManagement.Desktop.csproj
```

> Guía completa (arquitectura en capas, clientes API, autenticación con refresh automático, logs): [`desktop_app/README.md`](desktop_app/README.md)

---

## Funcionalidades del sistema

- Registro y login de usuarios (JWT + refresh token con rotación).
- Proyectos personales y compartidos, con invitación de miembros por correo.
- Tareas con estados (`Pendiente` / `EnProgreso` / `Completado`), asignación de usuario y vencimiento automático.
- Adjuntos por tarea (hasta 3, con validación de tipo y tamaño).
- Notificaciones in-app (con push en tiempo real vía WebSocket en el backend) y por correo.
- Cliente de escritorio con sesión persistente cifrada localmente (DPAPI) y refresh de token transparente.

El detalle de cada funcionalidad, endpoints y reglas de negocio está documentado en el README de cada submódulo.

---

## Trabajar con los submódulos

- Los cambios de código se hacen y commitean **dentro** de `backend/` o `desktop_app/`, como en cualquier repo independiente (cada uno tiene su propio remoto en GitHub).
- Este repo raíz solo versiona **en qué commit** de cada submódulo se encuentra (el "puntero"). Tras hacer push de cambios dentro de un submódulo, hay que actualizar el puntero desde la raíz:

```bash
git add backend        # o desktop_app
git commit -m "chore: bump backend submodule"
git push
```

- `git status` en la raíz marcará el submódulo como modificado si tiene commits nuevos (locales o remotos) que aún no están reflejados en el puntero de este repo.
