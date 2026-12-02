# EDUTRAK — Casos de prueba documentados

> Rúbrica, fila 42. Los casos agrupan **escenarios verificables** (no cada `assert`). Plan: [PLAN_DE_PRUEBAS.md](PLAN_DE_PRUEBAS.md). Defectos: [REGISTRO_DE_DEFECTOS.md](REGISTRO_DE_DEFECTOS.md).

## Convenciones
- **Estados:** Aprobado · Fallido · Pendiente · Omitido · No ejecutado · Bloqueado por dependencia externa.
- **Etapa/versión de origen del resultado:**
  - **U3** = ejecutado en esta etapa, sobre el árbol de trabajo de las ramas `feat/unit3-final-delivery` (backend y frontend) con 2026-12-01 como fecha de ejecución local. Los commits aún no existen: el resultado corresponde a cambios sin commit.
  - **P9.1** = Fase 9.1 del backend (`docs/PHASE9_1_VALIDATION_REPORT.md`), etapa anterior, **no repetida**.
  - **INT** = informe de integración real del frontend (`docs/REAL_INTEGRATION_TEST_REPORT.md`), etapa anterior, **no repetida salvo indicación**.
- Las cifras de etapas distintas **no se suman** como una sola ejecución.
- «Resultado obtenido» solo contiene lo observado; si no se ejecutó, se indica.
- Rutas de evidencia relativas al repositorio indicado (BE = backend, FE = frontend).

