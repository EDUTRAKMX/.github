# EDUTRAK — Políticas de colaboración y Pull Requests

> Rúbrica, filas 27 y 28. Este documento separa **lo verificado en GitHub** (reportado por una revisión directa previa a esta etapa) de **lo propuesto** y de **lo que debe comprobarse manualmente**. No se modificaron reglas remotas.

## 1. Flujo de trabajo (GitHub Flow)

| Repositorio | Rama principal | Rama de trabajo de la Unidad 3 |
|---|---|---|
| [EDUTRAK_BACKEND](https://github.com/EDUTRAKMX/EDUTRAK_BACKEND) | `master` | `feat/unit3-final-delivery` |
| [EDUTRAK_FRONTEND](https://github.com/EDUTRAKMX/EDUTRAK_FRONTEND) | `master` | `feat/unit3-final-delivery` |
| [.github](https://github.com/EDUTRAKMX/.github) (organización) | `main` | `docs/unit3-final-delivery` |

1. Se crea una rama corta desde la rama principal actualizada: `feat/<tema>`, `fix/<tema>`, `docs/<tema>`, `chore/<tema>`, `ci/<tema>`.
2. Se hacen commits pequeños con **Conventional Commits** en inglés: `tipo(scope): descripción en imperativo`. Tipos: `feat`, `fix`, `docs`, `test`, `refactor`, `chore`, `ci`. Scopes del backend: `identity`, `academic`, `attendance`, `grades`, `justifications`, `tutoring`, `analytics`, `audit`, `database`, `ci`, `docs`.
3. Se abre un Pull Request hacia la rama principal con la plantilla del repositorio.
4. Revisión por **otro integrante** (no el autor), conversaciones resueltas y checks en verde.
5. **Squash and merge** (historial lineal). La rama se elimina tras la integración.
6. La rama se mantiene al día con `git fetch` + `git rebase origin/<principal>` o `git merge`, según acuerde el autor, sin reescribir historial ya compartido.

## 2. Plantillas de Pull Request

Cada repositorio incluye `.github/pull_request_template.md` (agregadas en la rama de la Unidad 3; se activan cuando se integran en la rama principal):

| Repositorio | Archivo |
|---|---|
| Backend | `.github/pull_request_template.md` |
| Frontend | `.github/pull_request_template.md` |
| Organización | `.github/pull_request_template.md` |

Secciones: resumen, tipo de cambio, motivación y requisitos (ticket Jira solo si existe), impacto en API, base de datos y seguridad, pruebas ejecutadas y omitidas, capturas, compatibilidad, riesgos, rollback y checklist de revisión.

## 3. Reglas de protección

### 3.1 Verificadas en una revisión directa de GitHub (previa a esta etapa)

| Regla | Backend (`master`) | Frontend (`master`) |
|---|---|---|
| Una aprobación obligatoria | Sí | Sí |
| Squash merge obligatorio | Sí | Sí |
| Bloqueo de force push | Sí | Sí |
| Historial lineal | Sí | Sí |
| Resolución obligatoria de conversaciones | Sí | Sí |
| Check de CI obligatorio | Sí (CI del backend) | **No hay checks obligatorios** |

Evidencias: reglas [backend](https://github.com/EDUTRAKMX/EDUTRAK_BACKEND/rules/26305178) y [frontend](https://github.com/EDUTRAKMX/EDUTRAK_FRONTEND/rules/26305234); PR integrados con aprobación: backend [#21](https://github.com/EDUTRAKMX/EDUTRAK_BACKEND/pull/21), frontend [#9](https://github.com/EDUTRAKMX/EDUTRAK_FRONTEND/pull/9). Ejecución exitosa del CI del backend (anterior a esta etapa): [run 46763295051](https://github.com/EDUTRAKMX/EDUTRAK_BACKEND/actions/runs/46763295051).

### 3.2 Pendiente de comprobar o activar manualmente

- **Repositorio de la organización (`.github`, rama `main`):** su configuración no fue verificada en esta etapa; debe revisarse en *Settings → Rules*.
- **Frontend:** el workflow `frontend-ci.yml` se agrega en esta entrega, pero **no se ha ejecutado en GitHub**. Después de su primera ejecución exitosa en un PR hacia `master`: *Settings → Rules → Rulesets →* regla de `master` → *Require status checks to pass* → *Add checks* → seleccionar los jobs del workflow `frontend-ci` (aparecen solo tras haberse ejecutado al menos una vez) → guardar.
- **Backend:** tras integrar esta entrega, confirmar que el check obligatorio sigue apuntando al job de `backend-ci.yml`.

## 4. Resolución de conflictos

1. Actualizar la rama local desde la principal.
2. Resolver conflictos conservando los cambios de otros integrantes; en migraciones, **nunca** editar una migración ya aplicada: se agrega una nueva.
3. Volver a ejecutar las pruebas dirigidas y subir el resultado; anotarlo en la sección *Tests* del PR.
4. Documentar en el PR qué archivos tuvieron conflicto y cómo se resolvieron. (Esta etapa no tuvo conflictos de integración registrados.)

## 5. Tratamiento de secretos

- Nunca se versionan contraseñas, claves JWT, `DATA_ENCRYPTION_KEY`, credenciales SMTP/Twilio, llaves SSH ni certificados privados.
- `.env.example` solo contiene valores de ejemplo explícitamente inválidos para producción; el backend se niega a arrancar en producción con claves de ejemplo.
- Los datos de prueba son ficticios. Las capturas no muestran secretos TOTP, códigos de respaldo, cookies ni tokens.
- Si un secreto se publica por error: rotarlo de inmediato; reescribir historial no basta.

## 6. Ejemplos reales

| Ejemplo | Enlace | Observación |
|---|---|---|
| PR de backend integrado con aprobación | [#21](https://github.com/EDUTRAKMX/EDUTRAK_BACKEND/pull/21) | Fusionado y aprobado (revisión previa). |
| PR de frontend integrado con aprobación | [#9](https://github.com/EDUTRAKMX/EDUTRAK_FRONTEND/pull/9) | Fusionado y aprobado (revisión previa). |
| Corrección de infraestructura | PR #20 | Aporte de otro integrante; se preservó y no se modificó en esta etapa. |

Los PR de la Unidad 3 aún no existen; sus títulos propuestos se entregan en el informe final y sus enlaces se agregarán cuando se abran.

## 7. Responsables

| Integrante | Rol en el flujo |
|---|---|
| Jaret Eduardo González Carrasco | Líder, backend y seguridad; autor de los PR de esta entrega. |
| Juan Pablo Juárez González | Integración técnica; despliegue e infraestructura. |
| Daniela Cabello González | Frontend, UX/UI. |
| Ernesto Herrera Martínez | Datos, calidad y pruebas. |

La asignación proviene de la [Unidad 1](UNIDAD_1.md). La revisión efectiva de cada PR se registra en GitHub, no en este documento.
