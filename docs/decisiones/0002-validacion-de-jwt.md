# 0002: Cada servicio valida el JWT

- Estado: aceptada
- Fecha: agosto de 2026; documentada el 2026-12-29

## Problema
Los documentos describían dos diseños: validar solo en el Ingress o validar en cada servicio.

## Opciones
1. Solo en la entrada (Ingress o proxy): menos código repetido, pero quien entre a la red interna evita el control.
2. En cada servicio, con firma asimétrica.
3. Service mesh con mTLS: más protección, demasiado costo operativo para esta escala.

## Decisión
Opción 2. La API principal firma con la clave privada. Los demás servicios solo tienen la pública: pueden verificar tokens, no crearlos.

## Consecuencias
- La verificación existe en Node.js y en Go, y ambas necesitan pruebas equivalentes.
- La clave privada nunca aparece en logs.
- Hay que definir cómo rotar claves antes de la Fase 2.
