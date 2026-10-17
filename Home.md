# Solventa · APIs e infraestructura

Solventa es una aseguradora digital académica, API-first, orientada a ofrecer seguros desde canales web, móvil y socios. El caso de negocio contempla cotización, suscripción, emisión, siniestros, pagos y personalización mediante Open Finance y Open Data bajo consentimiento. El seguro de vida hipotecario es el caso insignia para combinar precio personalizado, explicabilidad y protección de datos.

La solución separa capacidades de negocio en contextos delimitados: cada dominio es propietario de sus datos y reglas; los BFF adaptan los contratos al canal sin calcular primas ni emitir tokens. La comunicación es síncrona para las consultas interactivas y, en la arquitectura objetivo, asíncrona para procesos durables mediante eventos versionados e idempotencia.

## Navegación

1. [Infraestructura](Infraestructura)
2. Servicios
   1. [API COTIZACION](API-COTIZACION)
   2. [API IDENTIDAD](API-IDENTIDAD)
   3. [API BFF WEB](API-BFF-WEB)
   4. [API BFF MOVIL](API-BFF-MOVIL)

Cada página de servicio contiene el contrato de sus solicitudes HTTP, validaciones, respuestas, errores y un diagrama de secuencia por operación. Los dos cuerpos de `/oauth/token` tienen secuencias independientes.

## Alcance y estado documentado

**Corte:** 17 de octubre de 2026. **Código de referencia:** [`develop`, commit `f119ee3`](https://github.com/Migue765/backend-solventa/tree/f119ee3db8a5813d93ddcfab8eabfcaa4147ef25).

“Implementado” significa que hay rutas HTTP, código y manifiestos de despliegue en esa revisión. **No constituye una comprobación de disponibilidad en AWS ni de la versión desplegada.** La URL y la salud del ambiente deben confirmarse con el responsable del despliegue.

| Servicio | Estado en el código de referencia | Responsabilidad disponible |
|---|---|---|
| Cotización | Implementado; Docker, migraciones y Kubernetes | Catálogo, destinos, cálculo, solicitudes, ofertas, selección y comienzo de suscripción |
| Identidad | Implementado; Docker, migraciones y Kubernetes | Registro, credenciales, tokens, revocación, discovery y JWKS |
| BFF Web | Implementado; Docker y Kubernetes | Fachada de identidad y cotización para web |
| BFF Móvil | Implementado; Docker y Kubernetes | Fachada de identidad para móvil |
| Perfilamiento | Solo estructura de carpetas | Previsto: perfil independiente y versionado con datos consentidos |
| API de Socios | Solo estructura de carpetas | Previsto: distribución y seguros embebidos |
| Pólizas | Solo estructura de carpetas | Previsto: emisión y ciclo de vida contractual |
| Siniestros | Solo estructura de carpetas | Previsto: recepción, evaluación y eventos paramétricos |
| Pagos | Solo estructura de carpetas | Previsto: cobros, desembolsos y conciliación |
| Cumplimiento | Solo estructura de carpetas | Previsto: fraude, analítica y auditoría |
| Integraciones | Solo estructura de carpetas | Previsto: adaptadores de proveedores externos |

No se inventan contratos ni rutas para servicios que solo contienen `.gitkeep`. **Perfilamiento todavía no tiene una API HTTP**: Cotización utiliza proveedores simulados dentro del proceso. La suscripción actual pertenece temporalmente a Cotización: crea una decisión aprobada y una saga en `pago_pendiente`, pero no cobra, firma ni emite una póliza.

## Recorrido disponible

```mermaid
sequenceDiagram
    actor Cliente
    participant BFF as BFF Web
    participant I as Identidad
    participant C as Cotizacion
    participant DB as Persistencia de Cotizacion
    Cliente->>BFF: Registro e inicio de sesion
    BFF->>I: Registrar usuario / emitir tokens
    I-->>BFF: Usuario, JWT y refresh token
    BFF-->>Cliente: Tokens del canal web
    Cliente->>BFF: Solicitar cotizacion con JWT e Idempotency-Key
    BFF->>BFF: Validar JWT y obtener cliente del sub
    BFF->>C: Solicitud con datos del cliente
    C->>C: Perfil simulado y regla de tarifa vigente
    C->>DB: Guardar solicitud, calculo, instantanea y outbox
    C-->>BFF: Solicitud recibida
    BFF-->>Cliente: 201 con referencia estable
    Cliente->>BFF: Consultar ofertas y seleccionar una
    BFF->>C: Consultar / guardar seleccion
    Cliente->>BFF: Iniciar suscripcion
    BFF->>C: Iniciar con clave de idempotencia
    C->>DB: Decision, saga y eventos de outbox
    C-->>Cliente: Via BFF, suscripcion aprobada y pago pendiente
    Note over C,DB: No hay cobro, firma ni emision real en este recorrido
```

## Convenciones de lectura

| Concepto | Convención |
|---|---|
| `BASE_PUBLICA` | URL del HTTP API Gateway del ambiente; no se presume un dominio productivo |
| `BASE_COTIZACION` / `BASE_IDENTIDAD` | URL interna del servicio, o puerto local configurado |
| Fechas | ISO 8601; los timestamps de respuesta conservan su zona horaria |
| Dinero | Objeto `{"monto":"99000.00","moneda":"COP"}`; no usar coma decimal |
| Autenticación | `Authorization: Bearer <accessToken>` en las rutas protegidas |
| Idempotencia | `Idempotency-Key: <UUID>` solo donde se indica; conservarla en reintentos equivalentes |
| Correlación | `X-Correlation-ID`; el formato de error depende del servicio |
| Ejemplos | Datos ficticios, nunca credenciales, tokens ni información de personas reales |

Un estado `201` confirma la persistencia de lo descrito por el endpoint, **no** un cobro ni una póliza emitida. Los valores de las primas son una simulación académica, no una tarifa actuarial o comercial validada.

## Fuentes y trazabilidad

| Fuente | Uso en la Wiki |
|---|---|
| **Documento de arquitectura de Software, versión 7.0**, 26/09/2026, suministrado en PDF | Problema y objetivos, pp. 2–3; decisiones D-01 a D-12, pp. 4–5; contextos y componentes, pp. 8–14; despliegue, pp. 15–16; ASR, pp. 17–36 |
| **Caso Solventa MISW4501-2026**, suministrado como `enunciados-proyecto.pdf` | Contexto de negocio, pp. 3–5; integraciones y recorridos, pp. 8–9; canales y atributos de calidad |
| [Servicios y pruebas](https://github.com/Migue765/backend-solventa/tree/f119ee3db8a5813d93ddcfab8eabfcaa4147ef25/services) | Fuente de verdad de los contratos y secuencias implementados |
| [Contratos OpenAPI](https://github.com/Migue765/backend-solventa/tree/f119ee3db8a5813d93ddcfab8eabfcaa4147ef25/contracts/openapi) | Contratos versionados disponibles; algunas rutas/campos del código aún no están reflejados allí |
| [Terraform](https://github.com/Migue765/backend-solventa/tree/f119ee3db8a5813d93ddcfab8eabfcaa4147ef25/terraform) y [Kubernetes](https://github.com/Migue765/backend-solventa/tree/f119ee3db8a5813d93ddcfab8eabfcaa4147ef25/deploy/k8s) | Infraestructura declarada, no evidencia de recursos aplicados |

Los PDF describen la **arquitectura objetivo**. Cuando difieren del código, la Wiki explicita el alcance real y la brecha en vez de presentar el diseño futuro como ya construido.
