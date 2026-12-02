<div align="center">

# 🎓 EDUTRAK

### Plataforma web de seguimiento académico y acompañamiento tutorial

**Universidad Tecnológica de Torreón · Ingeniería en Desarrollo y Gestión de Software**  
**Proyecto académico · Desarrollo Web Profesional · Entrega final (Unidad 3)**

[![Frontend](https://img.shields.io/badge/Frontend-Angular%2022-DD0031?logo=angular&logoColor=white)](https://github.com/EDUTRAKMX/EDUTRAK_FRONTEND)
[![Backend](https://img.shields.io/badge/Backend-Go-00ADD8?logo=go&logoColor=white)](https://github.com/EDUTRAKMX/EDUTRAK_BACKEND)
![Base de datos](https://img.shields.io/badge/Base%20de%20datos-PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Estado](https://img.shields.io/badge/Estado-Versi%C3%B3n%20candidata%20%C2%B7%20sin%20despliegue%20verificado-orange)

**[Prototipos en Figma](https://www.figma.com/design/6XQ9NdLBIaU6ncl1KT32LF/EDUTRAK?node-id=0-1)** · **[Frontend](https://github.com/EDUTRAKMX/EDUTRAK_FRONTEND)** · **[Backend](https://github.com/EDUTRAKMX/EDUTRAK_BACKEND)** · **[Unidad 3](../docs/UNIDAD_3.md)** · **[Matriz de la rúbrica](../docs/MATRIZ_CUMPLIMIENTO_RUBRICA.md)**

</div>

> **Estado del proyecto.** EDUTRAK es un proyecto académico con backend (Go + PostgreSQL) y frontend (Angular) **implementados e integrados y probados en entorno local**. **No hay evidencia de despliegue público** ni de validación con proveedores reales de correo/SMS/llamadas; esos puntos se indican como pendientes. No es una plataforma oficial de la UTT. Los cambios de la Unidad 3 están en ramas de trabajo a la espera de revisión (ver [estado de entrega](#estado-de-entrega)).

## 1. ¿Qué es EDUTRAK?

**EDUTRAK** es una plataforma web orientada a centralizar información de **asistencia, retardos, faltas, calificaciones, justificantes y seguimiento tutorial**. Busca proporcionar trazabilidad a los procesos académicos, simplificar el registro de asistencia y facilitar que docentes, tutores y alumnos consulten información relevante según su rol.

El sistema opera mediante **QR dinámico** como mecanismo principal del pase de lista y **registro manual** como alternativa; el **NFC** está previsto en el modelo de datos pero **no está implementado**. Sus indicadores apoyan la toma de decisiones humanas; no emiten diagnósticos personales ni determinaciones automáticas de reprobación.

## 2. Problema identificado

En el contexto académico, la información sobre asistencia y desempeño puede quedar distribuida entre profesores y procesos administrativos. Esto genera dificultades para:

- Consultar un historial consistente de faltas, retardos y calificaciones.
- Identificar oportunamente patrones de inasistencia o cambios de rendimiento.
- Reducir el tiempo de pase de lista sin sacrificar controles contra registros fraudulentos.
- Dar seguimiento verificable a solicitudes de justificación y acciones tutoriales.
- Proteger los expedientes académicos mediante permisos y trazabilidad.

**EDUTRAK propone un punto de consulta y operación común**, evitando que la falta de información consolidada impida el acompañamiento oportuno.

## 3. Objetivo general

Desarrollar una plataforma web de seguimiento académico y acompañamiento tutorial que centralice las calificaciones y la asistencia; permita capturar asistencia por QR dinámico, NFC opcional y alternativa manual con validación de red; gestione solicitudes de justificación con evidencia; y ofrezca indicadores explicables para el seguimiento académico.

### Objetivos específicos

1. Digitalizar sesiones de asistencia con verificación de identidad, grupo y condiciones de registro.
2. Ofrecer al alumno consulta de materias, horarios, calificaciones, faltas y retardos.
3. Gestionar justificaciones a través del flujo **Alumno → Tutor → Profesor**.
4. Proporcionar al Tutor seguimiento con observaciones, acuerdos, alertas e historial.
5. Aplicar acceso diferenciado por roles y registro de operaciones sensibles.
6. Construir una solución mantenible, separando la interfaz, el dominio y la persistencia.

## 4. Roles y responsabilidades funcionales

| Rol | Funciones previstas |
| --- | --- |
| **Administrador** | Soporte de cuentas institucionales y restablecimiento de contraseñas; sin acceso indiscriminado a expedientes. |
| **Director de Carrera** | Gestionar periodos, grupos, asignaciones de profesores, tutores, materias y horarios; consultar indicadores generales. |
| **Profesor** | Consultar grupos y materias, iniciar sesiones de asistencia, registrar QR/NFC/manual, capturar notas y resolver justificantes remitidos. |
| **Tutor** | Dar seguimiento a alumnos asignados, revisar asistencia y calificaciones, documentar acuerdos y revisar justificantes antes de remitirlos. |
| **Alumno** | Consultar su información, escanear QR desde su cuenta y solicitar justificantes con evidencia. |

## 5. Alcance del sistema

| Módulo | Alcance previsto |
| --- | --- |
| **Identidad y acceso** | Cuentas institucionales, autenticación, permisos, sesiones y contraseñas. |
| **Gestión académica** | Periodos, carreras, grupos, materias, inscripciones, asignaciones docentes y horarios. |
| **Asistencia** | Sesiones, QR dinámico, captura manual, NFC opcional, retardos y correcciones. |
| **Calificaciones** | Captura por unidad, consulta, promedios y clasificación por competencias. |
| **Justificantes** | Solicitud, evidencia privada, revisión del Tutor y decisión final del Profesor. |
| **Seguimiento tutorial** | Observaciones, acuerdos, acciones y registro de seguimiento. |
| **Analítica y alertas** | Indicadores verificables de asistencia y desempeño; alertas explicables. |
| **Auditoría** | Trazabilidad de cambios y operaciones sensibles. |

### Prioridades del MVP

Se priorizan **autenticación y roles, operación académica básica, asistencia QR/manual, portal del Alumno, calificaciones, justificantes y dashboard básico del Tutor**. El registro NFC y la analítica ampliada se contemplan como extensiones posteriores a la estabilización del flujo principal.

## 6. Reglas de negocio relevantes

| Regla | Definición del proyecto |
| --- | --- |
| Matrícula | Identificador institucional de **8 dígitos**. |
| Correo institucional | Formato `matricula@uttcampus.edu.mx`. |
| Notas | Valores decimales entre **0.00 y 100.00**, conservando el valor registrado. |
| Clasificación | **NA**: menor a 80; **SA**: 80 a menos de 90; **DE**: 90 a menos de 100; **AU**: exactamente 100. Sin redondear para clasificar. |
| Retardos | Umbral inicial de **15 minutos**, configurable por el Profesor. |
| Equivalencia | Estándar de **3 retardos = 1 falta**, configurable según las reglas de clase. |
| QR | El Profesor muestra un QR dinámico; el Alumno autenticado y correctamente inscrito registra su propio pase. |
| Red institucional | Validación adicional de red autorizada, con controles en el servidor; la IP por sí sola no prueba la presencia física. |
| Evidencias | PDF, JPG, JPEG y PNG de **hasta 10 MB por archivo**; acceso restringido por rol. |

## 7. Arquitectura y tecnologías

Dos repositorios independientes: **Angular 22** (feature-based, componentes standalone, signals) y **Go** (monolito modular con arquitectura hexagonal por módulo), sobre **PostgreSQL**. Despliegue propuesto en AWS: [arquitectura](../docs/infraestructura/ARQUITECTURA_AWS.md).

```mermaid
flowchart TD
    A[Usuario] --> B[Frontend Angular 22]
    B -->|HTTPS / JSON| C[Backend Go]
    C --> D[Identity: login, MFA, sesiones, recuperación]
    C --> E[Academic, Attendance, Grades, Justifications]
    C --> F[Tutoring, Analytics, Audit]
    D & E & F --> G[(PostgreSQL · 29 tablas)]
    D -.-> H[SMTP · Twilio]
```

### Base de datos
29 tablas tras la migración `0014` (14 migraciones forward-only). Diccionario base en la [Unidad 2](../docs/UNIDAD_2.md).

### Diseño responsive y prototipos
Diseño en [Figma](https://www.figma.com/design/6XQ9NdLBIaU6ncl1KT32LF/EDUTRAK?node-id=0-1) (Inter, primario `#029A7B`); la implementación se probó en 9 anchos de pantalla (etapa anterior) y en móvil de 390 px en esta etapa.

## 8. Funcionalidades implementadas

| Área | Estado | Detalle |
| --- | --- | --- |
| Autenticación | Implementado y probado localmente | Matrícula + contraseña, JWT corto, refresh rotativo en cookie `HttpOnly`. |
| **MFA** | Implementado y probado localmente | TOTP (Google Authenticator, etc.), 10 códigos de respaldo, secretos cifrados, política por rol. |
| **Multisesiones** | Implementado y probado localmente | Listado de dispositivos, cierre remoto y de todas las demás sesiones. |
| **Recuperación de contraseña** | Implementado; entrega real pendiente | Correo, SMS y llamada (la pregunta secreta es complemento); probados con adaptador de desarrollo y servidor falso de Twilio. |
| Gestión académica, asistencia QR/manual, calificaciones, justificantes, seguimientos, alertas | Implementado e integrado | Escenarios E2E reales (ver [casos](../docs/CASOS_DE_PRUEBA.md)). |
| NFC | **No implementado** | Previsto en el modelo. |
| Despliegue público | **No verificado** | Ver [checklist](../docs/CHECKLIST_VALIDACION_DESPLIEGUE.md). |

### Seguridad, MFA, multisesiones y recuperación
Resumen en la [Unidad 3](../docs/UNIDAD_3.md) (§13–17). Los secretos TOTP y teléfonos se cifran con AES-256-GCM, los códigos de un solo uso se guardan con HMAC, y la recuperación no revela si una cuenta existe.

### Limitaciones
Sin promedios/calificación final oficial, umbrales de alertas = propuestas técnicas, NFC sin implementar, modo demo sin MFA, entrega externa y despliegue sin validar.

## 9. Repositorios

| Repositorio | Responsabilidad | Documentación |
| --- | --- | --- |
| **[EDUTRAK_FRONTEND](https://github.com/EDUTRAKMX/EDUTRAK_FRONTEND)** | Interfaz Angular, navegación por rol, integración con la API. | `README.md` y `docs/` |
| **[EDUTRAK_BACKEND](https://github.com/EDUTRAKMX/EDUTRAK_BACKEND)** | API Go, reglas de negocio, PostgreSQL, seguridad y pruebas. | `README.md`, `api/openapi.yaml` |
| **[.github](https://github.com/EDUTRAKMX/.github)** | Documentación académica, evidencias y este perfil. | `docs/` |

**Instalación resumida:** PostgreSQL (Docker) → `go run ./cmd/migrate` → `go run ./cmd/seed demo` → `go run ./cmd/api` → `npm ci && npm run start:local` en el frontend. Detalle en cada README.

## 10. Pruebas y evidencias
Plan: [PLAN_DE_PRUEBAS](../docs/PLAN_DE_PRUEBAS.md) · Casos: [CASOS_DE_PRUEBA](../docs/CASOS_DE_PRUEBA.md) · Defectos: [REGISTRO_DE_DEFECTOS](../docs/REGISTRO_DE_DEFECTOS.md). Las cifras de cada etapa se reportan por separado y no se suman; las metas de cobertura son internas.

### GitHub Actions
- Backend: `backend-ci.yml` (ejecución previa exitosa: [run 46763295051](https://github.com/EDUTRAKMX/EDUTRAK_BACKEND/actions/runs/46763295051), anterior a la Unidad 3).
- Frontend: `frontend-ci.yml` agregado en la Unidad 3; **aún sin ejecución real**.

## 11. Colaboración, patrones y liberación
[Políticas de colaboración](../docs/POLITICAS_DE_COLABORACION.md) (GitHub Flow, Conventional Commits, PR con plantilla, squash merge) · [Patrones de diseño](../docs/PATRONES_DE_DISENO.md) · [Proceso de liberación](../docs/PROCESO_DE_LIBERACION.md) (versión candidata propuesta `v1.0.0-rc.1`; sin tags creados) · [Manual de usuario](../docs/MANUAL_DE_USUARIO.md).

## 12. Documentación académica

| Documento | Contenido |
| --- | --- |
| [Unidad 1](../docs/UNIDAD_1.md) | Análisis y diseño. |
| [Unidad 2](../docs/UNIDAD_2.md) | Prototipos, Git, diagramas y datos. |
| [Unidad 3](../docs/UNIDAD_3.md) | Entrega final. |
| [Matriz de cumplimiento](../docs/MATRIZ_CUMPLIMIENTO_RUBRICA.md) | Evidencia por criterio de la rúbrica (sin calificación). |
| [Infraestructura AWS](../docs/infraestructura/ARQUITECTURA_AWS.md) | Propuesta y preparación del despliegue. |

### Estado de entrega
- **Implementado y probado localmente:** backend, frontend, MFA, sesiones, recuperación (con dobles).
- **Preparación de infraestructura:** documentada; despliegue efectivo no verificado.
- **Validación externa pendiente:** SMTP/Twilio reales, ejecución de CI del frontend, teléfono físico para QR, HTTPS en producción.
- **No se publica:** información académica real, credenciales, tokens ni datos personales.

## 13. Equipo de trabajo

| Integrante | Responsabilidad principal acordada |
| --- | --- |
| **Jaret Eduardo González Carrasco** | Líder del proyecto, arquitectura, backend y seguridad. |
| **Juan Pablo Juárez González** | Integración técnica y módulo de asistencia QR/NFC. |
| **Daniela Cabello González** | Frontend, UX/UI y análisis de procesos. |
| **Ernesto Herrera Martínez** | Datos, analítica, calidad y pruebas. |

**Asesoría académica:** MCC. Jesús del Toro Robledo.  
**Programa:** Ingeniería en Desarrollo y Gestión de Software · Universidad Tecnológica de Torreón.

---

<div align="center">

**EDUTRAK — Seguimiento académico claro, trazable y orientado a las personas.**

*Proyecto académico; el estado de cada elemento se indica explícitamente en este documento.*

</div>
