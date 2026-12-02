# EDUTRAK — Manual de usuario

> Rúbrica, fila 48. Escrito para personas que no conocen Go, Angular ni PostgreSQL. Todas las capturas son reales, tomadas de la aplicación local con **datos ficticios**. Por seguridad **no se publican** capturas con secretos TOTP, códigos QR de activación ni códigos de respaldo: esos pasos se describen con texto.

## 1. Requisitos
- Navegador actual (Chrome, Edge, Firefox o Safari) con JavaScript y cookies habilitados.
- Escritorio o móvil. Para escanear el QR de asistencia, el teléfono debe permitir el **acceso a la cámara** y estar en la **red institucional autorizada**.
- Una aplicación de autenticación (Google Authenticator, Microsoft Authenticator, Authy u otra compatible con TOTP) si activarás la verificación en dos pasos.

## 2. Cuentas ficticias de prueba (solo entorno de demostración)
Contraseña común de la demostración local: `demo-passphrase-2026`. **No existe en producción.**

| Rol | Matrícula/número | Cuenta de ejemplo |
|---|---|---|
| Director | 90000001 | Director demo |
| Tutor | 91000001 | Tutor 1 |
| Profesor | 92000001 | Profesor 1 |
| Alumno | 93000001 | Ana |

## 3. Acceso y seguridad

### 3.1 Iniciar sesión
Escribe tu número institucional (8 dígitos) y tu contraseña.

![Pantalla de inicio de sesión](assets/unidad3/manual/01-login.png)

Si los datos son incorrectos verás un mensaje genérico (no indica cuál dato falló). Tras varios intentos fallidos el acceso se bloquea unos minutos.

![Mensaje de error al iniciar sesión](assets/unidad3/manual/02-login-error.png)

### 3.2 Contraseña temporal
Si un administrador restableció tu cuenta, entrarás con una contraseña temporal: el sistema te obliga a cambiarla antes de usar cualquier otra pantalla.

### 3.3 Verificación en dos pasos (MFA)
Ve a **Cuenta → Seguridad**.

![Pantalla de seguridad de la cuenta](assets/unidad3/manual/60-seguridad.png)

1. Pulsa **Activar verificación en dos pasos** e ingresa tu contraseña.
2. Abre tu aplicación de autenticación, elige «Agregar cuenta» y **escanea el código QR** (o escribe la clave manual que aparece debajo). *El QR y la clave son secretos: no los compartas ni los captures.*
3. Escribe el código de 6 dígitos que muestra la aplicación y pulsa **Activar**.
4. El sistema muestra **códigos de respaldo** (se ven una sola vez). Guárdalos en un lugar seguro, marca la casilla de confirmación y pulsa **Listo**.

Al activar MFA se cierran tus demás sesiones. A partir de entonces, después de la contraseña se te pedirá el código:

![Segundo paso del inicio de sesión](assets/unidad3/manual/03-login-segundo-paso.png)

Si no tienes tu teléfono, usa la opción de **código de respaldo** (cada uno funciona una sola vez). Para desactivar MFA, pulsa **Desactivar** e ingresa tu contraseña y un código vigente o de respaldo. Si tu rol exige la verificación en dos pasos, el sistema no permite desactivarla.

![Verificación en dos pasos activada](assets/unidad3/manual/66-mfa-activada.png)

### 3.4 Dispositivos y sesiones
En **Dispositivos y sesiones** ves cada sesión abierta (navegador, red aproximada, inicio y última actividad). Tu sesión actual aparece como «Este dispositivo».

![Lista de dispositivos](assets/unidad3/manual/61-seguridad-dispositivos.png)

Para cerrar una sesión que no reconoces pulsa **Cerrar sesión** y confirma; **Cerrar todas las demás sesiones** cierra todas excepto la actual.

![Confirmación para cerrar una sesión remota](assets/unidad3/manual/62-cerrar-sesion-remota.png)

### 3.5 Recuperar la contraseña
En la pantalla de inicio de sesión pulsa **¿Olvidaste tu contraseña?**.

1. Escribe tu número institucional y elige cómo recibir el código (correo institucional; SMS o llamada si registraste un teléfono verificado).

![Recuperación: identificarse](assets/unidad3/manual/70-recuperar-identificar.png)

2. Escribe el código de 8 dígitos recibido (vence en pocos minutos y sirve una sola vez).

![Recuperación: código](assets/unidad3/manual/71-recuperar-codigo.png)

3. Define tu nueva contraseña.

![Recuperación: nueva contraseña](assets/unidad3/manual/72-recuperar-nueva-contrasena.png)

Al terminar se cierran todas tus sesiones y deberás iniciar de nuevo; tu verificación en dos pasos se conserva. Por seguridad, el sistema responde igual aunque el número no exista. **Limitación actual:** la entrega real de correo, SMS y llamadas depende de proveedores aún no configurados en producción.

### 3.6 Cerrar sesión
Usa el menú de tu nombre (arriba a la derecha) → **Cerrar sesión**. Se cerrará también en tus otras pestañas.

