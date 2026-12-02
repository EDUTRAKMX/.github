# EDUTRAK — Patrones de diseño aplicados

> Documento de la Unidad 3 (rúbrica, fila 29). Todas las ubicaciones corresponden a código existente en los repositorios [backend](https://github.com/EDUTRAKMX/EDUTRAK_BACKEND) y [frontend](https://github.com/EDUTRAKMX/EDUTRAK_FRONTEND). Las rutas se expresan relativas a cada repositorio; los cambios de la Unidad 3 están en las ramas `feat/unit3-final-delivery` hasta su integración.

## 1. Patrones propuestos en la Unidad 1 y su estado real

[Unidad 1](UNIDAD_1.md) propuso Strategy, Repository, State y Observer. Esta tabla distingue lo implementado de lo no implementado.

| Patrón (Unidad 1) | Estado | Dónde |
|---|---|---|
| **Repository** | Implementado | §3 |
| **Strategy** | Implementado (como puerto con varias implementaciones intercambiables) | §4 |
| **State** | Implementado de forma tabular (máquina de estados) | §5 |
| **Observer / eventos de dominio** | **No implementado.** No existe un bus ni suscriptores de eventos de dominio en Go. La auditoría (`internal/audit`) es un registro escrito dentro de la misma transacción, no un Observer. En Angular, `BroadcastChannel` y los *signals* son mecanismos del navegador/framework; no se presentan como Observer propio del dominio. | — |

Patrones adicionales con aplicación real: **Adapter / puertos y adaptadores** (§2), **Dependency Injection** (§6) y **Interceptor / Chain of Responsibility** del frontend (§7). No se agregaron abstracciones para aumentar la cantidad de patrones.

## 2. Puertos y adaptadores (arquitectura hexagonal) y Adapter

- **Definición.** Aísla la lógica de negocio mediante interfaces (puertos) que implementan los adaptadores (PostgreSQL, SMTP, Twilio, sistema de archivos, HTTP).
- **Problema.** El dominio no debe conocer SQL, HTTP, JWT ni proveedores externos; así se prueba con dobles y se cambia de proveedor sin tocar reglas.
- **Ubicación.**
  - Puertos: `internal/<módulo>/ports/` (p. ej. `internal/identity/ports/ports.go`: `UserRepository`, `SessionRepository`, `MFARepository`, `CodeSender`, `LoginLimiter`).
  - Adaptadores: `internal/<módulo>/adapters/{postgres,http,security,delivery,ratelimit}`.
  - Composición: `internal/app/app.go` (*composition root*).
  - Frontend: puertos como `InjectionToken` (`src/app/core/auth/auth.api.ts` → `AUTH_API`; `src/app/core/security/security.api.ts` → `SECURITY_API`) con adaptadores `src/app/core/http/http-*.api.ts` y de demostración.
- **Participantes.** Cliente (casos de uso), puerto, adaptadores concretos, *composition root*.
- **Beneficios.** Pruebas unitarias con *fakes*; el proveedor de SMS/correo se sustituye por configuración; el modo demo del frontend no toca la API.
- **Limitaciones.** Más ficheros y capas; hay que mantener contratos de puertos.

```mermaid
flowchart LR
  HTTP[adapters/http] --> APP[application]
  APP --> DOM[domain]
  APP --> P{{ports}}
  P --- PG[adapters/postgres]
  P --- DEL[adapters/delivery<br/>SMTP · Twilio · Console]
  P --- SEC[adapters/security<br/>Argon2 · AES-GCM · JWT]
```

## 3. Repository

- **Definición.** Una colección abstracta de entidades con operaciones de lectura/escritura que oculta el almacenamiento.
- **Problema.** Evitar que casos de uso dependan de SQL/pgx.
- **Justificación.** Cada módulo expone repositorios en sus puertos; las transacciones se unen mediante `database.DB.WithinTx` y `db.Q(ctx)` sin que la aplicación conozca `pgx`.
- **Ubicación.**
  - Backend: `internal/identity/ports/ports.go` (`UserRepository` l. 15, `SessionRepository` l. 38, `MFARepository` l. 114); implementaciones en `internal/identity/adapters/postgres/` (p. ej. `mfa.go`, `repositories.go`); unión a transacciones en `internal/platform/database/database.go` (`Q` l. 52, `WithinTx` l. 61).
  - Frontend: `src/app/core/data/*.repository.ts` (interfaces con `InjectionToken`, p. ej. `JUSTIFICATION_REPOSITORY`) y sus implementaciones HTTP en `src/app/core/http/repositories/*.http.ts`.
- **Ejemplo real (backend).**

```go
// internal/identity/adapters/postgres/mfa.go
type MFARepository struct{ db *database.DB }
func (r *MFARepository) Get(ctx context.Context, userID uuid.UUID) (*domain.MFA, error) { ... }
```

- **Beneficios.** Pruebas de aplicación sin base de datos; consultas concentradas en un solo lugar.
- **Limitaciones.** Los repositorios de lectura multi-módulo (Tutoring/Analytics) son adaptadores de solo lectura propios, no un repositorio genérico.

## 4. Strategy (envío de códigos de recuperación)

- **Definición.** Familia de algoritmos intercambiables detrás de una misma interfaz.
- **Problema.** La rúbrica exige recuperación por correo, SMS y llamada; cada canal usa un proveedor distinto.
- **Ubicación.** Interfaz `CodeSender` en `internal/identity/ports/ports.go` (l. 181); estrategias `SMTPSender` (`adapters/delivery/smtp.go`), `TwilioSMS` y `TwilioVoice` (`adapters/delivery/twilio.go`) y `ConsoleSender` (`adapters/delivery/console.go`, solo desarrollo). Selección por método en `recoverySenders` (`internal/app/app.go` l. 108), que devuelve `map[RecoveryMethod]CodeSender`; el caso de uso hace `s.Senders[method]` (`internal/identity/application/recovery.go`).
- **Participantes.** Contexto (`Service`), estrategia (`CodeSender`), estrategias concretas, selector por configuración.
- **Ejemplo.**

```go
sender := s.Senders[method]   // email | sms | call
```

- **Beneficios.** Un canal sin configurar simplemente no se ofrece; las pruebas usan un doble.
- **Limitaciones.** La estrategia se elige por configuración al arrancar, no dinámicamente. Los proveedores reales no han sido verificados (ver [Plan de pruebas](PLAN_DE_PRUEBAS.md)).

```mermaid
classDiagram
  class CodeSender{<<interface>> +SendCode(ctx,to,code,purpose)}
  CodeSender <|.. SMTPSender
  CodeSender <|.. TwilioSMS
  CodeSender <|.. TwilioVoice
  CodeSender <|.. ConsoleSender
  Service --> CodeSender : Senders[method]
```

## 5. State (máquina de estados de justificantes)

- **Definición.** El comportamiento depende del estado actual; las transiciones válidas se definen explícitamente.
- **Ubicación.** `internal/justifications/domain/domain.go`: tabla `transitions` (l. 106), `Status.Next` (l. 118), `Status.Terminal` (l. 74), `AwaitedStage`.
- **Implementación.** Tabular en lugar de una jerarquía de clases (idiomático en Go): `PENDING_TUTOR → PENDING_TEACHER → JUSTIFIED | TEACHER_REJECTED`, `PENDING_TUTOR → TUTOR_REJECTED`; los terminales son inmutables y cada etapa decide una sola vez (también por restricciones UNIQUE y *trigger* en la migración 0010).
- **Ejemplo.**

```go
func (s Status) Next(stage Stage, d Decision) (Status, error) {
	if s.Terminal() { return "", ErrFinalized }
	t, ok := transitions[s]
	if !ok || t.stage != stage { return "", ErrWrongStage }
	...
}
```

- **Beneficios.** Reglas Tutor→Profesor en un solo sitio, con pruebas (`domain_test.go`).
- **Limitaciones.** No hay estados con comportamiento propio; es un patrón tabular.

## 6. Dependency Injection y composition root

- **Ubicación.** Backend: `app.NewIdentityService` (`internal/app/app.go` l. 55) construye `idapp.Service` con `Deps` (`internal/identity/application/service.go` l. 19). Frontend: proveedores en `src/app/core/auth/provide-auth.ts` y selección demo/HTTP en `src/app/core/data/provide-data-sources.ts` (`source()` l. 41, según `environment.dataSource`).
- **Beneficio.** Las pantallas dependen de tokens, nunca de implementaciones concretas; en producción el modo demo no se incluye.

## 7. Interceptor y guards (Chain of Responsibility)

- **Ubicación.** `src/app/core/http/api.interceptor.ts` (`apiInterceptor`): añade credenciales y cabecera de cliente, renueva la sesión una sola vez ante 401 y redirige a `/seguridad` ante 403 `mfa_setup_required`. Guards en `src/app/core/auth/auth.guards.ts` (`authGuard`, `roleGuard`, `passwordChangeGuard`, `securityRedirectGuard`). En el backend, la cadena de *middleware* de `app.NewHTTPHandler` (`Base → SecurityHeaders → CORS → JSONFallback → Authenticate`).
- **Beneficio.** Cada eslabón tiene una responsabilidad; las rutas seguras se declaran sin repetir lógica.
- **Limitación.** El orden de los eslabones es crítico y está cubierto solo por pruebas de integración.
