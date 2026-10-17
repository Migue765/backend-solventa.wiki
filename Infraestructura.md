# Infraestructura

[Inicio](Home) · [Cotización](API-COTIZACION) · [Identidad](API-IDENTIDAD) · [BFF Web](API-BFF-WEB) · [BFF Móvil](API-BFF-MOVIL)

## Contexto y alcance

La arquitectura v7.0 propone AWS, separación por dominios, defensa en profundidad, despliegue multi-AZ y recuperación multirregional. Esta página distingue ese objetivo de lo **declarado en Terraform y Kubernetes** en [`f119ee3`](https://github.com/Migue765/backend-solventa/tree/f119ee3db8a5813d93ddcfab8eabfcaa4147ef25). No se inspeccionó el estado de AWS.

## Topología declarada

```mermaid
flowchart LR
    Web[Cliente Web] --> GW[HTTP API Gateway]
    Movil[Cliente Movil] --> GW
    GW --> JWT[Authorizer JWT]
    GW --> VL[VPC Link]
    VL --> ALB[ALB interno]
    ALB --> BW[BFF Web en EKS]
    ALB --> BM[BFF Movil en EKS]
    ALB --> C[Cotizacion en EKS]
    ALB --> I[Identidad en EKS]
    BW --> I
    BM --> I
    BW --> C
    I --> DBI[Datos de identidad en PostgreSQL]
    I --> R[Redis para limite de intentos]
    C --> DBC[Datos de cotizacion en PostgreSQL]
    SM[Secrets Manager y KMS] -.-> I
    SM -.-> C
    S3[S3 versionado y Object Lock]
    SNS[SNS a SQS y DLQ]
    C -.-> O[Outbox en base de datos]
    O -. Publicador pendiente .-> SNS
```

Las rutas internas entre BFF y servicios usan DNS de Kubernetes. Los BFF no tienen base de datos ni son dueños de las credenciales. PostgreSQL se aprovisiona mediante una instancia RDS compartida a nivel de infraestructura; la propiedad lógica de los datos permanece separada. `DB_SCHEMA` permite aislar Identidad. No se debe interpretar el diagrama como dos instancias RDS independientes.

## Componentes

| Componente | Declaración y responsabilidad |
|---|---|
| Red | VPC y subredes en dos zonas; ALB interno y workloads en subredes privadas |
| HTTP API Gateway | Fachada pública, authorizer JWT, CORS y throttling |
| VPC Link + ALB | Ingreso privado y selección de servicio por ruta |
| EKS | Cuatro workloads: `cotizacion`, `identidad`, `bff-web`, `bff-movil` |
| Contenedores | Puerto `8080`, gunicorn, usuario no privilegiado, sin escalamiento de privilegios |
| Disponibilidad de pods | Dos réplicas declaradas, RollingUpdate, probes `/ping`, PDB y HPA de 2 a 4 réplicas |
| Base de datos | `rds-postgres` conectado en el entorno primario; `multi_az` es `false` por defecto en ese módulo |
| Redis | Límite de intentos de Identidad compartido entre réplicas; no almacén de sesiones BFF |
| KMS y Secrets Manager | Cifrado y secretos de base de datos, Redis y firma JWT; acceso mediante IAM/IRSA |
| S3 | Evidencias con bloqueo de acceso público, cifrado, versionado y Object Lock; valores por defecto: `GOVERNANCE`, 1 día |
| Mensajería | SNS, SQS y DLQ declarados; no hay un publicador de outbox implementado en los servicios examinados |
| CI/CD | ECR, CodeBuild y CodePipeline por servicio; migraciones para Identidad y Cotización, no para BFF |

La región predeterminada del entorno `prod/primary` es `us-east-2`. Los tamaños, cuotas y políticas son parámetros: el nombre `prod` no demuestra por sí mismo alta disponibilidad ni validación de los ASR.

## Enrutamiento público

| Ruta o patrón | Destino según la configuración de referencia | Autenticación de Gateway |
|---|---|---|
| `POST /v1/usuarios` | BFF Web → Identidad | Pública |
| `POST /v1/sesiones` y `POST /v1/sesiones/renovar` | BFF Web → Identidad | Pública |
| Otras `/v1/sesiones*` | BFF Web | JWT |
| `/v1/productos-seguro*` | BFF Web → Cotización | JWT |
| `/v1/solicitudes-cotizacion*` | BFF Web → Cotización | JWT |
| `POST /movil/v1/usuarios`, `/movil/v1/sesiones`, `/movil/v1/sesiones/renovar` | BFF Móvil → Identidad | Pública |
| Otras `/movil/*` | BFF Móvil | JWT |
| `GET /.well-known/openid-configuration`, `GET /.well-known/jwks.json` | Identidad | Pública |
| `POST /v1/cotizaciones` | Cotización, acción por defecto del ALB | JWT en el proxy `/v1/*` |
| `GET /v1/destinos-viaje` | Cotización por defecto del ALB | JWT |
| `GET /ping` | Cotización por defecto del ALB en el Terraform de referencia | Pública |
| `/oauth/token`, `/oauth/revoke` | Solo interfaz interna de Identidad; no hay ruta pública declarada | No aplica |

**Particularidad:** el BFF Web implementa `/v1/destinos-viaje`, pero el patrón de listener no lo incluye: el mismo path público llega directamente a Cotización según estos valores. Documentar una ruta del BFF no significa que el ALB ya la dirija a ese BFF. Los patrones `/v1/clientes/*` tampoco prueban que exista una operación implementada.

`/ping` de cada pod es una comprobación del proceso, no un chequeo profundo de base de datos, Redis o servicios dependientes. Los README operativos contienen una nota histórica sobre un ping respondido por el Gateway; se debe verificar el ambiente real, pues el Terraform de referencia lo integra con el ALB.

## Contrato transversal de ingreso

Las rutas de negocio son las documentadas en cada servicio, no APIs adicionales de infraestructura.

| Elemento | Comportamiento declarado |
|---|---|
| JWT | RS256; emisor `JWT_ISSUER`, audiencia `solventa-api` por defecto |
| Doble validación | Gateway valida JWT; BFF vuelve a validar firma, emisor, audiencia, vencimiento y `client_id` del canal |
| Claves públicas | Identidad publica JWKS; BFF mantiene caché de 600 s, con recarga limitada ante `kid` desconocido |
| Canal | `web` o `movil`; un token de un canal no debe usarse en el otro |
| Correlación | `X-Correlation-ID`; BFF e Identidad validan UUID o generan uno nuevo |
| CORS | Lo resuelve Gateway; métodos GET, POST, PUT, DELETE, OPTIONS; sin cookies/credenciales CORS |
| Throttling general | 50 solicitudes/s y burst 100 por defecto |
| Autenticación/registro | 5 solicitudes/s y burst 10 por ruta por defecto; además límite por correo en Identidad |
| Errores del perímetro | Los errores emitidos por Gateway/ALB no necesariamente tienen el formato `application/problem+json` de los servicios |

```mermaid
sequenceDiagram
    actor Cliente
    participant G as API Gateway
    participant I as Identidad JWKS
    participant L as VPC Link y ALB
    participant B as BFF del canal
    participant S as Servicio de dominio
    Cliente->>G: Request protegido con Bearer JWT
    opt Claves no disponibles en cache
        G->>I: Discovery y JWKS publicos
        I-->>G: Claves publicas
    end
    G->>G: Verificar JWT
    alt Token rechazado en Gateway
        G-->>Cliente: Error del perimetro
    else Token aceptado
        G->>L: HTTP proxy privado
        L->>B: Ruta del canal
        B->>B: Verificar JWT y client_id
        B->>S: Llamada interna con identidad derivada
        S-->>B: Resultado del dominio
        B-->>Cliente: Contrato del canal via ALB y Gateway
    end
```

## Datos y procesos durables

Cotización guarda solicitudes, cálculos, coberturas, instantáneas, selecciones, suscripciones y estado inicial de saga. Los registros de outbox se guardan con sus cambios de negocio. **Persistir un outbox no equivale a haber publicado el evento, exportado a S3 ni completado una saga.**

Identidad conserva usuarios y hashes de refresh tokens. Revocar un refresh token revoca su familia, **no invalida de inmediato JWT de acceso ya emitidos**: permanecen utilizables hasta su vencimiento si las demás validaciones se cumplen.

No incluir contraseñas, claves JWT, secretos RDS, tokens ni información personal real en esta Wiki, ejemplos, logs o archivos versionados.

## Arquitectura objetivo frente a implementación

| Objetivo del PDF | Situación verificable en el repositorio |
|---|---|
| Contextos delimitados y datos propios (D-01/D-02) | Estructura por servicio y separación de capas; solo cuatro servicios HTTP implementados |
| BFF por canal (D-05) | Web y móvil implementados; socios pendiente |
| Perfil independiente, consentimiento y Open Finance (D-06) | Proveedores simulados en Cotización; no HTTP de Perfilamiento ni integración real |
| Saga durable de emisión (ASR-EMI-01) | Decisión y estado inicial persistidos; pago, firma, emisión y compensaciones pendientes |
| Auditoría inmutable y WORM (ASR-AUD-01) | Instantánea/hash y outbox en BD; bucket con Object Lock declarado; exportación/verificación extremo a extremo no demostradas |
| Multi-AZ y Warm Standby (D-10, ASR-REC-01) | Red en dos AZ y distribución de pods; RDS por defecto sin Multi-AZ; no entorno secundario implementado |
| WAF, observabilidad centralizada, GitOps e imágenes firmadas | Objetivos del diseño; no se afirman operativos por existir en el PDF |
| Cluster Autoscaling coordinado (D-11) | HPA y rangos de nodos declarados; no se demuestra un controlador de escalamiento de nodos instalado |
| Entrega al menos una vez, consumidores idempotentes (D-04) | SNS/SQS/DLQ declarados y outbox local; publicador y consumidores de negocio pendientes |

## Objetivos de calidad, no resultados medidos

El PDF fija p95 de cotización de hasta 250 ms en el escenario de elasticidad y crecimiento de 500 a 50.000 cotizaciones/minuto; existe un guion k6 en Cotización. También plantea recuperación regional de hasta 5 minutos, revocación de consentimiento en hasta 5 minutos y convergencia de emisión en 60 segundos. **Son objetivos por validar**, no garantías deducibles de los manifiestos.

## Operación

La URL pública se obtiene con `terraform output -raw api_endpoint` sobre el estado autorizado del ambiente. No se requiere ni se ejecuta `terraform apply` para leer esta documentación.

Las migraciones de Identidad y Cotización son previas al rollout; no se ejecutan automáticamente al arrancar el contenedor. Los secretos Kubernetes que se copian manualmente desde Secrets Manager requieren sincronización ante rotación. Los BFF no llevan migraciones.

## Fuentes

- Documento de arquitectura v7.0: decisiones D-01 a D-12 (pp. 4–5), componentes (pp. 8–14), despliegue (pp. 15–16), ASR de integridad, resiliencia y auditoría (pp. 17–36).
- Caso Solventa: integraciones y recorridos (pp. 8–9), atributos de calidad y restricciones.
- [Entorno primario Terraform](https://github.com/Migue765/backend-solventa/tree/f119ee3db8a5813d93ddcfab8eabfcaa4147ef25/terraform/environments/prod/primary).
- [Gateway y listener](https://github.com/Migue765/backend-solventa/tree/f119ee3db8a5813d93ddcfab8eabfcaa4147ef25/terraform/modules/api-gateway).
- [Manifiestos y guías operativas](https://github.com/Migue765/backend-solventa/tree/f119ee3db8a5813d93ddcfab8eabfcaa4147ef25/deploy/k8s).
