# 0005: Repositorio público

- Estado: aceptada
- Fecha: 2026-12-29

## Problema
El proyecto debe servir de portafolio y practicar un flujo con ramas protegidas, sin exponer información personal.

## Opciones
1. Privado hasta terminar la Fase 1a: más margen de error, pero sin protección de ramas en el plan gratuito.
2. Público desde el inicio, con lo personal en un repo privado aparte.

## Decisión
Opción 2.

## Consecuencias
- Todo commit se trata como permanente: borrar un archivo no lo quita del historial.
- Un secreto publicado se considera comprometido y se reemplaza, no solo se borra.
- Se activan el escaneo de secretos y el bloqueo de push con secretos.
- El diseño de seguridad no depende de que el código sea secreto.
