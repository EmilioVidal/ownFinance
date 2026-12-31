# Área Técnica

Tecnologías del proyecto, cómo se usan y por qué.

### Repositorio

Monorepo desde el primer commit: `apps/api`, `apps/web`, `docs/`, y después `services/` (Go) e `infra/` (Terraform y Kubernetes).

### Entornos

| Entorno | Dónde | Uso |
|---|---|---|
| Desarrollo | Mac (ARM) | Programar y probar |
| Staging | HP Pavilion con Linux (x86, 16 GB) | Rama `staging`, datos ficticios; en Fase 4, práctica con k3s |
| Agentes | Máquina virtual en la HP | Orca y staging, aislados de los datos reales |
| Personal | La misma HP, fuera de la máquina virtual | Rama `main`, datos reales, acceso por Tailscale. Solo hasta que exista OCI |
| Producción | OCI (ARM) | Rama `main`, desde Fase 2 |

Flujo de ramas y despliegue: decisión 0004.

### Backend

**API principal: Node.js + TypeScript**

- CRUD de transacciones, tarjetas, plan de ahorro, inversiones (v1), multi-divisa, estadísticas
- Autenticación y autorización (JWT)
- **Propuesta, se confirma en el issue 3:** organizar el código por módulos (por ejemplo, cuentas o movimientos), cada uno con `routes` (recibe la petición), `service` (reglas de negocio) y `repository` (acceso a datos)

**Microservicios: Go**

- Justificados específicamente donde la concurrencia aporta valor real:
  - Exportación de datos (generación asíncrona de Excel/CSV)
  - Notificaciones (tarjetas: fecha de corte, fecha límite, límite de gasto)
  - Fetch de precios de inversiones (v2) y tasas de cambio (multi-divisa), con manejo de rate limiting hacia APIs externas

**Autenticación — JWT con criptografía asimétrica (RS256/ES256)**

- Ver la decisión 0002
- La API principal (Node.js) firma los JWT con una clave privada tras autenticar al usuario
  - Los microservicios en Go reciben únicamente la clave pública (como configuración del servicio) y la usan solo para verificar la firma
  - Cada servicio (Node y Go) valida el JWT de forma independiente antes de procesar la petición
  - Práctica obligatoria desde Fase 1a: la clave privada nunca debe imprimirse en logs ante errores no manejados — usar un logger estructurado con redacción explícita de campos sensibles (ej. pino con `redact`), no console.log/error genérico que vuelque el contexto completo del error
  - Se evalúa un Service Mesh (Istio/Linkerd) con mTLS como posible extensión futura (v2), no como requisito inicial
  - Token de acceso de corta duración; refresh token rotatorio y revocable en cookie `HttpOnly`, `Secure`, `SameSite`
  - Límite de intentos de login desde Fase 1a, en la API; en Fase 2 pasa a Redis

**Base de datos y caché**

- PostgreSQL: esquema relacional principal
- Los montos nunca se guardan como punto flotante; usar un tipo decimal exacto o enteros en la unidad mínima
- Respaldo automático fuera del servidor y prueba de restauración antes de capturar datos reales
- Redis: cola de trabajos para los servicios asíncronos (exportación, notificaciones, fetch de precios) y rate limiting de APIs externas y propias

### Infraestructura y hosting

**OCI (Oracle Cloud Infrastructure)**

- Fase 2: máquina virtual Ampere dentro del Always Free tier, creada con Terraform, con todos los servicios en Docker Compose (decisión 0006)

- Fase 4, opcional: cluster de Kubernetes (OKE, cluster básico) para los mismos servicios

- Tanto el backend como el frontend (React compilado a estáticos, servido vía Nginx) corren como contenedores en el mismo entorno, sin usar un hosting externo separado para el frontend

- Terraform para aprovisionar la topología de red (VCN) y los recursos de cómputo

  **Capacidad:** desde junio de 2026 el Always Free de Ampere A1 es de 2 OCPU y 12 GB en total (antes 4 y 24). Hay que medir el consumo en la HP antes de decidir qué cabe; Prometheus, Grafana y Vault podrían quedarse solo en staging. Al terminar la prueba de OCI, exceder el límite puede deshabilitar las instancias. Fuentes: https://infoq.com/news/2026/07/oracle-cloud-free-tier-limits/ y https://docs.oracle.com/en-us/iaas/Content/FreeTier/resourceref.htm

  **Instancias inactivas:** Oracle puede reclamar una instancia Always Free si durante 7 días la CPU (percentil 95) y la red se usan menos de 20%; en las A1, como la de este proyecto, también cuenta la memoria menor a 20%. **Pendiente antes de la Fase 2:** decidir cómo se maneja. Mínimo: respaldos fuera de OCI y poder reconstruir la instancia con Terraform. Fuente, consultada el 2026-12-31: https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm

  Nota técnica: el Always Free tier de OCI usa instancias ARM64 (Ampere). Las imágenes Docker (Go y Node.js) deben compilarse explícitamente para esa arquitectura, o usar builds multi-arch (docker buildx) si se quiere compatibilidad también con x86 para desarrollo local.

**Dominio y exposición pública**

- Dominio: propio de bajo costo como opción principal. eu.org es gratuito, pero la aprobación es manual y hay solicitudes con años en espera; se puede pedir desde ahora sin depender de él
- HTTPS desde Fase 2 con un proxy inverso y Let's Encrypt. Lo siguiente aplica a la Fase 4, con Kubernetes:
- OCI Flexible Load Balancer (10 Mbps, incluido gratis y de forma permanente en el Always Free tier) recibe el tráfico externo, con terminación SSL
- Ingress / Gateway API dentro de OKE: enruta a la API principal o a los microservicios. No reemplaza la validación de JWT en cada servicio
- cert-manager + Let's Encrypt para emisión y renovación automática de certificados TLS (requisito obligatorio para que la PWA funcione: service worker, manifest e instalación dependen de HTTPS)

**Registro de imágenes Docker (container registry)**

- No relacionado con contenido/imágenes del usuario — es donde se almacenan las imágenes de Docker (paquetes de código + entorno de ejecución) que cada entorno descarga para correr los servicios
- GitHub Container Registry (gratis) o el registro propio de OCI, alimentado automáticamente por el pipeline de CI/CD

**AWS**

- Uso enfocado en práctica de Terraform/IaC multi-cloud, no como hosting permanente (EKS no tiene tier gratuito real, y las cuentas nuevas reciben créditos con vencimiento en lugar de los 12 meses gratis de antes)
- Se levanta puntualmente para demostrar/practicar aprovisionamiento, se apaga cuando no está en uso activo, evitando costos recurrentes

### Frontend

React + TypeScript + Vite, empaquetado como Progressive Web App (vite-plugin-pwa) para instalación vía Safari en iOS sin pasar por App Store. Manifest, service worker y estrategias de cache offline como parte del aprendizaje, entendiendo las limitaciones específicas de iOS (push solo con la app instalada en pantalla de inicio, sin background sync, posible desalojo de cache por inactividad).

**Propuesta, se confirma en el issue 8:** organizar el código por features: cada función de la app agrupa sus componentes, estado y llamadas a la API.