## Resumen de ejecuciones de la etapa U3
| Suite | Resultado | Notas |
|---|---|---|
| Backend `go build ./...`, `go vet ./...` | Aprobado | — |
| Backend `go test ./... -count=1` con PostgreSQL | 389 pruebas + 539 subpruebas aprobadas, 0 fallidas; cobertura 48.3 % | Ver [resultados medidos](#resultados-medidos-u3); una primera corrida tuvo 1 fallo de test (D-021), corregido y repetido |
| Backend `go test -race` en `internal/identity/...` y `internal/platform/...` | Aprobado (11 paquetes) | `internal/app` con `-race` no se ejecutó localmente (tiempo/RAM); lo ejecutará CI |
| Frontend Vitest | 65 aprobadas | `npx ng test --watch=false` |
| Frontend `ng build` producción | Aprobado | — |
| E2E real `smoke` / `scenario-auth` / `scenario-security` / `scenario-flows` / `scenario-qr` / `scenario-persistence` | 25 / 21 / 39 / 95 / 18 / 8 comprobaciones aprobadas | Contra API y PostgreSQL reales |
| `manual-screenshots.mjs` | 37/37 comprobaciones; 36 capturas | Insumo del [manual](MANUAL_DE_USUARIO.md) |

## AUTH — Autenticación
| ID | Requisito | Descripción | Prior. | Precondiciones / datos | Pasos | Resultado esperado | Resultado obtenido | Estado | Evidencia / etapa |
|---|---|---|---|---|---|---|---|---|---|
| AUTH-01 | Fila 30 | Login válido por rol (4 roles) | P0 | Datos demo; API y web arriba | Ingresar matrícula y contraseña ficticias | Sesión creada; redirige a inicio del rol; sin tokens en `localStorage` | Cumplido en los 4 roles | Aprobado | FE `scripts/e2e-real/scenario-auth.mjs` (21/21), U3 |
| AUTH-02 | Fila 30 | Credenciales incorrectas | P0 | — | Contraseña errónea | Mensaje genérico, sin enumeración | Mensaje genérico | Aprobado | scenario-auth, U3 |
| AUTH-03 | Fila 34 | Rate limit de login (429 + `Retry-After`) | P0 | — | 5 fallos cuenta+IP | 429 | 429 | Aprobado | scenario-auth, U3 |
| AUTH-04 | Fila 30 | Cookie de refresh `HttpOnly; Secure; SameSite=Strict; Path=/api/auth`; restauración tras recarga; logout cierra otra pestaña | P0 | — | Login, recargar, logout | Sesión restaurada y luego cerrada | Cumplido | Aprobado | scenario-auth, U3 |
| AUTH-05 | Fila 30 | Contraseña temporal → cambio obligatorio | P1 | Cuenta con reset ADMIN | Login con temporal | Solo `me`/`logout`/cambio de contraseña | Cumplido | Aprobado | scenario-auth, U3 |
| AUTH-06 | Fila 38 | Reglas de Identity (JWT, Argon2id, refresh con rotación y reuso) | P0 | — | `go test ./internal/identity/...` | Todas pasan | Todas pasan (con `-race`) | Aprobado | BE, U3 |

## MFA — Verificación en dos pasos
| ID | Requisito | Descripción | Prior. | Precondiciones / datos | Pasos | Resultado esperado | Resultado obtenido | Estado | Evidencia / etapa |
|---|---|---|---|---|---|---|---|---|---|
| MFA-01 | Fila 30 | Enrolamiento y login con TOTP correcto | P0 | Cuenta ficticia sin MFA; calculadora TOTP independiente (RFC 6238) | Activar, confirmar código, cerrar sesión, iniciar con código | Sesión solo tras código válido | Cumplido | Aprobado | BE `TestSecurityMFAFlowOnPostgres`; FE `scenario-security.mjs` (39/39), U3 |
| MFA-02 | Fila 30 | Código incorrecto, vencido, desafío consumido | P0 | — | Código erróneo; esperar vencimiento de 5 min (simulado); reutilizar desafío | 401/rechazo; desafío invalidado a los 5 intentos | Cumplido | Aprobado | BE `TestSecurityMFAAttemptLimitAndExpiry`, U3 |
| MFA-03 | Fila 34 | Reutilización de un código TOTP (replay) concurrente | P0 | — | Dos verificaciones simultáneas con el mismo código | Exactamente una sesión | Una sesión | Aprobado | BE `TestSecurityConcurrentTOTPReplayYieldsOneSession`, U3 |
| MFA-04 | Fila 30 | Códigos de respaldo de un solo uso; desactivación con reautenticación | P1 | MFA activa | Usar un respaldo; reutilizarlo; desactivar con contraseña + código | Primer uso ok; segundo rechazado; MFA desactivada | Cumplido | Aprobado | BE `TestSecurityMFAFlowOnPostgres`; FE scenario-security, U3 |
| MFA-05 | Fila 30 | Política `MFA_REQUIRED_ROLES` bloquea con `mfa_setup_required` | P1 | Rol exigido sin MFA | Llamar rutas protegidas | 403 `mfa_setup_required`; frontend redirige a `/seguridad` | Backend: cumplido. Frontend: solo prueba unitaria | Aprobado (backend + Vitest); **no ejecutado en navegador real** | BE `TestSecurityMFAPolicyForcesEnrolment`; FE `security.page.spec.ts` / interceptor, U3 |
| MFA-06 | Fila 30 | ADMIN restablece MFA | P2 | — | Reset de MFA por ADMIN | MFA eliminada y sesiones revocadas; auditado | Cumplido | Aprobado | BE `TestSecurityAdminResetsMFA`, U3 |
| MFA-07 | Fila 34 | Secretos TOTP cifrados (AES-256-GCM) | P0 | — | Pruebas de `SecretBox` | Cifrado/descifrado correcto; manipulación detectada | Cumplido | Aprobado | BE `internal/identity/adapters/security/secretbox_test.go`, U3 |

## SESSION — Multisesiones
| ID | Requisito | Descripción | Prior. | Precondiciones | Pasos | Esperado | Obtenido | Estado | Evidencia / etapa |
|---|---|---|---|---|---|---|---|---|---|
| SESSION-01 | Fila 31 | Listado de sesiones con «Este dispositivo» y cierre remoto | P0 | Dos contextos de navegador con la misma cuenta | Abrir `/seguridad`, cerrar la otra sesión | Sesión remota cerrada; su refresh falla | Cumplido | Aprobado | FE scenario-security; BE `TestSecuritySessionManagementOnPostgres`, U3 |
| SESSION-02 | Fila 31 | No se puede revocar sesiones ajenas | P0 | Dos usuarios | Usuario A intenta revocar sesión de B | 404/403 sin efecto | Cumplido | Aprobado | BE `TestSecuritySessionManagementOnPostgres`, U3 |
| SESSION-03 | Fila 31 | Revocación concurrente con refresh | P0 | — | 15 rondas de revocar vs. refresh | Siempre queda cerrada | 15/15 | Aprobado | BE `TestSecurityRevokeRacingRefreshAlwaysCloses`, U3 |

## RECOVERY — Recuperación de contraseña
| ID | Requisito | Descripción | Prior. | Precondiciones | Pasos | Esperado | Obtenido | Estado | Evidencia / etapa |
|---|---|---|---|---|---|---|---|---|---|
| RECOVERY-01 | Fila 32 | Recuperación por correo (adaptador de consola de desarrollo) | P0 | Cuenta ficticia | Solicitar, leer código del log, restablecer | Contraseña cambia; sesiones revocadas; MFA conservada | Cumplido | Aprobado (adaptador de desarrollo) | BE `TestSecurityPasswordRecoveryEmailOnPostgres`; FE scenario-security, U3 |
| RECOVERY-02 | Fila 32 | SMS y llamada (Twilio contra servidor falso) y pregunta secreta como complemento | P1 | Teléfono ficticio verificado | Flujo por SMS/llamada | Código entregado al adaptador falso; secreta solo complementa | Cumplido con doble | Aprobado con doble; **entrega real no verificada** | BE `TestSecurityPhoneSMSCallAndSecretQuestionOnPostgres`, U3 |
| RECOVERY-03 | Fila 34 | Sin enumeración de cuentas; límite de 5/cuenta/h | P0 | — | Solicitar con cuenta existente e inexistente | Respuesta equivalente; 429 al exceder | Cumplido | Aprobado | BE `TestSecurityRecoveryDoesNotEnumerateAndIsRateLimited`, U3 |
| RECOVERY-04 | Fila 32 | Expiración y reutilización de código | P0 | — | Reutilizar un código; código vencido | Rechazo | Cubierto por pruebas de dominio/aplicación | Aprobado | BE `internal/identity/{domain,application}`, U3 |
| RECOVERY-05 | Fila 32 | Entrega real por SMTP/Twilio a destinatarios reales | P1 | Credenciales de proveedor | — | Mensaje recibido | No se dispone de credenciales | Bloqueado por dependencia externa | — |

## ACADEMIC / ATTENDANCE / GRADES / JUSTIFICATION / TUTORING / ANALYTICS
Estos escenarios provienen de la etapa INT (A–N) y se volvieron a ejecutar en U3 las suites marcadas.

| ID | Req. | Descripción | Prior. | Esperado | Obtenido | Estado | Evidencia / etapa |
|---|---|---|---|---|---|---|---|
| ACADEMIC-01 | Fila 21 | Escenario A: Director crea periodo, grupo, asignación y franja; 4 roles ven lo suyo; solape → 409 | P2 | Persistido y visible por rol | Cumplido | Aprobado | FE `scenario-flows.mjs` (95/95, escenarios A,B,D,E,F,G,H,K,L), U3 |
| ATTENDANCE-01 | Fila 21 | Escenario C: asistencia por QR de extremo a extremo con negativos (token inventado, duplicado, red no autorizada, vencido, cerrada, tolerancia) | P1 | `PRESENT/QR` persistido; negativos rechazados | Cumplido | Aprobado | `scenario-qr.mjs` (18/18), U3 |
| ATTENDANCE-02 | Fila 21 | Escenario D: asistencia manual y cierre | P1 | Faltas visibles al alumno y tutor | Cumplido | Aprobado | `scenario-flows.mjs`, U3 |
| ATTENDANCE-03 | Fila 21 | Escenario N: cierre externo detiene la rotación del QR | P1 | Rotación se detiene | 8/8 en INT; **no repetida en U3** | Aprobado (INT) | `scenario-qr-rotation` — INT |
| ATTENDANCE-04 | Fila 21 | Escaneo con teléfono físico | P1 | — | No realizado | No ejecutado | Responsable: integrante de despliegue |
| GRADES-01 | Fila 21 | Escenario B: captura de nota, 0 ≠ sin calificar, 101 → 422, ajenos 403 | P1 | Cumplido | Cumplido | Aprobado | `scenario-flows.mjs`, U3 |
| JUSTIFICATION-01 | Fila 21 | Escenarios E/F: flujo Alumno→Tutor→Profesor con PDF real; rechazos | P1 | Estados correctos; ABSENT → JUSTIFIED | Cumplido | Aprobado | `scenario-flows.mjs`, U3 |
| TUTORING-01 | Fila 21 | Escenario G: seguimientos append-only; Director solo lee | P2 | Cumplido | Cumplido | Aprobado | `scenario-flows.mjs`, U3 |
| ANALYTICS-01 | Fila 21 | Escenario H/M: alertas explicables, recálculo idempotente, detalle de grupo | P2 | Cumplido | H aprobado en U3; M (`scenario-director`, 25/25) solo en INT | Aprobado | `scenario-flows.mjs` U3; `scenario-director` INT |

## SECURITY
| ID | Req. | Descripción | Prior. | Esperado | Obtenido | Estado | Evidencia / etapa |
|---|---|---|---|---|---|---|---|
| SECURITY-01 | Fila 33 | Rutas no públicas responden 401 sin token; sin permisos 403 (10 casos de rol, IDOR de justificantes) | P0 | 401/403 | Cumplido | Aprobado | BE `openapi_contract_integration_test.go`; FE escenario K, U3 |
| SECURITY-02 | Fila 34 | CSRF: sin Origin / origen ajeno / sin cabecera → 403 | P0 | 403 | Cumplido | Aprobado | scenario-auth, U3 |
| SECURITY-03 | Fila 34 | Inyección SQL en buscador del directorio | P0 | 200 con 0 resultados | Cumplido | Aprobado | escenario K, U3 |
| SECURITY-04 | Fila 34 | XSS: contenido de campos mostrado como texto | P1 | Sin ejecución de scripts | Cobertura parcial (plantillas Angular escapan por defecto; no hay un caso dedicado de carga útil) | Pendiente | — |
| SECURITY-05 | Fila 34 | Tokens: sin tokens en `localStorage`/`sessionStorage`/cookies legibles; el build de producción no contiene mensajes internos | P0 | Ninguno | Cumplido; comprobación de fuga incluida en `frontend-ci.yml` (sin ejecución real en GitHub) | Aprobado (local) | scenario-auth, U3 |
| SECURITY-06 | Fila 34 | Vulnerabilidades de dependencias | P1 | 0 altas | `npm audit --omit=dev`: 0 vulnerabilidades (local). `govulncheck` no disponible en el entorno | Aprobado (frontend) · No ejecutado (backend) | U3 |

## RESPONSIVE
| ID | Req. | Descripción | Prior. | Esperado | Obtenido | Estado | Evidencia / etapa |
|---|---|---|---|---|---|---|---|
| RESPONSIVE-01 | Fila 22 | 9 anchos sin desbordamiento y axe sin violaciones serias/críticas (22 pantallas) | P2 | 44/44 | 44/44 en INT; **no repetido en U3**. En U3 se detectó contraste 4.42:1 en el botón primario en estado *hover* (preexistente, ver D-011) | Aprobado (INT) | `responsive-a11y.mjs` — INT |
| RESPONSIVE-02 | Fila 48 | Capturas móviles (390×844) de inicio y seguridad | P3 | Imagen válida | Generadas | Aprobado | `assets/unidad3/manual/50-*.png`, `51-*.png`, U3 |

## INTEGRATION
| ID | Req. | Descripción | Prior. | Esperado | Obtenido | Estado | Evidencia / etapa |
|---|---|---|---|---|---|---|---|
| INTEGRATION-01 | Fila 39 | Persistencia tras reiniciar API y PostgreSQL; sesión restaurada | P1 | Datos intactos | 8/8 | Aprobado | `scenario-persistence.mjs`, U3 |
| INTEGRATION-02 | Fila 39 | Recorrido de 25 pantallas de los 4 roles sin errores de API | P1 | Sin errores | 25/25 | Aprobado | `smoke.mjs`, U3 |
| INTEGRATION-03 | Fila 25 | Contrato OpenAPI = rutas (95 operaciones) y respuestas válidas | P0 | Sin discrepancias | Cumplido | Aprobado | BE `openapi_contract_integration_test.go`, U3 |
| INTEGRATION-04 | Fila 39 | Migración 0014 sobre base existente con datos demo | P0 | Aplica sin pérdida | Aplicada correctamente | Aprobado | U3 (base `edutrak_integration`) |

## DEPLOYMENT
| ID | Req. | Descripción | Prior. | Estado | Observación |
|---|---|---|---|---|---|
| DEPLOYMENT-01 | Fila 46 | Dominio, HTTPS y variables de producción | P0 | Pendiente de despliegue | Ver [checklist](CHECKLIST_VALIDACION_DESPLIEGUE.md) |
| DEPLOYMENT-02 | Fila 47 | Logs, health checks (`/healthz`, `/readyz`), respaldos | P1 | Pendiente de despliegue | Los endpoints existen y se comprobaron localmente (`/readyz` → `ready`); falta evidencia en el entorno final |
| DEPLOYMENT-03 | Fila 44 | Ejecución real de `frontend-ci.yml` en GitHub | P1 | No ejecutado | Se ejecutará al abrir el PR |
| DEPLOYMENT-04 | Fila 44 | Ejecución de `backend-ci.yml` sobre estos cambios | P1 | No ejecutado | Run anterior a la etapa: [46763295051](https://github.com/EDUTRAKMX/EDUTRAK_BACKEND/actions/runs/46763295051) (no valida estos cambios) |

## Resultados medidos (U3)
Medidos el 2026-12-01 en el equipo de desarrollo (Windows, PostgreSQL en Docker `127.0.0.1:5545`), sobre cambios sin commit de la rama `feat/unit3-final-delivery`.

### Backend — `go test ./... -count=1 -coverprofile` (con `TEST_DATABASE_URL`)
| Concepto | Resultado |
|---|---|
| Paquetes | 46 con pruebas: **ok**; 10 sin archivos de prueba (`cmd/*`, `migrations`, `ports`, etc.) |
| Pruebas (nivel superior) | **389 aprobadas, 0 fallidas, 0 omitidas** |
| Subpruebas | **539 aprobadas, 0 fallidas** |
| Cobertura global de sentencias | **48.3 %** (no se confunde con cantidad de pruebas; meta histórica interna de 45.27 % en P9.1 no era un umbral de la rúbrica) |
| `-race` | Aprobado en `internal/identity/...` y `internal/platform/...` (11 paquetes). `internal/app` con `-race` **no** se ejecutó localmente |

**Primera corrida completa de la etapa:** una prueba falló, `TestSecurityPhoneSMSCallAndSecretQuestionOnPostgres` (código de recuperación obsoleto, 401 `invalid_recovery_code`). La causa fue una condición de carrera **del propio test** (el envío es asíncrono y el asistente leía el código SMS anterior). Se corrigió esperando una entrega nueva (`codeAfter`), la prueba se repitió 3 veces con resultado correcto y se **volvió a ejecutar la suite completa** con el resultado de la tabla anterior. Registrado como D-021.

**Cobertura por módulo** (por paquete, con las pruebas del propio paquete; los adaptadores `http` y `postgres` de Academic, Grades, Attendance, Justifications, Tutoring y Analytics aparecen en 0 % porque sus rutas se ejercitan desde `internal/app` mediante pruebas de integración, cuya cobertura no se atribuye a esos paquetes):

| Paquete | Cobertura |
|---|---|
| `identity/domain` | 81.6 % |
| `identity/application` | 76.3 % |
| `identity/adapters/security` | 88.2 % |
| `identity/adapters/delivery` | 82.2 % |
| `identity/adapters/ratelimit` | 96.0 % |
| `identity/adapters/http` | 65.3 % |
| `identity/adapters/postgres` | 30.5 % (resto cubierto por integración en `internal/app`) |
| `platform/config` | 95.6 % |
| `platform/httpx` | 97.1 % |
| `grades/application` · `grades/domain` | 96.2 % · 100 % |
| `attendance/application` · `attendance/domain` | 93.4 % · 100 % |
| `justifications/application` · `justifications/domain` | 92.3 % · 96.4 % |
| `tutoring/application` · `analytics/application` | 91.2 % · 87.1 % |
| `academic/application` | 85.5 % |

### Frontend
| Concepto | Resultado |
|---|---|
| Vitest (`npx ng test --watch=false`) | **65 aprobadas** (en la etapa anterior eran 32: no se suman) |
| `ng build` producción | Aprobado; bundle inicial **401.47 kB** sin comprimir / **103.05 kB** transferido (referencia anterior: 381.76 kB / 97.80 kB) |
| `npm audit --omit=dev` | 0 vulnerabilidades |
| Cobertura de código Angular | **No medida** (no hay herramienta de cobertura configurada) |

### Playwright real (API Go + PostgreSQL)
`smoke` 25 · `scenario-auth` 21 · `scenario-security` 39 · `scenario-flows` 95 · `scenario-qr` 18 · `scenario-persistence` 8 · `manual-screenshots` 37 comprobaciones aprobadas. Las «incidencias de consola» de estas corridas corresponden a respuestas 401/422/429 esperadas de casos negativos.

### No ejecutado en esta etapa
Regresión demo completa (1084 comprobaciones previas), `scenario-director`, `scenario-qr-rotation`, `responsive-a11y` (todas de la etapa anterior), `govulncheck`, `go test -race ./internal/app`, CI en GitHub, proveedores reales de correo/SMS/llamada, teléfono físico y despliegue.
