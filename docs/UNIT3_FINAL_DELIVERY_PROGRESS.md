# EDUTRAK — Progreso de la entrega final de la Unidad 3

> Archivo de reanudación del trabajo. Se actualiza al cerrar cada bloque. Última actualización: 2026-12-01.

## Rutas y ramas
| Repositorio | Ruta local | Rama de trabajo | Base |
|---|---|---|---|
| Backend | `EDUTRAK\EDUTRAK BACK` | `feat/unit3-final-delivery` | `master` `e631b5f` |
| Frontend | `EDUTRAK\EDUTRAK_FRONTEND` | `feat/unit3-final-delivery` | `master` `53b2163` |
| Organización | `EDUTRAK\.github` | `docs/unit3-final-delivery` | `main` `afcf081` |

Ningún commit ni push fue ejecutado por el asistente (regla del proyecto). Los cambios están sin commit; el staging se prepara con rutas explícitas.

## Bloques
| Bloque | Estado |
|---|---|
| Backend: MFA, sesiones, recuperación, migración 0014, OpenAPI (95 operaciones), pruebas de integración | Hecho |
| Backend: README, CHANGELOG, plantilla de PR, `CLAUDE.md`, `docs/FRONTEND_INTEGRATION.md`, `.env.example`, scripts de integración | Hecho |
| Frontend: página Seguridad, login con MFA, recuperación, contratos, Vitest, E2E de seguridad | Hecho |
| Frontend: `frontend-ci.yml`, README, CHANGELOG, plantilla de PR, requisitos de despliegue, matriz de contrato | Hecho |
| Capturas del manual (36 generadas; 3 con secretos retiradas del conjunto publicable) | Hecho |
| Documentos de la organización (patrones, políticas, plan, casos, defectos, manual, liberación, checklist, matriz, Unidad 3) | Hecho |
| READMEs de la organización (`README.md`, `profile/README.md`) | Hecho |
| Verificación de enlaces, `git diff --check`, escaneo de secretos | Ver informe final |
| Staging con rutas explícitas (sin commit ni push) | Ver informe final |

## Pendientes que dependen de terceros o de GitHub
- Abrir los 3 PR (orden: Backend → Frontend → Organización) y observar la primera ejecución real de CI.
- Activar el check obligatorio del frontend tras esa ejecución; revisar protección de `main` de la organización.
- Credenciales SMTP/Twilio y validación de entrega real.
- Despliegue con HTTPS y checklist ([CHECKLIST_VALIDACION_DESPLIEGUE](CHECKLIST_VALIDACION_DESPLIEGUE.md)); QR desde teléfono físico.
- Crear tags/Release `v1.0.0-rc.1` solo tras la validación (comandos propuestos en el informe final).

## Notas para reanudar
- Entorno local: contenedor `edutrak-integration-pg` (127.0.0.1:5545); API desde `tmp/edutrak-api.exe` con `scripts/integration/env.sh`; frontend `npm run start:local`. Reiniciar la API entre corridas E2E de recuperación (limitador en memoria).
- No staged: logs (`.ng-*.log`, `tmp/`), cobertura (`coverage*.out`), `dist/`.
- Resultados: [CASOS_DE_PRUEBA](CASOS_DE_PRUEBA.md) (no inventar resultados).
