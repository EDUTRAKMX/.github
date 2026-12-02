# EDUTRAK — Unidad 3: implementación final, seguridad, pruebas y liberación

## 1. Identificación académica

| Campo | Información |
|---|---|
| Institución | Universidad Tecnológica de Torreón |
| Programa | Ingeniería en Desarrollo y Gestión de Software |
| Asignatura | Desarrollo Web Profesional |
| Proyecto | **EDUTRAK — Plataforma Web de Seguimiento Académico y Acompañamiento Tutorial** |
| Docente | **MCC. Jesús Del Toro Robledo** |
| Grado y grupo | 8.º A |
| Actividad | Entrega final — Unidad 3 |
| Integrantes | Jaret Eduardo González Carrasco (22170143); Juan Pablo Juárez González (23170112); Daniela Cabello González (23170179); Ernesto Herrera Martínez (23170202) |

> **Estado de esta entrega.** Los cambios de la Unidad 3 están preparados en las ramas `feat/unit3-final-delivery` (backend y frontend) y `docs/unit3-final-delivery` (organización). Los commits y Pull Requests aún no se han creado; por tanto los enlaces a archivos de los repositorios de aplicación corresponden a su estado una vez integrados. Este documento distingue entre **implementado**, **probado localmente**, **pendiente de validación** y **pendiente de despliegue/servicios externos**. La trazabilidad por criterio está en la [matriz de cumplimiento](MATRIZ_CUMPLIMIENTO_RUBRICA.md).

## 2. Introducción
La Unidad 1 definió el problema, el alcance y el diseño; la Unidad 2 documentó prototipos, control de versiones, diagramas y modelo de datos. La Unidad 3 cierra el proyecto: implementa los requisitos de seguridad pendientes (MFA, multisesiones, recuperación de contraseña), documenta los patrones y políticas de colaboración, define y ejecuta pruebas, y prepara la liberación y el despliegue.

## 3. Objetivo de la Unidad 3
Entregar una versión candidata de EDUTRAK con autenticación robusta, evidencia de pruebas honesta, documentación de usuario y técnica, proceso de liberación y requisitos para el despliegue final.

## 4. Continuidad con las Unidades 1 y 2
Se conservan sin reescribir [UNIDAD_1.md](UNIDAD_1.md) y [UNIDAD_2.md](UNIDAD_2.md). Donde esos documentos describen elementos como propuesta (p. ej. 23 tablas, 76 operaciones o la lista de patrones), **el estado final se consulta aquí**: 29 tablas (migración 0014), 95 operaciones OpenAPI y [patrones aplicados](PATRONES_DE_DISENO.md).

## 5. Cumplimiento del MVP
Los módulos prioritarios del MVP están implementados e integrados (Identity, Academic, Attendance QR/manual, Grades, Justifications, Tutoring, Analytics, Audit). Evidencia: escenarios A–N en [CASOS_DE_PRUEBA](CASOS_DE_PRUEBA.md). La fila 21 de la matriz detalla límites vigentes.

## 6. Alcances y limitaciones finales
- **Sin implementar:** NFC (previsto), promedios/calificación final (política institucional no definida), notificaciones por eventos.
- **Propuestas técnicas, no reglas institucionales:** umbrales de alertas.
- **Dependen de terceros:** entrega real de correo/SMS/llamadas; despliegue público.
- **Demo:** el modo de demostración del frontend no incluye MFA, sesiones ni recuperación reales.

## 7. Arquitectura implementada
Monolito modular en Go con arquitectura hexagonal por módulo (dominio, aplicación, puertos, adaptadores), PostgreSQL y frontend Angular 22 feature-based. Ver [ARQUITECTURA_AWS](infraestructura/ARQUITECTURA_AWS.md) para el despliegue propuesto.

```mermaid
flowchart LR
  B[Navegador<br/>Angular 22] -- HTTPS --> N[NGINX / balanceador]
  N --> G1[API Go nodo 1]
  N --> G2[API Go nodo 2]
  G1 & G2 --> P[(PostgreSQL)]
  G1 & G2 -.-> E[(Evidencias EFS)]
  G1 & G2 -.-> X[SMTP · Twilio]
```

