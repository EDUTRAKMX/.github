# EDUTRAK — Plan de pruebas (Unidad 3)

> Rúbrica, fila 37. Los resultados concretos se registran en [CASOS_DE_PRUEBA.md](CASOS_DE_PRUEBA.md) y los defectos en [REGISTRO_DE_DEFECTOS.md](REGISTRO_DE_DEFECTOS.md). Este plan reutiliza la estrategia de [Unidad 1](UNIDAD_1.md) y [Unidad 2](UNIDAD_2.md) y agrega MFA, multisesiones y recuperación de contraseña.

## 1. Objetivos
1. Verificar que las funciones prioritarias del MVP operan de extremo a extremo (Angular → API Go → PostgreSQL).
2. Verificar los controles de seguridad: autenticación, MFA, sesiones, recuperación, autorización por rol y relación, CSRF, inyección SQL y XSS.
3. Detectar regresiones mediante pruebas automáticas reproducibles y CI.
4. Documentar evidencia honesta: qué se ejecutó, con qué resultado y qué quedó pendiente.

## 2. Alcance y exclusiones
| Dentro del alcance | Fuera del alcance (en esta etapa) |
|---|---|
| Autenticación, MFA TOTP, códigos de respaldo, sesiones, recuperación por correo/SMS/llamada/pregunta secreta | Entrega real por SMTP/Twilio a destinatarios reales (solo adaptadores y servidores falsos) |
| Academic, Attendance (QR/manual), Grades, Justifications, Tutoring, Analytics | NFC (previsto, sin implementación) |
| Contrato OpenAPI y contratos TS del frontend | Pruebas de carga y de penetración externa |
| Responsive (9 anchos) y accesibilidad automatizada (axe) | Auditoría WCAG manual completa y lector de pantalla |
| Persistencia ante reinicio de API y PostgreSQL | Despliegue en AWS (responsabilidad de otro integrante; ver [checklist](CHECKLIST_VALIDACION_DESPLIEGUE.md)) |

## 3. Módulos y prioridad
| Prioridad | Módulos |
|---|---|
| P0 | Identity (login, MFA, sesiones, recuperación), control de acceso |
| P1 | Attendance, Grades, Justifications |
| P2 | Academic, Tutoring, Analytics |
| P3 | Responsive/accesibilidad, despliegue |

## 4. Riesgos de prueba
| Riesgo | Mitigación |
|---|---|
| Memoria insuficiente en el equipo de desarrollo (ejecuciones previas interrumpidas) | Una suite a la vez, reutilizar contenedor PostgreSQL, regresiones pesadas delegadas a CI |
| Race detector bloqueado por Windows (`Acceso denegado` al ejecutar el `.test.exe`) | Ejecutar por paquete; CI en Linux con `-race` |
| Proveedores externos sin credenciales | Servidores/adaptadores falsos; se declara «no verificado con proveedor real» |
| Limitador de recuperación en memoria agota intentos en pruebas repetidas | Reiniciar la API entre corridas E2E |

## 5. Tipos de prueba y herramientas
| Tipo | Herramienta | Ubicación |
|---|---|---|
| Unitarias Go | `testing`, table-driven, *fakes* de puertos | `internal/*/{domain,application,...}` |
| Integración Go + PostgreSQL | `TEST_DATABASE_URL`, esquema aislado por prueba (`dbtest`) | `internal/app/*_integration_test.go`, `internal/*/adapters/postgres` |
| Contrato | `openapi_contract_integration_test.go` (rutas ↔ `api/openapi.yaml`) | backend |
| Unitarias Angular | Vitest (`ng test --watch=false`) | `src/**/*.spec.ts` |
| E2E real | Playwright (scripts propios) contra API y PostgreSQL | `scripts/e2e-real/*.mjs` |
| Accesibilidad | `@axe-core/playwright` | `scripts/e2e-real/responsive-a11y.mjs` |
| Dependencias | `npm audit --omit=dev` (frontend) | CI frontend |
| CI | GitHub Actions | `backend-ci.yml` (ejecutado históricamente), `frontend-ci.yml` (nuevo, sin ejecución real aún) |

## 6. Entornos y datos
- **Local:** Docker PostgreSQL (`127.0.0.1:5545`), API Go, Angular `start:local` con HTTPS local.
- **Demo:** frontend con datos simulados (sin MFA ni recuperación reales).
- **CI:** contenedor PostgreSQL del workflow.
- **Staging/producción:** a cargo del integrante de infraestructura; sin evidencia en este repositorio.
- **Datos:** exclusivamente ficticios (`go run ./cmd/seed demo`); cuentas con prefijo institucional ficticio.

## 7. Responsables
Se distingue **responsabilidad asignada** (según [Unidad 1](UNIDAD_1.md)) de **trabajo efectivamente realizado**, que consta en GitHub y no se infiere aquí.

| Integrante | Responsabilidad asignada en pruebas |
|---|---|
| Ernesto Herrera Martínez | Calidad y pruebas (coordinación del plan) |
| Jaret Eduardo González Carrasco | Seguridad y backend (pruebas de Identity y contratos) |
| Daniela Cabello González | Frontend, UX/UI (pruebas de interfaz y responsive) |
| Juan Pablo Juárez González | Integración, asistencia QR y validación de despliegue |

La ejecución de las pruebas de esta entrega fue automatizada desde el entorno de desarrollo del autor de la rama; no se atribuye la ejecución a otros integrantes.

## 8. Criterios
- **Entrada:** código compilando; migraciones aplicadas; PostgreSQL disponible; datos demo cargados.
- **Aceptación de un caso:** resultado obtenido = esperado, con evidencia (log, captura o salida de la prueba).
- **Salida de la etapa:** sin pruebas P0 fallidas; fallos P1 con defecto registrado; omisiones declaradas con motivo.
- Cobertura: se **mide y reporta**; las metas históricas (80 % reglas críticas Go, 70 % lógica Angular) son objetivos internos, no umbrales de la rúbrica ni resultados.

## 9. Procedimiento de ejecución
Backend (PowerShell, desde el repositorio del backend):
```powershell
$env:TEST_DATABASE_URL = "postgres://edutrak:edutrak_dev_password@127.0.0.1:5545/edutrak_integration?sslmode=disable"
go build ./... ; go vet ./...
go test ./... -count=1 -coverprofile=coverage.out
go tool cover -func=coverage.out
```
Frontend:
```powershell
npm ci
npm run audit:imports
npx ng test --watch=false
npx ng build
node scripts/e2e-real/run.mjs   # requiere API y ng serve en ejecución
```
Detalle de arranque: `scripts/integration/README.md` (backend) y `docs/LOCAL_SETUP.md` (frontend).

## 10. Evidencias y defectos
Las salidas se conservan en los informes de cada repositorio, en `docs/assets/unidad3/` y en los logs locales (no versionados). Cada defecto recibe un ID documental local (`D-xxx`; no corresponde a Jira) en el registro.

## 11. Dependencias externas
SMTP (correo), Twilio (SMS y voz), GitHub Actions, AWS. Hasta contar con credenciales y ejecuciones reales, esos puntos se marcan **«Bloqueado por dependencia externa»** o **«Pendiente de despliegue»**.
