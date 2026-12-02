# EDUTRAK — Proceso de liberación (release)

> Rúbrica, fila 45. Documento de proceso. **No se ha creado ningún tag ni GitHub Release**; `v1.0.0-rc.1` es una **propuesta** hasta contar con resultados suficientes. Las migraciones de PostgreSQL son **solo hacia adelante** y condicionan el rollback (§8).

## 1. Versionado (SemVer)
- Formato `MAYOR.MENOR.PARCHE[-rc.N]`, con prefijo `v` en los tags.
- **Backend y frontend se versionan por separado**, pero cada release declara su compatibilidad (§2). El frontend (`package.json` tiene `0.0.0`) y el backend aún no tienen versión publicada.
- **MAYOR:** cambio incompatible de API o de esquema que exija coordinar despliegues. **MENOR:** funcionalidad compatible (p. ej. nuevos endpoints). **PARCHE:** correcciones.
- `rc.N` para candidatas; solo se promueve a estable (`v1.0.0`) cuando hay validación en el entorno final.

## 2. Compatibilidad entre versiones
| Backend | Frontend | Nota |
|---|---|---|
| `v1.0.0-rc.1` (migración 0014, 95 operaciones) | `v1.0.0-rc.1` | Par propuesto. El frontend nuevo requiere los endpoints `/api/auth/mfa/*`, sesiones y recuperación. |
| Backend `rc.1` con frontend anterior | — | Compatible: el login responde con sesión normal si el usuario no tiene MFA; usuarios con MFA requieren el frontend nuevo. |
| Frontend `rc.1` con backend anterior | — | **No compatible** (faltan endpoints). |

Orden de despliegue: **backend primero, luego frontend**.

## 3. Flujo de liberación
1. PR hacia la rama principal con la plantilla (ver [políticas](POLITICAS_DE_COLABORACION.md)); CI en verde; una aprobación; squash merge.
2. Orden de integración de esta entrega: **Backend → Frontend → Organización**.
3. Actualizar `CHANGELOG.md` (sección *Unreleased* → versión con fecha).
4. Crear el tag anotado desde la rama principal actualizada y publicar notas (comandos propuestos en el informe final; no ejecutados).
5. Despliegue con la estrategia de §6 y validación con el [checklist de despliegue](CHECKLIST_VALIDACION_DESPLIEGUE.md).
6. Registrar evidencias (capturas, logs, resultados) y actualizar la [matriz](MATRIZ_CUMPLIMIENTO_RUBRICA.md).

## 4. Checklist previo a un release
- [ ] CI del backend en verde en el commit exacto a liberar (`gofmt`, `vet`, `build`, `go test -race`, migraciones dos veces, seed demo, imagen).
- [ ] CI del frontend en verde (`audit:imports`, Vitest, build de producción, build demo, comprobación de fugas, `npm audit`).
- [ ] `CHANGELOG.md` actualizado en ambos repositorios.
- [ ] OpenAPI = rutas (test de contrato).
- [ ] Migraciones nuevas revisadas (forward-only) y probadas sobre una copia de la base con datos.
- [ ] Variables y secretos nuevos configurados en el entorno (ver requisitos de despliegue).
- [ ] Respaldo reciente de PostgreSQL con restauración probada.
- [ ] Sin secretos ni datos reales en el repositorio.
- [ ] Plan de rollback leído por quien despliega.

## 5. Artefactos
- Backend: imagen Docker (`Dockerfile`, usuario no root) o binario `edutrak-api` + `cmd/migrate`.
- Frontend: carpeta `dist/edutrak/browser` (archivos estáticos) del build de producción; no incluye mocks.
- Notas de versión y `CHANGELOG.md`.

## 6. Estrategia de despliegue
Despliegue **por nodos** detrás del balanceador (infraestructura a cargo de otro integrante; ver [arquitectura AWS](infraestructura/ARQUITECTURA_AWS.md)):
1. Respaldo de PostgreSQL.
2. Aplicar migraciones (`cmd/migrate`) **una vez**; son compatibles hacia atrás con el binario anterior solo si son aditivas (la 0014 agrega columnas/tablas; el binario previo las ignora).
3. Actualizar nodos Go uno por uno (`/readyz` antes de volver a recibir tráfico).
4. Publicar el frontend estático.
5. Ejecutar el checklist de validación.

## 7. Configuración de producción
Ver `docs/PRODUCTION_DEPLOYMENT_REQUIREMENTS.md` del frontend y el README del backend. Nuevas variables de esta entrega: `DATA_ENCRYPTION_KEY` (**obligatoria**), `MFA_REQUIRED_ROLES`, `MFA_CHALLENGE_TTL`, `SMTP_*`, `TWILIO_*`, `RECOVERY_*`. `RECOVERY_DEV_CONSOLE` se rechaza en producción.

## 8. Rollback y migraciones
Las migraciones **no se revierten**. Consecuencias:
- **Fallo detectado antes de usar funciones nuevas:** volver al binario anterior es seguro **solo** si la migración es aditiva (la 0014 lo es). Los usuarios que hayan activado MFA no la perderán (los datos permanecen); el binario anterior simplemente no la exigirá, por lo que **tras un rollback de binario la MFA queda sin aplicarse hasta volver a la versión nueva**: comunicarlo.
- **Fallo con datos nuevos ya escritos:** preferir **corregir hacia adelante** (hotfix `PARCHE`). Evitar restaurar el respaldo salvo corrupción, pues se pierden los datos posteriores.
- **Restauración de respaldo:** último recurso; implica ventana de pérdida de datos desde el respaldo y requiere detener escritura.
- **Nunca** editar migraciones aplicadas ni eliminar tablas a mano; una reversión de esquema se hace con una migración nueva revisada.
- Frontend: restaurar la carpeta estática anterior (compatible con el backend nuevo mientras no cambien contratos usados).
- Claves: no rotar `DATA_ENCRYPTION_KEY` sin un procedimiento de re-cifrado: con otra clave los secretos TOTP existentes dejan de poder descifrarse.

## 9. Responsables y evidencias
| Actividad | Responsable propuesto |
|---|---|
| Preparar PR, changelog y tags | Jaret Eduardo González Carrasco |
| Despliegue, HTTPS, variables, respaldos | Juan Pablo Juárez González (infraestructura) |
| Validación funcional y registro de resultados | Ernesto Herrera Martínez |
| Revisión de interfaz y capturas | Daniela Cabello González |

Evidencias a conservar: enlace al run de CI, salida de migraciones, capturas del checklist, versión desplegada (`git describe`), logs de arranque.
