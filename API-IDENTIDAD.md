# API IDENTIDAD

[Inicio](Home) · [Infraestructura](Infraestructura) · [BFF Web](API-BFF-WEB) · [BFF Móvil](API-BFF-MOVIL)

## Propósito y alcance

Servicio Flask propietario de usuarios, credenciales y emisión de tokens de Solventa. Los BFF le delegan registro, login, renovación y revocación; no guardan contraseñas ni emiten JWT.

Corresponde al contexto Identidad y Cliente, a D-02/D-05/D-12 de la arquitectura v7.0 y al onboarding de los canales descrito por el caso de negocio. **El alcance actual es autenticación y registro**, no KYC/AML externo, biometría ni gestión de consentimiento Open Finance.

**Referencia:** [`services/identidad`, `f119ee3`](https://github.com/Migue765/backend-solventa/tree/f119ee3db8a5813d93ddcfab8eabfcaa4147ef25/services/identidad). [OpenAPI disponible](https://github.com/Migue765/backend-solventa/blob/f119ee3db8a5813d93ddcfab8eabfcaa4147ef25/contracts/openapi/identidad-v1.yaml).

## Convenciones y exposición

| Elemento | Contrato |
|---|---|
| Base interna | `BASE_IDENTIDAD`; en Kubernetes, `http://identidad.identidad.svc.cluster.local:8080` |
| Base pública | `BASE_PUBLICA` para discovery y JWKS; registro y sesiones públicos pasan por los BFF |
| Auth del servicio | Los handlers documentados no requieren Bearer; se controla la exposición de las rutas internas por red e ingreso |
| Cuerpos | Registro: JSON. Token y revocación: JSON o `application/x-www-form-urlencoded` |
| Correlación | `X-Correlation-ID`: acepta UUID válido o genera otro; lo incluye en la respuesta |
| Caché | Registro, tokens, revocación y errores: `Cache-Control: no-store`; tokens además `Pragma: no-cache` |
| Campos extra | Registro: rechazados. Token y revocación: ignorados por el esquema actual |

Los endpoints `/oauth/token` y `/oauth/revoke` **no tienen ruta pública en el Gateway de referencia**. El `token_endpoint` del discovery se construye con el emisor público aunque esa ruta no esté publicada; no asumir un flujo OIDC completo ni un endpoint de autorización que no existe.

### Usuario

```json
{
  "id":"8f1c2a4e-1111-4c1e-9b1a-000000000001",
  "nombre":"Cliente de ejemplo",
  "correo":"cliente@example.com",
  "rol":"cliente"
}
```

`id` es UUID; `rol` es `cliente`. El registro no recibe documento ni teléfono y este objeto tampoco los devuelve.

### Error de servicio

`Content-Type: application/problem+json`:

```json
{
  "type":"https://api.solventa.co/problems/solicitud_invalida",
  "title":"Solicitud inválida",
  "status":400,
  "detail":"Revisa los datos enviados.",
  "code":"solicitud_invalida",
  "correlationId":"00000000-0000-4000-8000-000000000001"
}
```

La URI `type` identifica el problema; **no prueba que `api.solventa.co` sea la URL de este ambiente**.

| Estado | `code` |
|---|---|
| 400 | `solicitud_invalida` |
| 401 | `credenciales_invalidas` o `refresh_invalido` |
| 409 | `correo_ya_registrado` |
| 429 | `demasiados_intentos`; incluye `Retry-After` en segundos |
| 503 | `servicio_no_disponible` ante errores controlados de PostgreSQL/Redis |

## Operaciones

### POST /v1/usuarios

**Acceso:** interno, normalmente desde un BFF. **Headers:** `Content-Type: application/json`; correlación opcional. Sin query.

| Body | Obligatorio | Restricción |
|---|---|---|
| `nombre` | Sí | String, 1–120 caracteres |
| `correo` | Sí | Email válido, máximo 254 |
| `contrasena` | Sí | String, 8–128 caracteres |

```json
{"nombre":"Cliente de ejemplo","correo":"cliente@example.com","contrasena":"ClaveDemo2026!"}
```

**Respuesta 201:** `{"usuario":Usuario}`. No inicia sesión ni devuelve tokens. **Errores:** 400, 409, 429, 503 según la tabla.

Normaliza el correo y guarda un hash PBKDF2-SHA256, no la contraseña. El límite por correo es configurable, por defecto 5 intentos en 300 segundos. No usa `Idempotency-Key`: repetir un registro ya confirmado produce conflicto de correo.

```mermaid
sequenceDiagram
    participant B as BFF del canal
    participant H as Identidad HTTP
    participant U as RegistrationService
    participant R as Limitador Redis o memoria
    participant DB as Usuarios
    B->>H: POST /v1/usuarios
    H->>H: Validar JSON y campos
    H->>U: Registrar
    U->>R: Verificar limite por correo
    U->>R: Contabilizar intento de registro
    U->>U: Normalizar correo y generar hash de contrasena
    U->>DB: Insertar usuario y credencial con correo unico
    alt Conflicto de correo
        DB-->>U: Correo ya registrado
        H-->>B: 409 correo_ya_registrado
    else Nuevo usuario
        DB-->>U: Commit
        H-->>B: 201 con usuario
    end
```

### POST /oauth/token

Una ruta con dos contratos de petición según `grant_type`. **Headers:** JSON o formulario URL-encoded; correlación opcional. Sin Bearer ni query.

#### Request con grant_type=password

| Campo | Obligatorio | Restricción |
|---|---|---|
| `grant_type` | Sí | `password` |
| `client_id` | Sí | `web` o `movil` |
| `username` | Sí para este grant | Email válido, máximo 254 |
| `password` | Sí para este grant | String, 1–128 caracteres |

```json
{"grant_type":"password","client_id":"web","username":"cliente@example.com","password":"ClaveDemo2026!"}
```

**Respuesta 200**, compartida por ambos grants:

```json
{
  "access_token":"<JWT-RS256>",
  "token_type":"Bearer",
  "expires_in":3600,
  "refresh_token":"<token-opaco>",
  "refresh_expires_in":28800,
  "scope":"cliente",
  "usuario":{
    "id":"8f1c2a4e-1111-4c1e-9b1a-000000000001",
    "nombre":"Cliente de ejemplo",
    "correo":"cliente@example.com",
    "rol":"cliente"
  }
}
```

Los TTL mostrados son los predeterminados: access 1 hora; refresh web 8 horas (`28800` s), móvil 30 días (`2592000` s). Los campos de segundos son enteros y dependen de configuración.

**Errores del grant password:** 400 por formato, grant o cliente inválidos; 401 `credenciales_invalidas`; 429 por límite de intentos; 503 por dependencias. Usuario inexistente y contraseña incorrecta tienen la misma respuesta.

```mermaid
sequenceDiagram
    participant B as BFF Web o Movil
    participant H as Identidad HTTP
    participant U as TokenService
    participant R as Limitador de intentos
    participant DB as Usuarios y refresh tokens
    participant J as Emisor JWT RS256
    B->>H: POST /oauth/token con grant password
    H->>U: Autenticar correo, contrasena y canal
    U->>R: Verificar limite por correo
    U->>DB: Buscar credencial normalizada
    U->>U: Verificar hash o hash ficticio
    alt Credenciales invalidas
        U->>R: Registrar intento fallido
        H-->>B: 401 credenciales_invalidas
    else Validas
        U->>R: Reiniciar contador
        U->>DB: Guardar hash de refresh y familia por canal
        U->>J: Firmar access token
        J-->>U: JWT
        H-->>B: 200 tokens y usuario, no-store
    end
```

#### Request con grant_type=refresh_token

| Campo | Obligatorio | Restricción |
|---|---|---|
| `grant_type` | Sí | `refresh_token` |
| `client_id` | Sí | `web` o `movil`, igual al del token |
| `refresh_token` | Sí para este grant | String, 1–512 caracteres |

```json
{"grant_type":"refresh_token","client_id":"movil","refresh_token":"<refresh-anterior>"}
```

**Respuesta:** 200 con el mismo modelo de tokens y **nuevo refresh**. Reemplazar ambos tokens de forma atómica en el consumidor. **Errores:** 400, 401 `refresh_invalido`, 503.

La rotación es de un solo uso. Reutilizar un refresh ya rotado revoca su familia. Incluso dos renovaciones simultáneas legítimas pueden terminar con la familia revocada; el cliente debe serializar la renovación. Un `client_id` incorrecto invalida la petición sin revocar la familia. El TTL es deslizante: cada rotación recibe el período completo del canal.

```mermaid
sequenceDiagram
    participant B as BFF del canal
    participant H as Identidad HTTP
    participant U as TokenService
    participant DB as Refresh tokens y usuarios
    participant J as Emisor JWT RS256
    B->>H: POST /oauth/token con refresh y client_id
    H->>U: Renovar
    U->>U: Calcular hash y generar nuevo refresh
    U->>DB: Rotar mediante actualizacion condicional atomica
    alt Token valido y del canal
        DB-->>U: Rotacion confirmada y usuario
        U->>DB: Leer usuario
        U->>J: Firmar nuevo access token
        J-->>U: JWT
        H-->>B: 200 con nuevo par de tokens
    else Reuso de token rotado
        DB->>DB: Revocar familia
        H-->>B: 401 refresh_invalido
    else Token invalido, vencido o de otro canal
        H-->>B: 401 refresh_invalido
    end
```

### POST /oauth/revoke

**Headers:** JSON o formulario URL-encoded. **Body obligatorio:**

```json
{"refresh_token":"<refresh-a-revocar>"}
```

`refresh_token`: string de 1–512 caracteres. **No requiere `client_id`**: el handler solo consume `refresh_token`. La indicación general del README que exige `client_id` también para revoke no corresponde al esquema actual.

**Respuesta:** 204 sin cuerpo, exista o no el token, si la petición es válida. **Errores:** 400 por body inválido, 503 por dependencia.

Revoca la familia del refresh presentado. No mantiene blacklist de access tokens ni corta JWT ya emitidos antes de su vencimiento.

```mermaid
sequenceDiagram
    participant B as BFF del canal
    participant H as Identidad HTTP
    participant U as TokenService
    participant DB as Refresh tokens
    B->>H: POST /oauth/revoke con refresh_token
    H->>H: Validar body
    H->>U: Revocar
    U->>DB: Buscar hash y revocar familia si existe
    DB-->>U: Operacion completada
    H-->>B: 204 sin cuerpo, no-store
```

### GET /.well-known/openid-configuration

**Acceso:** público. Sin body, query ni Bearer. **Respuesta 200:**

```json
{
  "issuer":"<JWT_ISSUER>",
  "jwks_uri":"<JWT_ISSUER>/.well-known/jwks.json",
  "token_endpoint":"<JWT_ISSUER>/oauth/token",
  "response_types_supported":["token"],
  "subject_types_supported":["public"],
  "id_token_signing_alg_values_supported":["RS256"],
  "scopes_supported":["cliente"]
}
```

Headers: `Cache-Control: public, max-age=300` y correlación. Los tres primeros campos son strings de URL; los demás, arrays de strings. No hay autenticación ni errores de negocio específicos.

Esto expone metadatos para validación, no implementa por sí solo un servidor OIDC completo. En particular, no hay `/authorize` ni ID token en los handlers.

```mermaid
sequenceDiagram
    participant V as Gateway o validador
    participant H as Identidad HTTP
    participant C as Configuracion
    V->>H: GET /.well-known/openid-configuration
    H->>C: Leer JWT_ISSUER
    C-->>H: Emisor
    H-->>V: 200 metadatos, cache 300 segundos
```

### GET /.well-known/jwks.json

**Acceso:** público. Sin body, query ni Bearer. **Respuesta 200:**

```json
{
  "keys":[
    {"kty":"RSA","use":"sig","alg":"RS256","kid":"<id-clave>","n":"<modulo-base64url>","e":"AQAB"}
  ]
}
```

`keys` es un array de claves públicas JWK; todos los campos mostrados son strings. `n` y `e` son parámetros RSA públicos, **no** la clave privada. Header `Cache-Control: public, max-age=300`. No hay errores de negocio específicos.

El código publica una clave vigente. Una rotación sin interrupción exige solapar claves; esa operación no queda resuelta automáticamente por este endpoint.

```mermaid
sequenceDiagram
    participant V as Gateway o BFF validador
    participant H as Identidad HTTP
    participant J as RsaJwtIssuer
    V->>H: GET /.well-known/jwks.json
    H->>J: Obtener JWK de la clave publica
    J-->>H: keys con kid y parametros RSA
    H-->>V: 200 JWKS, cache 300 segundos
```

### GET /ping

**Acceso:** interno al servicio; la ruta `/ping` pública del Gateway no se enruta a Identidad por defecto. Sin body ni query. **Respuesta 200:**

```json
{"status":"ok","service":"identidad"}
```

No comprueba PostgreSQL, Redis ni la validez operativa del emisor.

```mermaid
sequenceDiagram
    participant P as Probe Kubernetes
    participant H as Identidad HTTP
    P->>H: GET /ping
    H-->>P: 200 con status ok y service identidad
```

## Claims y almacenamiento

El access token es JWT RS256 con `kid` y claims `iss`, `sub`, `aud`, `iat`, `exp`, `jti`, `scope`, `rol`, `nombre`, `correo`, `client_id`. El refresh es opaco, generado con `secrets.token_urlsafe(48)`; en BD solo queda su SHA-256.

La contraseña usa PBKDF2-SHA256 con 600.000 iteraciones por defecto y sal individual. PostgreSQL conserva `usuarios` y `refresh_tokens`; Redis, si se configura, comparte el limitador entre réplicas. Sin Redis se usa memoria por proceso, no un límite global distribuido.

## Fuentes de contrato

- [Handlers y esquemas](https://github.com/Migue765/backend-solventa/tree/f119ee3db8a5813d93ddcfab8eabfcaa4147ef25/services/identidad/src/identidad/api).
- [Registro y tokens](https://github.com/Migue765/backend-solventa/tree/f119ee3db8a5813d93ddcfab8eabfcaa4147ef25/services/identidad/src/identidad/application).
- [Pruebas de API, renovación y discovery](https://github.com/Migue765/backend-solventa/tree/f119ee3db8a5813d93ddcfab8eabfcaa4147ef25/services/identidad/tests/integration).
