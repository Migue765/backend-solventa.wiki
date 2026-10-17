# API BFF WEB

[Inicio](Home) · [Infraestructura](Infraestructura) · [Identidad](API-IDENTIDAD) · [Cotización](API-COTIZACION)

## Propósito y alcance

Fachada sin estado para el canal web. Adapta Identidad y Cotización sin guardar sesiones, contraseñas o reglas de negocio. Responde a D-02/D-05 del documento de arquitectura y a la experiencia web completa prevista en el caso de negocio; **hoy solo implementa identidad y el recorrido de cotización/suscripción inicial**.

**Referencia:** [`services/bff-web`, `f119ee3`](https://github.com/Migue765/backend-solventa/tree/f119ee3db8a5813d93ddcfab8eabfcaa4147ef25/services/bff-web). [OpenAPI versionado](https://github.com/Migue765/backend-solventa/blob/f119ee3db8a5813d93ddcfab8eabfcaa4147ef25/contracts/openapi/bff-web-v1.yaml). La Wiki sigue el código cuando hay diferencias con ese YAML.

## Convenciones

| Elemento | Contrato |
|---|---|
| Base | `BASE_PUBLICA` detrás del Gateway; URL directa del BFF para desarrollo |
| Cuerpos | JSON; campos extra rechazados |
| Ruta protegida | `Authorization: Bearer <accessToken>` con `client_id=web`, firma RS256, emisor/audiencia correctos y token vigente |
| Identidad del cliente | Se obtiene del `sub` del JWT; las rutas de cotización no aceptan `clienteId` del navegador |
| Correlación | UUID en `X-Correlation-ID`, válido recibido o nuevo. Se propaga a Identidad; el adaptador de Cotización actual **no propaga ese header** |
| Idempotencia | UUID en `Idempotency-Key` al crear solicitud, seleccionar oferta o iniciar suscripción |
| Dependencias | Identidad y JWKS no disponibles → 503, no 401. Cotización no disponible o respuesta no interpretable → 503 |
| Caché de sesión | `Cache-Control: no-store` en registro, login, renovación, consulta y cierre de sesión |

La [página de Infraestructura](Infraestructura) explica qué destino tiene realmente cada path público. El health check y `/v1/destinos-viaje` no se enrutan al BFF Web por defecto.

### Errores

El BFF usa `application/problem+json` con los campos obligatorios `type`, `title`, `status`, `detail`, `code`, `correlationId`, y `Cache-Control: no-store`.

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

La URI de problema no es una URL de ambiente confirmada. Un 401 del BFF incluye `WWW-Authenticate: Bearer`. El Gateway puede emitir otro formato si rechaza antes del servicio.

Esta tabla describe los errores controlados. Una excepción no contemplada por un handler puede producir un 500 estándar de Flask, sin ese contrato; no se garantiza una traducción uniforme de cualquier error del dominio.

| Estado | Códigos principales |
|---|---|
| 400 | `solicitud_invalida` |
| 401 | `credenciales_invalidas`, `refresh_invalido` o `sesion_invalida`, según operación |
| 404 | `solicitud_no_encontrada` |
| 409 | `correo_ya_registrado` o `conflicto_idempotencia` |
| 422 | `seguro_no_disponible` u `oferta_no_disponible` |
| 429 | `demasiados_intentos`, con `Retry-After` conservado |
| 503 | `servicio_no_disponible`; errores de Identidad/JWKS llevan `Retry-After: 5`, no todas las fallas de Cotización |

## Modelos de respuesta

| Modelo | Campos |
|---|---|
| `Usuario` | `id`: UUID; `nombre`, `correo`: strings; `rol`: `cliente` |
| `Sesion` | `usuario`: Usuario; `tokenType`: `Bearer`; `accessToken`, `refreshToken`: strings; `expiraEn`, `refreshExpiraEn`: timestamps UTC |
| `SesionActual` | `usuario`: Usuario; `expiraEn`: timestamp UTC |
| `SolicitudWeb` | `id`, `productoId`, `tipoCliente`, `tipoDocumento`, `identificacion`, `correo`, `telefono`, `estado`, `creadaEn`, `datosProducto` |

`SolicitudWeb` tiene los mismos campos públicos de `Solicitud` de Cotización **excepto `cotizacion`, que el BFF omite**. `estado` es `recibida`; `id` es referencia AQT; `datosProducto` es un objeto string/string.

`ResultadoOfertas`, `Oferta`, `Seleccion` y `Suscripcion` se exponen con los nombres y tipos de [los modelos de Cotización](API-COTIZACION#modelos-de-respuesta), sin un wrapper adicional. En particular:

- Ofertas: `{solicitudId, calculadaEn, vigenteHasta, tasaAplicada, ofertas:[...]}`.
- Selección: `{solicitudId, ofertaId, version, nombreOferta, prima, periodicidad, primaMensual, seleccionadaEn}`.
- Suscripción: `{id, solicitudId, ofertaId, ofertaVersion, estado, reglaVersion, creadaEn, actualizadaEn, decision, saga}`.

Las ofertas incluyen `id`, `version`, `nombre`, `descripcion`, `prima`, `periodicidad`, `primaMensual`, `coberturaPrincipal`, `deducible`, `vigencia`, `responsabilidadCivil`, `coberturas`, `condiciones`, `beneficiosAdicionales`, `recomendada`, `estado`, `vigenteHasta`.

`prima` es `{monto:string, moneda:string}`; `periodicidad` es `mensual | por_viaje | por_vuelo`. `primaMensual` es Dinero solo para `mensual` y null en los demás casos. **No es compatible con consumidores que presumen mensualidad no nula.** El adaptador acepta respuestas antiguas como mensuales únicamente cuando faltan ambos campos nuevos.

## Operaciones de identidad y sesión

### POST /v1/usuarios

**Pública.** Header JSON; sin query. Body obligatorio:

```json
{"nombre":"Cliente de ejemplo","correo":"cliente@example.com","contrasena":"ClaveDemo2026!"}
```

`nombre`: 1–120 caracteres; `correo`: email válido, máximo 254; `contrasena`: 8–128. **Respuesta:** 201 con `{"usuario":Usuario}`; no crea sesión. **Errores:** 400, 409 `correo_ya_registrado`, 429, 503.

```mermaid
sequenceDiagram
    actor Web
    participant B as BFF Web
    participant I as Identidad
    participant DB as Usuarios de Identidad
    Web->>B: POST /v1/usuarios con JSON
    B->>B: Validar campos
    B->>I: POST /v1/usuarios y correlacion
    I->>DB: Registrar con hash de contrasena
    DB-->>I: Usuario persistido
    I-->>B: 201 usuario o error de identidad
    B-->>Web: 201 usuario o problema normalizado
```

### POST /v1/sesiones

**Pública.** Header JSON; sin query. Body:

```json
{"correo":"cliente@example.com","contrasena":"ClaveDemo2026!"}
```

`correo`: email válido; `contrasena`: 8–128 caracteres. **Respuesta 200:** `Sesion`.

```json
{
  "usuario":{"id":"8f1c2a4e-1111-4c1e-9b1a-000000000001","nombre":"Cliente de ejemplo","correo":"cliente@example.com","rol":"cliente"},
  "tokenType":"Bearer",
  "accessToken":"<JWT-web>",
  "refreshToken":"<refresh-web>",
  "expiraEn":"2026-10-17T16:00:00Z",
  "refreshExpiraEn":"2026-10-17T23:00:00Z"
}
```

Los timestamps son ilustrativos; el BFF los calcula con su reloj y los TTL devueltos por Identidad. Valores predeterminados: access 1 hora y refresh web 8 horas. **Errores:** 400, 401 `credenciales_invalidas`, 429, 503.

```mermaid
sequenceDiagram
    actor Web
    participant B as BFF Web
    participant I as Identidad
    Web->>B: POST /v1/sesiones con correo y contrasena
    B->>B: Validar JSON
    B->>I: POST /oauth/token con grant password y client_id web
    I->>I: Verificar credencial y emitir tokens
    I-->>B: Tokens OAuth y usuario
    B->>B: Adaptar snake_case a contrato web y calcular vencimientos
    B-->>Web: 200 con Sesion, no-store
```

### POST /v1/sesiones/renovar

**Pública**, sin access token requerido. Header JSON; sin query. Body:

```json
{"refreshToken":"<refresh-web-actual>"}
```

`refreshToken`: string de 1–2048 caracteres en el BFF; Identidad admite hasta 512. **Respuesta:** 200 con `Sesion` y nuevos tokens. **Errores:** 400, 401 `refresh_invalido`, 503.

No reintentar a ciegas con el refresh anterior ni lanzar renovaciones concurrentes: es de un solo uso y el reuso revoca la familia.

```mermaid
sequenceDiagram
    actor Web
    participant B as BFF Web
    participant I as Identidad
    participant DB as Refresh tokens
    Web->>B: POST /v1/sesiones/renovar
    B->>I: POST /oauth/token con refresh y client_id web
    I->>DB: Rotar refresh atomicamente
    alt Valido
        I-->>B: Nuevo par de tokens
        B-->>Web: 200 Sesion con nuevos vencimientos
    else Vencido o reutilizado
        I-->>B: 401 refresh_invalido
        B-->>Web: 401, volver a iniciar sesion
    end
```

### GET /v1/sesiones/actual

**Protegida, canal web.** Sin body ni query. **Respuesta:** 200 con `SesionActual`. **Errores:** 401 `sesion_invalida`; 503 si no se pueden obtener claves públicas.

La información sale de los claims del JWT, no de una consulta de sesión o de usuario en BD.

```mermaid
sequenceDiagram
    actor Web
    participant B as BFF Web
    participant V as Verificador JWT
    participant I as Identidad JWKS
    Web->>B: GET /v1/sesiones/actual con Bearer
    B->>V: Validar JWT y client_id web
    opt Clave no disponible en cache
        V->>I: GET /.well-known/jwks.json
        I-->>V: Clave publica
    end
    V-->>B: Usuario y vencimiento de claims
    B-->>Web: 200 SesionActual, no-store
```

### DELETE /v1/sesiones/actual

**Protegida, canal web.** Sin query. Body JSON **opcional**:

```json
{"refreshToken":"<refresh-web-a-revocar>"}
```

`refreshToken`: string opcional o null, máximo 2048; Identidad acepta hasta 512. **Respuesta:** 204 sin body. **Errores:** 400 por estructura de body inválida, 401 por access token inválido, 503 por fallo de dependencia.

Si no se envía refresh, no llama a revocación. Con refresh, revoca su familia. El cliente debe eliminar ambos tokens; los access tokens emitidos no se invalidan inmediatamente. El handler lee JSON con `silent=True`: cuerpo ausente o no interpretable como JSON se trata como vacío, no como una revocación efectiva.

```mermaid
sequenceDiagram
    actor Web
    participant B as BFF Web
    participant I as Identidad
    Web->>B: DELETE /v1/sesiones/actual con Bearer
    B->>B: Validar JWT web y body opcional
    opt refreshToken presente y no vacio
        B->>I: POST /oauth/revoke
        I->>I: Revocar familia del refresh
        I-->>B: 204
    end
    B-->>Web: 204 sin cuerpo, no-store
    Note over Web,B: El cliente elimina sus tokens
```

## Operaciones de cotización

Todas exigen JWT del canal web. No se envía `clienteId` ni datos de identidad del cliente en query/body público. El BFF usa `sub` para llamar al dominio. Todos los errores de estas operaciones incluyen además 401 y 503.

### GET /v1/productos-seguro

Sin body ni query. **Respuesta 200:** `{"productos":[{"id":"automotive","nombre":"Seguro Automotriz Total","descripcion":"...","disponible":true}]}`. `id`, `nombre`, `descripcion`: strings; `disponible`: boolean. El array real contiene el catálogo completo.

**Errores:** 401, 503.

```mermaid
sequenceDiagram
    actor Web
    participant B as BFF Web
    participant C as Cotizacion
    Web->>B: GET /v1/productos-seguro con Bearer
    B->>B: Validar JWT web
    B->>C: GET /v1/productos-seguro
    C-->>B: Catalogo de productos
    B-->>Web: 200 con productos
```

### GET /v1/destinos-viaje

Sin body ni query. **Respuesta 200:** `{"destinos":[{"codigo":"<código>","nombre":"<nombre>"}]}`; strings, ordenados por nombre en Cotización. **Errores:** 401, 503.

**Exposición:** este handler existe en el BFF, pero el ALB de referencia envía el path público a Cotización. Esta secuencia representa la llamada al BFF cuando efectivamente se alcanza su handler.

```mermaid
sequenceDiagram
    actor Web
    participant B as BFF Web
    participant C as Cotizacion
    Web->>B: GET /v1/destinos-viaje con Bearer, acceso directo al BFF
    B->>B: Validar JWT web
    B->>C: GET /v1/destinos-viaje
    C-->>B: Destinos admitidos
    B-->>Web: 200 con destinos
```

### POST /v1/solicitudes-cotizacion

**Headers:** Bearer, JSON y `Idempotency-Key: <UUID>`. Sin query. Body con solo dos campos obligatorios:

```json
{
  "productoId":"mortgage-life",
  "datosProducto":{"birthDate":"1990-01-01","mortgageBalance":"180000000"}
}
```

`productoId`: string de hasta 64; `datosProducto`: objeto string/string con [claves y validaciones por producto](API-COTIZACION#datos-de-producto). Para viaje, primero consulta los destinos y comprueba que el código esté disponible.

**Respuesta:** 201 con `SolicitudWeb`, también en reintento equivalente. **Errores:** 400 por body/clave/destino inválidos; 401; 409 `conflicto_idempotencia`; 422 `seguro_no_disponible`; 503.

**Límite actual importante:** el registro/JWT no incorpora documento ni teléfono. El `User` interno del BFF usa defaults de demostración (`cc`, `1234567890`, `+573001234567`), y esos son los valores enviados a Cotización junto con el correo. No son datos verificados del asegurado ni una funcionalidad KYC. El navegador no puede reemplazarlos enviando campos adicionales.

```mermaid
sequenceDiagram
    actor Web
    participant B as BFF Web
    participant C as Cotizacion
    Web->>B: POST solicitud con producto, datos, JWT y clave
    B->>B: Validar JWT y payload
    opt Producto travel
        B->>C: GET /v1/destinos-viaje
        C-->>B: Paises disponibles
        B->>B: Verificar codigo seleccionado
    end
    B->>B: Completar cliente desde JWT y defaults actuales
    B->>C: POST solicitud completa con Idempotency-Key
    C->>C: Aplicar idempotencia, calcular y persistir
    C-->>B: Solicitud con cotizacion
    B->>B: Omitir objeto cotizacion del contrato web
    B-->>Web: 201 con SolicitudWeb
```

### GET /v1/solicitudes-cotizacion/{id}

**Path:** referencia AQT. Sin body ni query pública. **Respuesta:** 200 con `SolicitudWeb`. **Errores:** 401, 404 `solicitud_no_encontrada`, 503.

```mermaid
sequenceDiagram
    actor Web
    participant B as BFF Web
    participant C as Cotizacion
    Web->>B: GET solicitud con JWT
    B->>B: Extraer clienteId del sub validado
    B->>C: GET solicitud con query clienteId
    alt Solicitud propia
        C-->>B: Solicitud persistida
        B-->>Web: 200 SolicitudWeb sin cotizacion anidada
    else Ausente o de otro cliente
        C-->>B: 404
        B-->>Web: 404 solicitud_no_encontrada
    end
```

### GET /v1/solicitudes-cotizacion/{id}/ofertas

**Path:** referencia AQT. Sin body ni query pública. **Respuesta:** 200 con `ResultadoOfertas`. **Errores:** 401, 404, 503.

El BFF no recalcula primas ni obtiene perfiles: adapta las ofertas de Cotización. Errores de comunicación o de deserialización controlados producen 503, no una oferta vacía. El rechazo 422 `oferta_no_disponible` del dominio no tiene captura específica en este handler y puede terminar como 500 de Flask.

```mermaid
sequenceDiagram
    actor Web
    participant B as BFF Web
    participant C as Cotizacion
    Web->>B: GET ofertas con JWT
    B->>B: Validar canal y obtener sub
    B->>C: GET ofertas con clienteId interno
    C->>C: Leer decision y reconstruir ofertas
    C-->>B: ResultadoOfertas
    B->>B: Adaptar importes y periodicidad sin recalcular
    B-->>Web: 200 con ofertas
```

### GET /v1/solicitudes-cotizacion/{id}/seleccion

**Path:** referencia AQT. Sin body ni query pública. **Respuesta:** 200 con `Seleccion`. **Errores:** 401, 404 si no existe solicitud propia o selección, 503.

```mermaid
sequenceDiagram
    actor Web
    participant B as BFF Web
    participant C as Cotizacion
    Web->>B: GET seleccion con JWT
    B->>B: Validar JWT y obtener sub
    B->>C: GET seleccion con clienteId
    C-->>B: Seleccion persistida o 404
    B-->>Web: 200 Seleccion o 404 normalizado
```

### PUT /v1/solicitudes-cotizacion/{id}/seleccion

**Path:** referencia AQT. **Headers:** Bearer, JSON, `Idempotency-Key: <UUID>`. Sin query pública. **Body:**

```json
{"ofertaId":"00000000-0000-4000-8000-000000000001","version":1}
```

Usar un `ofertaId` UUID real del listado; `version` entero mayor o igual a 1. **Respuesta:** 200 con `Seleccion`. **Errores:** 400 por body/clave inválidos; 401; 404; 409 por conflicto de idempotencia; 422 `oferta_no_disponible`; 503.

La selección equivalente es recuperable; no permite sustituir libremente una selección existente por otra oferta.

```mermaid
sequenceDiagram
    actor Web
    participant B as BFF Web
    participant C as Cotizacion
    Web->>B: PUT seleccion con JWT, oferta, version y clave
    B->>B: Validar JWT, body y UUID
    B->>C: PUT seleccion con clienteId y misma clave
    C->>C: Validar vigencia, version e idempotencia
    C-->>B: Seleccion persistida o rechazo
    B-->>Web: 200 Seleccion o problema 404, 409, 422, 503
```

### POST /v1/solicitudes-cotizacion/{id}/suscripcion

**Path:** referencia AQT. **Headers:** Bearer y `Idempotency-Key: <UUID>`. Sin body requerido ni query pública.

**Respuesta:** 201 con `Suscripcion`, también en reintento. **Errores:** 400 por clave inválida; 401; 404 si falta solicitud propia o selección; 409 por conflicto de clave; 503.

`estado=aprobada` y `saga.estado=pago_pendiente` son los valores iniciales actuales. No hay cobro, firma o póliza.

```mermaid
sequenceDiagram
    actor Web
    participant B as BFF Web
    participant C as Cotizacion
    participant DB as Suscripcion, decision, saga y outbox
    Web->>B: POST suscripcion con JWT y clave
    B->>B: Validar JWT y clave
    B->>C: POST suscripcion con clienteId y clave
    C->>DB: Recuperar existente o persistir aprobacion inicial
    DB-->>C: Commit o resultado original
    C-->>B: Suscripcion
    B-->>Web: 201 con decision y saga
    Note over C,DB: No participa un servicio de Pagos o Polizas
```

### GET /v1/solicitudes-cotizacion/{id}/suscripcion

**Path:** referencia AQT. Sin body ni query pública. **Respuesta:** 200 con `Suscripcion`. **Errores:** 401, 404 por solicitud/suscripción ausente o ajena, 503.

```mermaid
sequenceDiagram
    actor Web
    participant B as BFF Web
    participant C as Cotizacion
    Web->>B: GET suscripcion con JWT
    B->>B: Validar JWT y obtener sub
    B->>C: GET suscripcion con clienteId
    C-->>B: Estado persistido o 404
    B-->>Web: 200 Suscripcion o problema normalizado
```

### GET /ping

**Pública en el proceso BFF**, sin body, query ni Bearer. **Respuesta 200:**

```json
{"status":"ok","service":"bff-web"}
```

La URL pública `/ping` no prueba salud de este BFF: por defecto se dirige a Cotización. Para la respuesta anterior se debe alcanzar el BFF directamente, por ejemplo mediante su Service/probe.

```mermaid
sequenceDiagram
    participant P as Probe Kubernetes
    participant B as BFF Web
    P->>B: GET /ping directamente al pod
    B-->>P: 200 con service bff-web
```

## Uso de tokens en el canal

La guía del servicio propone access token en memoria y refresh en `sessionStorage`. El BFF no usa cookies ni sesiones de servidor. Al renovar se reemplazan ambos tokens y se serializa la renovación. Al cerrar sesión se eliminan ambos, incluso si no se envió refresh a revocación.

## Fuentes de contrato

- [Handlers y esquemas](https://github.com/Migue765/backend-solventa/tree/f119ee3db8a5813d93ddcfab8eabfcaa4147ef25/services/bff-web/src/bff_web/api).
- [Adaptadores HTTP y JWT](https://github.com/Migue765/backend-solventa/tree/f119ee3db8a5813d93ddcfab8eabfcaa4147ef25/services/bff-web/src/bff_web/infrastructure).
- [Modelos del canal y defaults](https://github.com/Migue765/backend-solventa/tree/f119ee3db8a5813d93ddcfab8eabfcaa4147ef25/services/bff-web/src/bff_web/domain).
- [Pruebas de integración](https://github.com/Migue765/backend-solventa/tree/f119ee3db8a5813d93ddcfab8eabfcaa4147ef25/services/bff-web/tests/integration).
