# Plan de Implementación por Fases

El plan puede cambiar si el cambio se justifica en `docs/decisiones/`. No se empieza una fase sin terminar la anterior. Al cerrar cada una se actualiza el README con captura, diagrama y decisiones.

## Fase 1a: Núcleo usable
**Termina cuando** Emilio registra sus movimientos reales desde el celular durante dos semanas.

- Ramas `staging` y `main` con entornos separados (decisión 0004)
- Monorepo; API en Node.js + TypeScript; PostgreSQL; PWA en React + TypeScript + Vite
- Usuarios por invitación; JWT asimétrico; límite de intentos de login
- Cuentas con saldo; ingresos, egresos y transferencias
- Estadísticas básicas: Salud financiera general, Gasto y Detalle
- CI: build + lint + tests + SAST (Semgrep) + análisis de dependencias
- Secretos en `.env`, nunca en el repo
- Logs estructurados sin datos sensibles y healthcheck
- STRIDE de la API y la base de datos, con un laboratorio de seguridad por issue delicado
- Despliegue con Docker Compose en la HP, acceso por Tailscale y respaldos probados
- Deseable, sin bloquear el cierre: registrar sin conexión

## Fase 1b: Tarjetas y ahorro
- Tarjetas: corte, fecha límite y límite propuesto; avisos dentro de la app
- Suscripciones recurrentes
- Plan de Ahorro y metas con plazo, con sus estadísticas

## Fase 2: Publicar y nube
**Termina cuando** la app corre en internet con HTTPS y se puede reconstruir desde cero con el código del repo.

- Imágenes multi-arquitectura (ARM y x86), escaneo con Trivy y GitHub Container Registry
- Máquina virtual en OCI creada con Terraform; despliegue con Docker Compose
- Dominio y HTTPS
- Despliegue automático a staging; a producción, con aprobación
- Go: servicio de Exportación, con Redis como cola y para rate limiting
- CI separado por servicio (path filtering), con Semgrep también en Go
- Cada servicio verifica el JWT con la clave pública
- Monitoreo básico: disponibilidad, errores y espacio en disco
- STRIDE del despliegue público y de la comunicación con Go
- Antes de invitar a conocidos: aviso de privacidad, recuperación de cuenta y borrado de datos

## Fase 3: Funciones opcionales
- Inversiones (manual) y sus estadísticas
- Multi-divisa (manual o sin registrar)
- Notificaciones en Go: push, con correo y avisos en la app como respaldo

## Fase 4: Kubernetes y DevSecOps (opcional)
Se decide al llegar, según las metas de aprendizaje de ese momento.

- Kubernetes primero en la HP con k3s; después, si cabe, en OCI OKE
- Migración a Kubernetes Secrets. **Base64 no es cifrado:** ordena la configuración, no la protege como Vault
- Network Policies
- Vault: cifrado, rotación y auditoría de secretos
- Prometheus y Grafana, con logs unificados entre Node.js y Go
- Repetir STRIDE sobre el sistema completo

## Fase 5: Extensiones
- Integraciones externas en Go: precios y tipos de cambio
- Registro rápido con Atajos y tokens personales
- Exportación a PDF
- Terraform en AWS como práctica

## Cambios respecto al plan original

| Cambio | Motivo |
|---|---|
| Cuentas y transferencias en 1a | Evita contar doble el pago de tarjetas; agregarlo después obligaría a migrar datos |
| Monorepo de Fase 2 a 1a | Se decide al crear el repo |
| Análisis de dependencias de Fase 4 a 1a | Revisa archivos de dependencias; no necesita imágenes construidas |
| Trivy de Fase 4 a 2 | Conviene escanear desde que se publican imágenes |
| Límite de login en 1a | No puede esperar a Redis |
| Logs y healthcheck en 1a | Son baratos al inicio y necesarios para operar en la HP |
| HP con staging y versión personal separadas | Permite usar la app antes y practicar un entorno de pruebas sin arriesgar datos reales |
| Suscripciones en 1b | Estaban en Funcionalidades, pero en ninguna fase |
| Avisos dentro de la app en 1b | Dan utilidad a las fechas de corte sin esperar al servicio de Go |
| Publicar en una máquina virtual en Fase 2; Kubernetes y Vault a Fase 4 | Tener la app en uso antes y separar dos aprendizajes grandes (decisión 0006) |
| Un laboratorio de seguridad por issue delicado | Aprender seguridad mientras se construye, no al final |