## 4. Alumno
- **Inicio:** resumen de tu día y alertas.
- **Horario:** tus clases.
- **Calificaciones:** una nota por unidad; «sin calificar» no es lo mismo que 0.
- **Asistencia:** tus registros y retardos.
- **Registrar asistencia (QR):** cuando el profesor abre la sesión, abre el diálogo «Registrar asistencia», permite la cámara y apunta al QR del aula. Si la cámara no está disponible puedes escribir el contenido del código a mano.
- **Justificantes:** solicita sobre una falta propia, escribe el motivo y adjunta evidencia (PDF, JPG o PNG, hasta 10 MB, máximo 5). Consulta el estado: pendiente del tutor → pendiente del profesor → justificado o rechazado.

![Inicio del alumno](assets/unidad3/manual/10-alumno-inicio.png)
![Horario](assets/unidad3/manual/11-alumno-horario.png)
![Calificaciones](assets/unidad3/manual/12-alumno-calificaciones.png)
![Asistencia](assets/unidad3/manual/13-alumno-asistencia.png)
![Justificantes](assets/unidad3/manual/14-alumno-justificantes.png)

Vista móvil: ![Inicio móvil](assets/unidad3/manual/50-movil-alumno-inicio.png) ![Seguridad móvil](assets/unidad3/manual/51-movil-seguridad.png)

## 5. Profesor
- **Inicio** y **Grupos:** tus asignaciones.
- **Horario.**
- **Asistencia:** inicia una sesión (se genera un QR que se renueva solo), el alumno lo escanea; puedes marcar presente/retardo/falta **manualmente** y **finalizar la sesión**, lo que registra falta a quien no tenga registro.
- **Calificaciones:** captura por unidad (0–100, hasta dos decimales); las correcciones quedan auditadas.
- **Justificantes:** decisión final después de que el tutor aprobó; rechazar exige comentario.

![Inicio del profesor](assets/unidad3/manual/20-profesor-inicio.png)
![Grupos](assets/unidad3/manual/21-profesor-grupos.png)
![Asistencia](assets/unidad3/manual/22-profesor-asistencia.png)
![Calificaciones](assets/unidad3/manual/23-profesor-calificaciones.png)
![Justificantes](assets/unidad3/manual/24-profesor-justificantes.png)

## 6. Tutor
- **Inicio**, **Alumnos** (información académica de los grupos que tutorizas), **Seguimientos** (notas con fecha; no se editan ni se borran), **Justificantes** (primera decisión), **Alertas** y estadísticas.

![Inicio del tutor](assets/unidad3/manual/30-tutor-inicio.png)
![Alumnos](assets/unidad3/manual/31-tutor-estudiantes.png)
![Seguimientos](assets/unidad3/manual/32-tutor-seguimientos.png)
![Alertas](assets/unidad3/manual/33-tutor-alertas.png)
![Justificantes](assets/unidad3/manual/34-tutor-justificantes.png)

## 7. Director
- **Inicio**, **Periodos** (borrador → activo → cerrado), **Grupos** (tutor, inscripciones, asignaciones, horarios, profesores y materias), **Analytics** y **Alertas** (consulta; el recálculo lo ejecuta el tutor). El Director consulta información académica, pero no captura calificaciones, asistencia ni seguimientos.

![Inicio del director](assets/unidad3/manual/40-director-inicio.png)
![Periodos](assets/unidad3/manual/41-director-periodos.png)
![Grupos](assets/unidad3/manual/42-director-grupos.png)
![Analytics](assets/unidad3/manual/43-director-analytics.png)
![Alertas](assets/unidad3/manual/44-director-alertas.png)

## 8. Mensajes habituales y solución de problemas
| Situación | Qué hacer |
|---|---|
| «Credenciales incorrectas» | Revisa matrícula y contraseña; si olvidaste la contraseña usa la recuperación. |
| «Demasiados intentos» | Espera el tiempo indicado e inténtalo de nuevo. |
| El código MFA no es aceptado | Comprueba que la hora de tu teléfono sea automática; usa el siguiente código; o un código de respaldo. |
| Perdí el teléfono y los códigos de respaldo | Pide a un administrador restablecer tu MFA. |
| «Se requiere configurar la verificación en dos pasos» | Tu rol la exige: configúrala en **Seguridad**. |
| El escaneo QR dice «red no autorizada» | Conéctate al Wi-Fi institucional. |
| La cámara no abre | Permite la cámara para el sitio en la configuración del navegador o usa la entrada manual. |
| No llega el código de recuperación | Revisa spam; solicita uno nuevo (hay un límite por hora). |

## 9. Limitaciones actuales
- El modo de demostración no incluye MFA, sesiones ni recuperación reales.
- NFC está previsto pero no implementado.
- El envío real de correo/SMS/llamadas y el despliegue público dependen de configuración externa pendiente.
- Capturas ausentes a propósito: activación (QR y clave), códigos de respaldo y desactivación con código.