## 8. Desarrollo frontend
Componentes standalone, signals, rutas con carga diferida, guards por rol, repositorios por `InjectionToken` con implementación HTTP y modo demo. Novedades de la Unidad 3: página **Seguridad** (MFA, sesiones, teléfono, pregunta secreta), paso de verificación en el login, flujo de **recuperación** y redirección cuando una política exige MFA. Detalle: README del [frontend](https://github.com/EDUTRAKMX/EDUTRAK_FRONTEND).

## 9. Desarrollo backend
API REST con `net/http`, errores unificados (`apperr`), transacciones con auditoría, OpenAPI mantenido y verificado por prueba de contrato. Novedades: TOTP, códigos de respaldo, cifrado AES-256-GCM, sesiones con familia estable, recuperación con adaptadores de entrega. Detalle: README del [backend](https://github.com/EDUTRAKMX/EDUTRAK_BACKEND).

## 10. Integración
Contratos TypeScript alineados con `api/openapi.yaml`; matriz en `docs/API_CONTRACT_MATRIX.md` del frontend. Suites E2E reales (Playwright) contra API y PostgreSQL.

## 11. Base de datos
Migración forward-only `0014_mfa_sessions_recovery.sql`: columna `auth_sessions.family_id` y tablas `user_mfa`, `mfa_backup_codes`, `mfa_challenges`, `user_phones`, `user_secret_questions`, `password_recovery_requests` (29 tablas en total). Se aplicó sobre una base con datos demo sin pérdida. Diccionario base: [Unidad 2](UNIDAD_2.md).

## 12. Patrones de diseño
Repository, Strategy, State, puertos/adaptadores, DI, Interceptor; Observer **no** implementado. Ver [PATRONES_DE_DISENO](PATRONES_DE_DISENO.md).

## 13. Autenticación
Número institucional + contraseña (Argon2id), access JWT corto con `sid`, refresh opaco rotativo (solo su SHA-256 en BD) en cookie `HttpOnly; Secure; SameSite=Strict`, detección de reuso, rol leído de BD en cada petición, rate limit de login.

## 14. MFA
TOTP (RFC 6238, SHA-1, 6 dígitos, 30 s, ±1 ventana, anti-replay por `last_used_step`), secretos cifrados, 10 códigos de respaldo de un solo uso con hash, desafío de login de 5 min y 5 intentos, desactivación con reautenticación, restablecimiento por ADMIN y política por rol (`MFA_REQUIRED_ROLES`, respuesta 403 `mfa_setup_required`). Casos: [MFA](CASOS_DE_PRUEBA.md#mfa--verificación-en-dos-pasos).

## 15. Multisesiones
Listado de sesiones (navegador, red aproximada, actividad), cierre remoto o de todas las demás, identificación de «este dispositivo», carrera revocación/refresh serializada y probada. Casos: [SESSION](CASOS_DE_PRUEBA.md#session--multisesiones).

## 16. Recuperación de contraseña
Canales implementados: **correo, SMS y llamada**; la **pregunta secreta** es un complemento tras el código (no un método independiente). Medidas: respuesta genérica sin enumeración, envío asíncrono, código de 8 dígitos almacenado como HMAC, un solo uso y vencimiento, límite por cuenta/IP, el restablecimiento revoca todas las sesiones y conserva MFA. **Verificación real:** el correo se probó con el adaptador de consola de desarrollo y SMS/llamada con un servidor Twilio falso; la entrega con proveedores reales está **pendiente de servicio externo**.

## 17. Seguridad
Cabeceras seguras, CORS estricto, CSRF por origen/cabecera, validación de entradas en el servidor, consultas parametrizadas, secretos cifrados, logs sin secretos, autorización por rol y relación, restricciones de producción en la configuración. Pruebas: [SECURITY](CASOS_DE_PRUEBA.md#security). No sustituye una auditoría externa.

## 18. Gestión de versiones
GitHub Flow, Conventional Commits y squash merge; ver [POLITICAS_DE_COLABORACION](POLITICAS_DE_COLABORACION.md).

## 19. Pull Requests
Plantilla en los tres repositorios; protección de `master` en backend y frontend verificada previamente (PR [#21](https://github.com/EDUTRAKMX/EDUTRAK_BACKEND/pull/21) y [#9](https://github.com/EDUTRAKMX/EDUTRAK_FRONTEND/pull/9)). El check obligatorio del frontend y la protección de `main` de la organización requieren acción manual (ver políticas §3.2).

## 20. Plan de pruebas
[PLAN_DE_PRUEBAS](PLAN_DE_PRUEBAS.md).

## 21. Evidencias de pruebas
[CASOS_DE_PRUEBA](CASOS_DE_PRUEBA.md) con etapa de origen de cada resultado. Las cifras de etapas distintas no se suman. Cifras medidas en esta etapa: sección «Resultados medidos» de ese documento.

## 22. Registro de defectos
[REGISTRO_DE_DEFECTOS](REGISTRO_DE_DEFECTOS.md) (identificadores documentales locales, sin Jira).

## 23. CI/CD
Backend: `backend-ci.yml` (ejecución previa verificada en [run 46763295051](https://github.com/EDUTRAKMX/EDUTRAK_BACKEND/actions/runs/46763295051); sin ejecución sobre estos cambios). Frontend: `frontend-ci.yml` nuevo (auditoría de imports, Vitest, build de producción y demo, comprobación de fugas, `npm audit`); **no se ha ejecutado en GitHub**. No hay despliegue automático.

## 24. Liberación
[PROCESO_DE_LIBERACION](PROCESO_DE_LIBERACION.md); `CHANGELOG.md` en backend y frontend; versión candidata propuesta `v1.0.0-rc.1` (sin tags ni Releases creados).

## 25. Infraestructura y despliegue
Propuesta y preparación en [ARQUITECTURA_AWS](infraestructura/ARQUITECTURA_AWS.md) a cargo de otro integrante. Requisitos de producción de esta entrega (clave de cifrado, proveedores, migración 0014, variables): `docs/PRODUCTION_DEPLOYMENT_REQUIREMENTS.md` del frontend y README del backend. **No hay evidencia de despliegue público**; use el [checklist](CHECKLIST_VALIDACION_DESPLIEGUE.md).

## 26. Monitoreo y logging
Logging estructurado con request id, `/healthz` y `/readyz`, auditoría en BD; sin secretos en logs. Falta evidencia en el entorno final.

## 27. Manual de usuario
[MANUAL_DE_USUARIO](MANUAL_DE_USUARIO.md), con capturas reales de datos ficticios.

## 28. Matriz de cumplimiento
[MATRIZ_CUMPLIMIENTO_RUBRICA](MATRIZ_CUMPLIMIENTO_RUBRICA.md): filas 11–16 y 21–49, con estados explícitos y sin calificación.

## 29. Resultados
- Implementados y probados localmente: MFA, multisesiones, recuperación (con dobles externos), contratos y E2E reales.
- Pendientes: entrega real de proveedores, ejecución real de CI del frontend, despliegue con HTTPS, teléfono físico para QR, cobertura de Angular.

## 30. Conclusiones
EDUTRAK cuenta con un backend y frontend integrados que cubren el MVP y los requisitos de seguridad de la Unidad 3. La principal brecha restante no es de código sino de **validación externa**: proveedores de mensajería, ejecución de CI en GitHub y entorno de producción. Se documentaron limitaciones y defectos abiertos en lugar de ocultarlos.

## 31. Referencias y evidencias
- [README de la organización](../README.md) · [profile](../profile/README.md)
- [Patrones](PATRONES_DE_DISENO.md) · [Políticas](POLITICAS_DE_COLABORACION.md) · [Plan](PLAN_DE_PRUEBAS.md) · [Casos](CASOS_DE_PRUEBA.md) · [Defectos](REGISTRO_DE_DEFECTOS.md)
- [Manual](MANUAL_DE_USUARIO.md) · [Liberación](PROCESO_DE_LIBERACION.md) · [Checklist de despliegue](CHECKLIST_VALIDACION_DESPLIEGUE.md) · [Matriz](MATRIZ_CUMPLIMIENTO_RUBRICA.md)
- Capturas: `assets/unidad3/manual/`
- Progreso del trabajo: [UNIT3_FINAL_DELIVERY_PROGRESS](UNIT3_FINAL_DELIVERY_PROGRESS.md)
