# Metas de Aprendizaje Técnico

Además de aprender, el proyecto sirve como portafolio y acompaña la preparación de certificaciones.

- Ingeniería Backend Concurrente: Dominio del modelo de memoria de Go, punteros e interfaces, aplicando goroutines y canales en los microservicios de exportación de datos y notificaciones. API principal en TypeScript/Node.js, evaluando el uso de cada lenguaje según las necesidades de concurrencia de cada servicio.

- Rendimiento y Almacenamiento: Diseño de esquemas relacionales en PostgreSQL. Uso de Redis como cola de trabajos para los servicios asíncronos (exportación, notificaciones de tarjetas, fetch de precios de inversiones) y para rate limiting de APIs externas (tipo de cambio, precios de mercado) y propias.

- Contenerización Segura (Docker): Creación de imágenes eficientes mediante multi-stage builds, ejecución de contenedores sin privilegios (rootless) y empaquetado de todos los servicios del proyecto.

- Orquestación Avanzada (Kubernetes, opcional en Fase 4): Despliegue multi-servicio justificando el uso de Service Discovery, Ingress controllers, Network Policies para aislamiento de tráfico, y gestión de ConfigMaps y Secrets.

- Seguridad Continua (DevSecOps): Aplicación práctica de la metodología STRIDE, cifrado de datos financieros, y gestión centralizada de secretos mediante OCI Vault o HashiCorp Vault.

- Automatización de CI/CD: Construcción de pipelines en GitHub Actions que impidan integraciones si fallan las pruebas, ejecutando análisis estático de código (SAST), escaneo de vulnerabilidades en contenedores y despliegues automatizados.

- Autenticación y Autorización: Implementación de autenticación robusta (JWT, manejo seguro de sesiones/refresh tokens) con firma asimétrica: solo la API principal firma y cada servicio verifica con la clave pública. Control de acceso para garantizar que cada usuario solo pueda ver y exportar sus propios datos financieros.

- Observabilidad: Logging estructurado y centralizado entre servicios, healthchecks para Kubernetes (liveness/readiness probes), y métricas expuestas vía Prometheus con visualización en Grafana — necesario para monitorear un sistema multi-servicio en producción.

- Infraestructura como Código (IaC) y Nube: Aprovisionamiento inmutable de topologías de red (VCNs) y del cluster de Kubernetes en Oracle Cloud Infrastructure (OCI) como entorno principal y permanente, y de recursos equivalentes en AWS como práctica adicional de IaC multi-cloud, utilizando Terraform en ambos casos.

## Cómo se aprende

El objetivo no es solo terminar la app, sino poder explicar cada parte.

1. Antes de implementar: lección sobre un solo concepto, según [`como-ensenarme.md`](como-ensenarme.md).
2. Antes de una decisión grande: "asume que este plan falló; dime por qué y qué notaría demasiado tarde".
3. Antes del merge: preguntas sobre el diff, una a la vez y contestadas sin ver el código.
4. Una vez por semana: rehacer sin IA una pieza pequeña, o romper algo a propósito y diagnosticarlo.
5. Un curso o lectura por issue, según `recursos.md`.

**Por qué importa:** en un experimento con 52 programadores, quienes usaron IA obtuvieron 17% menos en la evaluación de lo aprendido. Los que delegaron todo quedaron entre los más bajos; los que generaron código y luego preguntaron hasta entenderlo conservaron más. Los subgrupos eran muy pequeños, así que es una pista, no una prueba. Los autores hicieron el trabajo en un programa de Anthropic. https://arxiv.org/abs/2601.20245

Las metas pueden cambiar si aparece algo mejor para aprender, con su justificación en `docs/decisiones/`.
