# EDUTRAK — Checklist de validación de despliegue

> Para completar por el integrante responsable del despliegue (rúbrica, filas 46 y 47). **Estado inicial: todo pendiente.** Marque solo lo que haya comprobado y anexe evidencia (captura, log o salida). No marque elementos no verificados. Los datos de prueba deben ser ficticios.

Fecha: ________  Versión backend: ________  Versión frontend: ________  Responsable: ________

## 1. Dominio y HTTPS
- [ ] El dominio resuelve al balanceador. Evidencia:
- [ ] Certificado TLS válido (cadena completa, no expirado). Evidencia:
- [ ] HTTP redirige a HTTPS; cabecera HSTS si aplica.
- [ ] Frontend y API bajo el mismo sitio (o `AUTH_ALLOWED_ORIGINS`/`CORS_ALLOWED_ORIGINS` correctos).

## 2. Variables y secretos (solo nombres; nunca valores)
- [ ] `APP_ENV=production`
- [ ] `DATABASE_URL` con contraseña no de ejemplo
- [ ] Claves JWT propias y distintas
- [ ] `DATA_ENCRYPTION_KEY` (Base64 de 32 bytes) generada y guardada en el gestor de secretos
- [ ] `ALLOWED_NETWORKS` con los rangos institucionales (sin `/0`)
- [ ] `TRUSTED_PROXIES` con el balanceador
- [ ] `STORAGE_DIR` absoluto, fuera de carpeta pública, persistente (EFS)
- [ ] `MFA_REQUIRED_ROLES` decidido por la institución
- [ ] `SMTP_*` configurado (correo) · `TWILIO_*` configurado (SMS/voz) · `RECOVERY_DEV_CONSOLE` **ausente**
- [ ] La API arranca (no rechaza la configuración)

## 3. PostgreSQL y migraciones
- [ ] Respaldo previo realizado y restauración probada.
- [ ] `cmd/migrate` aplicado; tabla de migraciones llega a **0014**. Evidencia:
- [ ] Segunda ejecución de migraciones sin cambios (idempotente).
- [ ] Datos iniciales: cuenta ADMIN creada; **sin** `seed demo` en producción.

## 4. Salud y registros
- [ ] `GET /healthz` y `GET /readyz` → 200 en cada nodo. Evidencia:
- [ ] Los logs incluyen request id y no contienen contraseñas, tokens ni códigos.
- [ ] Rotación/retención de logs definida.
- [ ] Respaldo programado y ubicación documentada.

## 5. Autenticación y seguridad (con cuentas de prueba)
- [ ] Login de los 4 roles (Director, Profesor, Tutor, Alumno).
- [ ] Cookie de refresh `HttpOnly; Secure; SameSite=Strict`.
- [ ] MFA: activar, cerrar sesión, entrar con código, usar un código de respaldo, desactivar.
- [ ] Multisesiones: abrir dos dispositivos, listar, cerrar una sesión remota.
- [ ] Recuperación por **correo real** (llega y funciona).
- [ ] Recuperación por **SMS real** (llega y funciona) · por **llamada real**.
- [ ] Rate limit de recuperación y de login responde 429.
- [ ] Cabeceras de seguridad presentes (nosniff, DENY, no-store).

## 6. Funcionalidad por rol
- [ ] Director: periodos, grupos, asignaciones, analytics.
- [ ] Profesor: sesión de asistencia con QR, asistencia manual, cierre, calificaciones, decisión final de justificantes.
- [ ] Tutor: alumnos, seguimientos, justificantes, alertas.
- [ ] Alumno: horario, calificaciones, asistencia, solicitud de justificante con evidencia.
- [ ] **QR desde un teléfono físico** dentro de la red autorizada; y rechazo fuera de ella.

## 7. Rollback
- [ ] Procedimiento de [rollback](PROCESO_DE_LIBERACION.md#8-rollback-y-migraciones) leído y ensayado (al menos el reinicio del binario previo).
- [ ] Contacto de guardia y ventana definidos.

## 8. Evidencias
Anexe en `docs/assets/unidad3/despliegue/` (sin secretos): capturas del navegador con candado TLS, salida de `/readyz`, salida de migraciones, captura del correo/SMS de recuperación con datos ficticios, y la versión desplegada. Con ellas se podrán actualizar las filas 46 y 47 de la [matriz](MATRIZ_CUMPLIMIENTO_RUBRICA.md).
