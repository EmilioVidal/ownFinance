# 0006: Publicar con una máquina virtual antes de Kubernetes

- Estado: aceptada
- Fecha: 2026-12-29

## Problema
El plan original no publicaba la app hasta tener Kubernetes. Eso retrasa la app en uso y mezcla dos aprendizajes grandes.

## Opciones
1. Publicar directo en Kubernetes: más tecnología a la vez, más tiempo sin app pública.
2. Publicar en una máquina virtual de OCI con Docker Compose y Terraform; Kubernetes después.

## Decisión
Opción 2. Docker, CI, nube y Terraform van a la mitad del plan. Kubernetes, Network Policies y Vault pasan a la Fase 4 como opcionales. Se hacen por aprendizaje, no porque la app los necesite.

La seguridad de la aplicación va desde la Fase 1a, con un laboratorio ligado a cada issue delicado.

## Consecuencias
- La app pública llega antes y con menos piezas que mantener.
- El consumo se acomoda mejor al límite gratuito de OCI.
- Los servicios en Go conviven en Compose hasta la Fase 4.
- Habrá una migración a Kubernetes si se decide hacerla.
