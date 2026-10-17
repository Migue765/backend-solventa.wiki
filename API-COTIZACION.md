# API COTIZACION

[Inicio](Home) · [Infraestructura](Infraestructura) · [Consumidor BFF Web](API-BFF-WEB)

## Propósito y alcance

Servicio Flask propietario del cálculo, las solicitudes, ofertas, selecciones y el comienzo de la suscripción. Implementa reglas versionadas y conserva una instantánea de la decisión con hash y un registro de outbox.

Se alinea con Cotización, D-02/D-06 y ASR-AUD-01 del documento de arquitectura v7.0 y con los recorridos de cotización y vida hipotecaria del enunciado. **El perfil de riesgo es simulado**; no hay consulta real a Perfilamiento, Open Finance, Open Data o burós. La suscripción automática actual aprueba y deja el pago pendiente: no representa una póliza emitida.

Referencia: [`services/cotizacion`, commit `f119ee3`](https://github.com/Migue765/backend-solventa/tree/f119ee3db8a5813d93ddcfab8eabfcaa4147ef25/services/cotizacion). El servicio no tiene un OpenAPI propio versionado en `contracts/openapi` en este corte; los contratos siguientes se extraen de las rutas, esquemas, serializadores y casos de uso reales.

## Convenciones

| Elemento | Contrato |
|---|---|
| Base interna | `BASE_COTIZACION`; en Kubernetes, `http://cotizacion.cotizacion.svc.cluster.local:8080` |
| Cuerpos y respuestas | JSON; `Content-Type: application/json` cuando se envía cuerpo |
| Autenticación interna | Las rutas Flask no validan JWT. Deben consumirse dentro de la frontera de confianza; no usar `clienteId` enviado por un cliente público como autorización |
| Canal público | Usar preferentemente [BFF Web](API-BFF-WEB), que deriva el cliente del `sub` del JWT. Ver excepciones de enrutamiento en [Infraestructura](Infraestructura) |
| Identificadores | `clienteId`, `ofertaId`, clave de idempotencia y UUID internos: UUID. La solicitud usa `AQT-<año>-<10 caracteres hexadecimales>` |
| Correlación | Devuelve `X-Correlation-Id`: reutiliza el recibido o genera uno. No todos los errores lo incluyen en el cuerpo |
| Dinero | `{"monto":"99000.00","moneda":"COP"}`. El importe se transporta como string decimal |
| Campos adicionales | Los modelos de petición rechazan campos desconocidos. `datosProducto` exige exactamente sus claves por producto |

### Errores

No usa Problem Details como los BFF: devuelve `application/json`.

| Estado | Cuerpo según el caso |
|---|---|
| 400 | `{"error":"solicitud_invalida"}`; cálculo directo puede agregar `mensaje` o `detalles` de validación |
| 404 | `{"error":"no_encontrado"}` para solicitud/selección/suscripción ausente o de otro cliente |
| 409 | `{"error":"conflicto_idempotencia","correlationId":"<id>"}` |
| 422 | `{"error":"regla_de_negocio","mensaje":"...","correlationId":"<id>"}` o `{"error":"oferta_no_disponible"}` |
| 500 | `{"error":"error_interno","correlationId":"<id>"}` para error inesperado controlado |

JSON mal formado o un Content-Type incompatible en rutas que llaman `get_json(silent=False)` puede producir el error HTTP normalizado `bad_request` (400) o `unsupported_media_type` (415), con `correlationId`. No presumir `detalles` ni `correlationId` en todos los cuerpos.

## Modelos de respuesta

Los nombres siguientes identifican los objetos de contrato, no campos envolventes adicionales.

### Dinero, Cotizacion y Solicitud

| Modelo | Campos |
|---|---|
| `Dinero` | `monto`: string decimal; `moneda`: string de tres letras |
| `Cotizacion` | `cotizacionId`: UUID; `clienteId`: UUID; `productoId`: UUID interno; `estado`: `CALCULADA`; `primaEstimada`: Dinero; `validaHasta`: timestamp; `decision`: objeto; `coberturas`: array |
| `Cotizacion.decision` | `reglaVersion`, `perfilId`, `hashDecision`: strings |
| `Cotizacion.coberturas[]` | `coberturaId`: UUID; `sumaAsegurada`, `deducible`, `prima`: Dinero |
| `Solicitud` | `id`: referencia AQT; `productoId`: código público; `tipoCliente`, `tipoDocumento`, `identificacion`, `correo`, `telefono`: strings; `datosProducto`: objeto string/string; `estado`: `recibida`; `creadaEn`: timestamp; `cotizacion`: Cotizacion |

**No confundir** `Solicitud.productoId` (por ejemplo `mortgage-life`) con `Cotizacion.productoId` (UUID).

### Ofertas

| Modelo | Campos |
|---|---|
| `ResultadoOfertas` | `solicitudId`: string; `calculadaEn`, `vigenteHasta`: timestamps; `tasaAplicada`: string explicativo; `ofertas`: array de Oferta |
| `Oferta` | `id`: UUID; `version`: entero; `nombre`, `descripcion`: strings; `prima`: Dinero; `periodicidad`: `mensual`, `por_viaje` o `por_vuelo`; `primaMensual`: Dinero o null |
| `Oferta` (continuación) | `coberturaPrincipal`, `deducible`, `vigencia`, `responsabilidadCivil`: strings; `coberturas`, `condiciones`, `beneficiosAdicionales`: arrays de strings; `recomendada`: boolean; `estado`: `disponible`, `aceptada` o `vencida`; `vigenteHasta`: timestamp |
| `Seleccion` | `solicitudId`: string; `ofertaId`: UUID; `version`: entero; `nombreOferta`: string; `prima`: Dinero; `periodicidad`: enum anterior; `primaMensual`: Dinero o null; `seleccionadaEn`: timestamp |

Leer siempre `prima` junto a `periodicidad`. `primaMensual` es **null para viaje/vuelo**; no etiquetar esos importes como mensualidad.

### Suscripcion

| Campo | Tipo / significado |
|---|---|
| `id` | UUID de suscripción |
| `solicitudId` | Referencia AQT |
| `ofertaId`, `ofertaVersion` | UUID y entero de la selección |
| `estado` | `aprobada` en el flujo actual |
| `reglaVersion` | `suscripcion-automatica-2026.1` |
| `creadaEn`, `actualizadaEn` | Timestamps |
| `decision` | `{resultado, reglaVersion, hashDecision, decididaEn}`; resultado actual `aprobada` |
| `saga` | `{estado, version, actualizadaEn}`; estado inicial `pago_pendiente`, versión 1 |

## Datos de producto

Todos los valores de `datosProducto` son **strings**, incluidos importes y fechas. No se permiten claves adicionales ni faltantes.

| `productoId` | Claves exactas y validaciones |
|---|---|
| `automotive` | `vehiclePlate`: tres letras mayúsculas y tres dígitos, por ejemplo `ABC123` |
| `travel` | `destinationCountryCode`: código existente en `/v1/destinos-viaje`; `departureDate`, `returnDate`: fechas reales `YYYY-MM-DD`, regreso igual o posterior a salida |
| `life` | `birthDate`: fecha real `YYYY-MM-DD` |
| `device-protection` | `deviceType`: texto no vacío, máximo 40; `brandModel`: texto no vacío, máximo 80; `purchaseValue`: entero positivo de 1 a 16 dígitos, sin separadores |
| `parametric` | `airline`: texto no vacío, máximo 80; `flightNumber`: 2–10 caracteres alfanuméricos; `flightDate`: fecha real `YYYY-MM-DD` |
| `payment-protection` | `creditType`: texto no vacío, máximo 60; `monthlyPayment`: entero positivo de 1 a 16 dígitos |
| `mortgage-life` | `birthDate`: fecha real `YYYY-MM-DD`; `mortgageBalance`: entero positivo de 1 a 16 dígitos |

Las validaciones de fecha indicadas no implican que el código controle edad mínima, fecha futura de vuelo o todos los criterios comerciales. Los importes derivados deben caber en `Numeric(18,2)` y la prima redondeada debe ser positiva.

## Operaciones

### GET /ping

**Request:** sin body, query ni autenticación del servicio. **Respuesta 200:**

```json
{"status":"ok"}
```

Comprueba el proceso HTTP; no verifica dependencias.

```mermaid
sequenceDiagram
    participant P as Probe o consumidor interno
    participant C as Cotizacion HTTP
    P->>C: GET /ping
    C-->>P: 200 con status ok
```

### GET /v1/productos-seguro

**Request:** sin body ni query. **Respuesta 200:** `{"productos":[Producto]}`, donde cada producto contiene `id`, `nombre`, `descripcion` (strings) y `disponible` (boolean).

El catálogo contiene los siete códigos de la tabla de datos de producto. Se lee del catálogo en memoria, no de una API externa ni de una tabla de productos.

```mermaid
sequenceDiagram
    participant B as BFF o consumidor interno
    participant C as Cotizacion HTTP
    participant P as Catalogo PRODUCTOS
    B->>C: GET /v1/productos-seguro
    C->>P: Leer productos configurados
    P-->>C: Productos y disponibilidad
    C-->>B: 200 con productos
```

### GET /v1/destinos-viaje

**Request:** sin body ni query. **Respuesta 200:** `{"destinos":[{"codigo":"<código>","nombre":"<nombre>"}]}`. Códigos y nombres son strings; la lista está ordenada por nombre. Consumirla para elegir el país admitido en una solicitud de viaje.

```mermaid
sequenceDiagram
    participant B as BFF o consumidor interno
    participant C as Cotizacion HTTP
    participant D as Catalogo DESTINOS_VIAJE
    B->>C: GET /v1/destinos-viaje
    C->>D: Leer y ordenar por nombre
    D-->>C: Destinos admitidos
    C-->>B: 200 con destinos
```

### POST /v1/cotizaciones

Cálculo técnico directo con coberturas explícitas. **No es idempotente**: no consume `Idempotency-Key` y un reintento puede crear otra cotización. No crea una referencia de solicitud AQT.

**Headers:** `Content-Type: application/json`; correlación opcional. Si se consume por el Gateway, se requiere JWT; el handler no valida el token ni deriva `clienteId`.

| Campo del body | Obligatorio | Restricción |
|---|---|---|
| `clienteId` | Sí | UUID |
| `productoId` | Sí | UUID interno de un producto con regla vigente |
| `perfilId` | Sí | String de 1–64 caracteres |
| `moneda` | Sí | Tres letras mayúsculas |
| `coberturas` | Sí | Array no vacío; sin identificadores repetidos |
| `coberturas[].coberturaId` | Sí | UUID |
| `coberturas[].sumaAsegurada` | Sí | Decimal mayor que cero |
| `coberturas[].deducible` | No | Decimal mayor o igual a cero; default 0; no mayor a suma asegurada en este flujo |

```json
{
  "clienteId":"8f1c2a4e-1111-4c1e-9b1a-000000000001",
  "productoId":"11111111-1111-4111-8111-111111111111",
  "perfilId":"perfil-demo",
  "moneda":"COP",
  "coberturas":[
    {
      "coberturaId":"22222222-2222-4222-8222-222222222222",
      "sumaAsegurada":"25000000",
      "deducible":"500000"
    }
  ]
}
```

**Respuesta:** 201 con `Cotizacion`. **Errores:** 400 por estructura inválida; 422 por regla, perfil o cálculo no válidos; 500 inesperado. Si el cálculo falla no se guarda una cotización parcial.

```mermaid
sequenceDiagram
    participant B as Consumidor autorizado
    participant H as Cotizacion HTTP
    participant U as CrearCotizacion y Calculadora
    participant P as ProveedorPerfilSimulado
    participant R as Reglas con cache
    participant DB as BD de Cotizacion
    B->>H: POST /v1/cotizaciones con coberturas
    H->>H: Validar body
    H->>U: Ejecutar calculo
    U->>R: Regla vigente del producto
    R-->>U: Tasa y version
    U->>P: Consultar perfilId
    P-->>U: Score simulado y version
    U->>U: Calcular primas y generar instantanea
    alt Regla o calculo invalido
        U-->>H: Error de negocio sin persistir
        H-->>B: 422
    else Calculo valido
        U->>DB: Transaccion de cotizacion, coberturas, instantanea y outbox
        DB-->>U: Commit
        H-->>B: 201 con Cotizacion
    end
```

### POST /v1/solicitudes-cotizacion

**Headers:** `Content-Type: application/json`; **`Idempotency-Key: <UUID>` obligatorio**. Body:

| Campo | Restricción |
|---|---|
| `clienteId` | UUID obligatorio |
| `productoId` | Código público de producto, string de hasta 64 |
| `tipoCliente` | Solo `persona_natural` |
| `tipoDocumento` | `cc`, `ce`, `passport` o `ppt` |
| `identificacion` | `cc`: 6–10 dígitos; `ce`: 6–12; `passport`: 5–16 letras mayúsculas/dígitos; `ppt`: 7–10 dígitos |
| `datosProducto` | Objeto con las claves exactas de la tabla por producto |
| `correo` | Email válido; se normaliza con `casefold` |
| `telefono` | `+57` seguido de 10 dígitos |

Todos son obligatorios.

```json
{
  "clienteId":"8f1c2a4e-1111-4c1e-9b1a-000000000001",
  "productoId":"mortgage-life",
  "tipoCliente":"persona_natural",
  "tipoDocumento":"cc",
  "identificacion":"1234567890",
  "datosProducto":{"birthDate":"1990-01-01","mortgageBalance":"180000000"},
  "correo":"cliente@example.com",
  "telefono":"+573001234567"
}
```

**Respuesta:** 201 con `Solicitud`, también en un reintento equivalente. El mismo cliente, clave y datos recuperan la decisión original sin recalcular con reglas nuevas. **Errores:** 400 por validación o clave ausente/inválida; 409 por reutilizar la clave con otros datos; 422 por rechazo del negocio; 500 inesperado.

El perfil del cálculo se solicita con `perfilId = clienteId`. La transacción incluye solicitud, cotización, coberturas, instantánea y outbox.

```mermaid
sequenceDiagram
    participant B as BFF Web
    participant H as Cotizacion HTTP
    participant U as RegistrarSolicitud
    participant DB as BD de Cotizacion
    participant C as Calculadora con perfil simulado
    B->>H: POST solicitud y UUID de idempotencia
    H->>H: Validar datos y clave
    H->>U: Ejecutar con clienteId
    U->>DB: Buscar por cliente y clave
    alt Clave existente y mismo fingerprint
        DB-->>U: Solicitud original
        H-->>B: 201 con misma Solicitud
    else Clave existente y otros datos
        H-->>B: 409 conflicto_idempotencia
    else Solicitud nueva
        U->>C: Catalogo, regla vigente y perfil del cliente
        C-->>U: Calculo y decision versionada
        U->>DB: Guardar solicitud, calculo, instantanea y outbox atomicamente
        DB-->>U: Commit
        H-->>B: 201 con Solicitud
    end
```

### GET /v1/solicitudes-cotizacion/{id}

**Path:** `id`, referencia AQT. **Query obligatoria:** `clienteId=<UUID>`. Sin body.

**Respuesta:** 200 con `Solicitud`. **Errores:** 400 por `clienteId` ausente/inválido; 404 si no existe o no pertenece al cliente; 500 inesperado. No recalcula precios.

```mermaid
sequenceDiagram
    participant B as BFF Web
    participant H as Cotizacion HTTP
    participant DB as Repositorio de solicitudes
    B->>H: GET solicitud con clienteId
    H->>H: Validar UUID
    H->>DB: Buscar por solicitud y propietario
    alt Encontrada
        DB-->>H: Solicitud y calculo persistidos
        H-->>B: 200 con Solicitud
    else Ausente o de otro cliente
        H-->>B: 404 no_encontrado
    end
```

### GET /v1/solicitudes-cotizacion/{id}/ofertas

**Path:** referencia AQT. **Query obligatoria:** `clienteId=<UUID>`. Sin body.

**Respuesta:** 200 con `ResultadoOfertas`. **Errores:** 400 por cliente inválido; 404 por solicitud ausente/de otro cliente; 422 si la oferta académica no puede reconstruirse; 500 inesperado.

Para `academico-v1`, los planes se reconstruyen desde la instantánea original sin consultar otra vez el perfil ni recalcular con reglas actuales. Las solicitudes históricas usan el adaptador legado simulado. Una oferta vencida puede aparecer con estado `vencida`; listar no equivale a poder seleccionarla.

```mermaid
sequenceDiagram
    participant B as BFF Web
    participant H as Cotizacion HTTP
    participant U as GestionarOfertas
    participant DB as Solicitudes y selecciones
    participant L as Perfil simulado legado
    B->>H: GET ofertas con clienteId
    H->>U: Listar para solicitud y cliente
    U->>DB: Obtener solicitud propia y seleccion
    alt Modelo academico
        U->>U: Reconstruir planes de instantanea y marcar vigencia
    else Decision historica
        U->>L: Consultar adaptador legado
        L-->>U: Factor y tarifa simulados
        U->>U: Generar ofertas legadas
    end
    U-->>H: ResultadoOfertas
    H-->>B: 200 con ofertas
```

### GET /v1/solicitudes-cotizacion/{id}/seleccion

**Path:** referencia AQT. **Query obligatoria:** `clienteId=<UUID>`. Sin body.

**Respuesta:** 200 con `Seleccion`. **Errores:** 400 por cliente inválido; 404 por solicitud de otro cliente, solicitud ausente o selección todavía inexistente; 500 inesperado.

```mermaid
sequenceDiagram
    participant B as BFF Web
    participant H as Cotizacion HTTP
    participant U as GestionarOfertas
    participant DB as Solicitudes y selecciones
    B->>H: GET seleccion con clienteId
    H->>U: Consultar seleccion
    U->>DB: Verificar propietario y leer seleccion
    alt Existe
        DB-->>U: Seleccion persistida
        H-->>B: 200 con Seleccion
    else No existe o no es propietario
        H-->>B: 404 no_encontrado
    end
```

### PUT /v1/solicitudes-cotizacion/{id}/seleccion

**Path:** referencia AQT. **Query obligatoria:** `clienteId=<UUID>`. **Headers:** JSON y `Idempotency-Key: <UUID>`. **Body:**

```json
{"ofertaId":"00000000-0000-4000-8000-000000000001","version":1}
```

`ofertaId` debe ser un UUID **obtenido de las ofertas de esa solicitud**; `version` es un entero mayor o igual a 1. El UUID ilustrativo no es una oferta utilizable.

**Respuesta:** 200 con `Seleccion`. **Errores:** 400 por body/cliente/clave inválidos; 404 por solicitud ausente/de otro cliente; 409 por misma clave con otros datos; 422 por oferta inexistente, vencida, versión inválida o intento de sustituir una selección distinta; 500 inesperado.

Reintentar la selección equivalente recupera la existente; una selección ya guardada no se sustituye libremente por otro plan.

```mermaid
sequenceDiagram
    participant B as BFF Web
    participant H as Cotizacion HTTP
    participant U as GestionarOfertas
    participant DB as Solicitudes y selecciones
    B->>H: PUT seleccion con ofertaId, version y clave
    H->>H: Validar cliente, body y UUID de clave
    H->>U: Seleccionar oferta
    U->>DB: Leer solicitud, planes y seleccion existente
    alt Reintento equivalente
        H-->>B: 200 con Seleccion original
    else Conflicto de clave
        H-->>B: 409
    else Oferta no seleccionable
        H-->>B: 422
    else Oferta valida y sin seleccion previa
        U->>DB: Guardar seleccion e importe con periodicidad
        DB-->>U: Commit
        H-->>B: 200 con Seleccion
    end
```

### POST /v1/solicitudes-cotizacion/{id}/suscripcion

**Path:** referencia AQT. **Query obligatoria:** `clienteId=<UUID>`. **Header obligatorio:** `Idempotency-Key: <UUID>`. **Sin body requerido**: el código no usa contenido de petición.

Requiere solicitud propia y selección existente. **Respuesta:** 201 con `Suscripcion`, también si recupera una ya creada. **Errores:** 400 por cliente/clave inválidos; 404 si falta solicitud o selección; 409 por clave reutilizada para otra huella; 500 inesperado.

La huella incluye solicitud, oferta y versión. Si ya existe una suscripción para la solicitud, se recupera en vez de crear otra. La regla actual es una aprobación automática, no una evaluación actuarial integral ni una saga de emisión completa.

```mermaid
sequenceDiagram
    participant B as BFF Web
    participant H as Cotizacion HTTP
    participant U as ProcesarSuscripcion
    participant DB as BD de Cotizacion
    B->>H: POST suscripcion con clienteId y clave
    H->>U: Iniciar suscripcion
    U->>DB: Leer solicitud propia y seleccion
    U->>DB: Buscar clave y suscripcion existente
    alt Reintento o suscripcion ya existente
        DB-->>U: Suscripcion original
        H-->>B: 201 con Suscripcion
    else Clave en conflicto
        H-->>B: 409
    else Operacion nueva
        U->>U: Aprobar y calcular hash de decision
        U->>DB: Persistir suscripcion, decision, saga y outbox
        DB-->>U: Commit
        H-->>B: 201 con aprobada y pago_pendiente
        Note over U,DB: No invoca pasarela, firma ni emision
    end
```

### GET /v1/solicitudes-cotizacion/{id}/suscripcion

**Path:** referencia AQT. **Query obligatoria:** `clienteId=<UUID>`. Sin body.

**Respuesta:** 200 con `Suscripcion`. **Errores:** 400 por cliente inválido; 404 si no existe solicitud propia o suscripción; 500 inesperado. Leer el estado no avanza la saga.

```mermaid
sequenceDiagram
    participant B as BFF Web
    participant H as Cotizacion HTTP
    participant U as ProcesarSuscripcion
    participant DB as Solicitudes y suscripciones
    B->>H: GET suscripcion con clienteId
    H->>U: Consultar
    U->>DB: Verificar propietario y obtener suscripcion
    alt Existe
        DB-->>U: Decision y saga persistidas
        H-->>B: 200 con Suscripcion
    else Ausente o ajena
        H-->>B: 404 no_encontrado
    end
```

## Tarificación y límites académicos

`academico-v1` usa base asegurada, tasa de producto, score simulado, factor del plan y duración; redondea una vez al peso COP y conserva dos decimales en transporte. Factores de plan: Esencial 1.00, Integral 1.15, Premium 1.30. La vigencia predeterminada de la cotización es 30 días.

| Producto | Base / tasa | Periodicidad |
|---|---|---|
| Automotriz | Catálogo / 0.0015 | Mensual |
| Viaje | Límite médico de catálogo / 0.00001 por día inclusivo | Por viaje |
| Vida | Capital de catálogo / 0.001 | Mensual |
| Dispositivo | `purchaseValue` / 0.004 | Mensual |
| Vuelos | Compensación de catálogo / 0.01 | Por vuelo |
| Protección de pagos | 6 × `monthlyPayment` / 0.005 | Mensual |
| Vida hipotecaria | `mortgageBalance` / 0.0005 | Mensual |

Ejemplo académico: saldo `180000000`, score `0.50` → primas `99000.00`, `113850.00`, `128700.00` COP/mes. Los datos declarativos no agregan otros factores de precio. `/v1/cotizaciones` trabaja con las coberturas explícitas; para viajes con duración y planes se usa la solicitud.

## Fuentes de contrato

- [Rutas y serializadores](https://github.com/Migue765/backend-solventa/tree/f119ee3db8a5813d93ddcfab8eabfcaa4147ef25/services/cotizacion/src/cotizacion/api).
- [Casos de uso e idempotencia](https://github.com/Migue765/backend-solventa/tree/f119ee3db8a5813d93ddcfab8eabfcaa4147ef25/services/cotizacion/src/cotizacion/application).
- [Dominio y validaciones por producto](https://github.com/Migue765/backend-solventa/tree/f119ee3db8a5813d93ddcfab8eabfcaa4147ef25/services/cotizacion/src/cotizacion/domain).
- [Pruebas de integración](https://github.com/Migue765/backend-solventa/tree/f119ee3db8a5813d93ddcfab8eabfcaa4147ef25/services/cotizacion/tests/integration).
