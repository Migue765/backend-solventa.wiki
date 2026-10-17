# API BFF MOVIL

[Inicio](Home) · [Infraestructura](Infraestructura) · [Identidad](API-IDENTIDAD)

## Propósito y alcance

Fachada sin estado del canal móvil, separada de web por D-05 de la arquitectura v7.0. Delega el registro, login, renovación y revocación a Identidad y valida access tokens del canal `movil`.

El caso de negocio prevé siniestros con cámara, biometría, notificaciones push, geolocalización y billetera offline. **Estas capacidades no tienen endpoints implementados en este BFF en el corte documentado. Tampoco hay rutas móviles de cotización.**

**Referencia:** [`services/bff-movil`, `f119ee3`](https://github.com/Migue765/backend-solventa/tree/f119ee3db8a5813d93ddcfab8eabfcaa4147ef25/services/bff-movil). [OpenAPI](https://github.com/Migue765/backend-solventa/blob/f119ee3db8a5813d93ddcfab8eabfcaa4147ef25/contracts/openapi/bff-movil-v1.yaml).

## Convenciones

| Elemento | Contrato |
|---|---|
| Base | `BASE_PUBLICA`; prefijo de negocio `/movil/v1` |
| Cuerpos | JSON; se rechazan campos desconocidos |
| Auth | Bearer JWT en GET/DELETE de sesión actual; exige `client_id=movil`, RS256, emisor, audiencia y vencimiento válidos |
| Registro/login/renovación | Públicos; renovar no requiere access token vigente |
| Correlación | `X-Correlation-ID` UUID; se genera si falta/no es válido y se propaga a Identidad |
| Sesiones | Sin BD, Redis, cookies ni sesión de servidor en el BFF |
| Caché | `Cache-Control: no-store` en operaciones de usuario/sesión y errores |
| Idempotencia | Estas rutas no reciben `Idempotency-Key`; la rotación del refresh es de un solo uso |

El Gateway aplica validación JWT a las rutas protegidas y el BFF la repite con validación del canal. Un token `web` no sirve como token `movil`.

### Modelos

| Modelo | Campos |
|---|---|
| `Usuario` | `id`: UUID; `nombre`, `correo`: strings; `rol`: `cliente` |
| `SesionMovil` | `usuario`: Usuario; `tokenType`: `Bearer`; `accessToken`, `refreshToken`: strings; `expiraEn`, `refreshExpiraEn`: timestamps UTC |
| `SesionActual` | `usuario`: Usuario; `expiraEn`: timestamp UTC |

Access token de 1 hora y refresh de 30 días por defecto; los TTL son configurables en Identidad.

### Errores

`Content-Type: application/problem+json`; campos `type`, `title`, `status`, `detail`, `code`, `correlationId`:

```json
{
  "type":"https://api.solventa.co/problems/sesion_invalida",
  "title":"Sesión no válida",
  "status":401,
  "detail":"Inicia sesión nuevamente.",
  "code":"sesion_invalida",
  "correlationId":"00000000-0000-4000-8000-000000000001"
}
```

| Estado | Motivo / código |
|---|---|
| 400 | `solicitud_invalida` por cuerpo o campos inválidos |
| 401 | `credenciales_invalidas`, `refresh_invalido` o `sesion_invalida`, según operación |
| 409 | `correo_ya_registrado` |
| 429 | `demasiados_intentos`, conserva `Retry-After` de Identidad |
| 503 | `servicio_no_disponible` por Identidad/JWKS; incluye `Retry-After: 5` |

Los 401 de sesión incluyen `WWW-Authenticate: Bearer`. La URI de problema no es un dominio de ambiente confirmado. Los errores del Gateway pueden tener un formato diferente.

## Operaciones

### POST /movil/v1/usuarios

**Pública.** `Content-Type: application/json`; sin query ni Bearer. Body obligatorio:

```json
{"nombre":"Cliente de ejemplo","correo":"cliente@example.com","contrasena":"ClaveDemo2026!"}
```

`nombre`: 1–120 caracteres; `correo`: email válido hasta 254; `contrasena`: 8–128. **Respuesta:** 201 con `{"usuario":Usuario}`. No devuelve tokens ni inicia sesión. **Errores:** 400, 409, 429, 503.

```mermaid
sequenceDiagram
    actor App
    participant B as BFF Movil
    participant I as Identidad
    participant DB as Usuarios de Identidad
    App->>B: POST /movil/v1/usuarios
    B->>B: Validar JSON y campos
    B->>I: POST /v1/usuarios con correlacion
    I->>DB: Persistir usuario y hash de contrasena
    DB-->>I: Commit
    I-->>B: Usuario creado o error
    B-->>App: 201 usuario o problema normalizado
```

### POST /movil/v1/sesiones

**Pública.** Header JSON; sin query. Body obligatorio:

```json
{"correo":"cliente@example.com","contrasena":"ClaveDemo2026!"}
```

`correo`: email válido; `contrasena`: 8–128 caracteres. **Respuesta 200:**

```json
{
  "usuario":{"id":"8f1c2a4e-1111-4c1e-9b1a-000000000001","nombre":"Cliente de ejemplo","correo":"cliente@example.com","rol":"cliente"},
  "tokenType":"Bearer",
  "accessToken":"<JWT-movil>",
  "refreshToken":"<refresh-movil>",
  "expiraEn":"2026-10-17T16:00:00Z",
  "refreshExpiraEn":"2026-11-16T15:00:00Z"
}
```

Timestamps ilustrativos: se calculan con el reloj del BFF y los TTL recibidos. **Errores:** 400, 401 `credenciales_invalidas`, 429, 503.

```mermaid
sequenceDiagram
    actor App
    participant B as BFF Movil
    participant I as Identidad
    App->>B: POST /movil/v1/sesiones
    B->>B: Validar credenciales del contrato
    B->>I: POST /oauth/token con grant password y client_id movil
    I->>I: Autenticar y emitir tokens del canal
    I-->>B: Tokens OAuth y usuario
    B->>B: Adaptar nombres y calcular vencimientos
    B-->>App: 200 con SesionMovil, no-store
```

### POST /movil/v1/sesiones/renovar

**Pública**, sin access token requerido. Header JSON; sin query. Body:

```json
{"refreshToken":"<refresh-movil-actual>"}
```

`refreshToken`: string obligatorio de 1–2048 caracteres en el BFF; Identidad limita a 512. **Respuesta:** 200 con `SesionMovil` y nuevo par de tokens. **Errores:** 400, 401 `refresh_invalido`, 503.

La renovación debe serializarse. Reusar un refresh ya rotado revoca su familia; si no puede recuperarse la sesión, se requiere login. La vigencia de 30 días del refresh es deslizante por defecto.

```mermaid
sequenceDiagram
    actor App
    participant B as BFF Movil
    participant I as Identidad
    participant DB as Refresh tokens
    App->>B: POST /movil/v1/sesiones/renovar
    B->>I: POST /oauth/token con refresh y client_id movil
    I->>DB: Rotacion condicional atomica
    alt Rotacion valida
        DB-->>I: Nuevo refresh persistido
        I-->>B: Nuevo access y refresh
        B-->>App: 200 SesionMovil
        Note over App,B: Sustituir ambos tokens de forma atomica
    else Token invalido o reutilizado
        I-->>B: 401 refresh_invalido
        B-->>App: 401, solicitar login
    end
```

### GET /movil/v1/sesiones/actual

**Protegida**, JWT de canal `movil`. Sin body ni query. **Respuesta:** 200 con `SesionActual`. **Errores:** 401 `sesion_invalida`, 503 ante fallo del JWKS.

Usuario y vencimiento provienen del JWT, sin consulta a BD. Una caída de Identidad al descargar claves es indisponibilidad, no una credencial inválida.

```mermaid
sequenceDiagram
    actor App
    participant B as BFF Movil
    participant V as Verificador JWT
    participant I as Identidad JWKS
    App->>B: GET /movil/v1/sesiones/actual con Bearer
    B->>V: Validar RS256, emisor, audiencia, exp y canal movil
    opt Clave no presente en cache
        V->>I: GET /.well-known/jwks.json
        I-->>V: Clave publica
    end
    V-->>B: Claims validos
    B-->>App: 200 usuario y expiraEn, no-store
```

### DELETE /movil/v1/sesiones/actual

**Protegida**, JWT de canal `movil`. Sin query. Body JSON opcional:

```json
{"refreshToken":"<refresh-movil-a-revocar>"}
```

`refreshToken`: opcional/null, máximo 2048 caracteres; Identidad admite hasta 512. **Respuesta:** 204 sin body. **Errores:** 400 por estructura inválida; 401 por access token inválido; 503 si falla una dependencia.

Solo revoca en Identidad si se envía refresh no vacío. El handler usa lectura silenciosa de JSON: body ausente o no interpretable se trata como vacío. La app debe eliminar sus tokens; no se invalidan inmediatamente los JWT de acceso emitidos.

```mermaid
sequenceDiagram
    actor App
    participant B as BFF Movil
    participant I as Identidad
    App->>B: DELETE /movil/v1/sesiones/actual con Bearer
    B->>B: Validar JWT movil y body opcional
    opt Hay refreshToken no vacio
        B->>I: POST /oauth/revoke con refresh_token
        I->>I: Revocar familia
        I-->>B: 204
    end
    B-->>App: 204 sin cuerpo
    Note over App,B: Eliminar tokens del almacen local
```

### GET /ping

**Acceso directo al servicio**, sin Bearer, body ni query. **Respuesta 200:**

```json
{"status":"ok","service":"bff-movil"}
```

Es una probe de proceso, no de Identidad/JWKS. No existe `/movil/ping` en el BFF y el `/ping` público del Gateway no se dirige aquí por defecto.

```mermaid
sequenceDiagram
    participant P as Probe Kubernetes
    participant B as BFF Movil
    P->>B: GET /ping directamente al pod
    B-->>P: 200 con service bff-movil
```

## Almacenamiento en el dispositivo

La guía del canal propone Keychain/Keystore para los tokens. El BFF no implementa biometría por emitir JWT ni almacena sesiones. El cliente reemplaza access y refresh al renovar, evita renovaciones concurrentes y limpia el almacenamiento al cerrar sesión.

## Fuentes de contrato

- [Handlers y esquemas](https://github.com/Migue765/backend-solventa/tree/f119ee3db8a5813d93ddcfab8eabfcaa4147ef25/services/bff-movil/src/bff_movil/api).
- [Adaptador de Identidad y validación JWT](https://github.com/Migue765/backend-solventa/tree/f119ee3db8a5813d93ddcfab8eabfcaa4147ef25/services/bff-movil/src/bff_movil/infrastructure).
- [Pruebas de integración del canal](https://github.com/Migue765/backend-solventa/tree/f119ee3db8a5813d93ddcfab8eabfcaa4147ef25/services/bff-movil/tests/integration).
