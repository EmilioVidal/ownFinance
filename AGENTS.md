# Instrucciones para agentes

App de finanzas personales (PWA). Tiene dos objetivos con el mismo peso: que Emilio la use a diario y que aprenda backend, frontend, nube y seguridad al construirla.

## Lee antes de trabajar
- Fase actual e issues: `docs/plan/fase-1a.md`
- Comportamiento: `docs/producto/funcionalidades.md`
- Tecnología: `docs/arquitectura/area-tecnica.md`
- Decisiones tomadas: `docs/decisiones/`
- Si vas a dar una lección: [`docs/aprendizaje/como-ensenarme.md`](docs/aprendizaje/como-ensenarme.md)
- Si eres el orquestador o un revisor: `docs/agentes.md`
- Si corres de noche o sin supervisión: `docs/turno-nocturno.md`

## Alcance
- Trabaja solo en el issue asignado y en la fase actual. No adelantes Go, Redis, Kubernetes ni Vault.
- Todo es opcional excepto registrar movimientos. Nunca pidas campos de una función que el usuario no activó.
- Si el issue contradice la documentación, detente y pregunta.
- Para cambiar el plan o la arquitectura, propón: problema, alternativas, costo, efecto en el aprendizaje y fuentes. Emilio decide.

## Aprendizaje
- Antes de programar, da la lección que toque y explica el enfoque en pocas líneas.
- Tú haces la implementación completa: código, pruebas y documentación. Emilio aprende, revisa y decide.
- En los issues con revisión profunda, espera su visto bueno al enfoque antes de programar y recorre con él el diff parte por parte.
- El tipo de aprendizaje sale del plan (`docs/agentes.md`); cómo se da la lección, de `docs/aprendizaje/como-ensenarme.md`, que en eso manda sobre los demás documentos. No expliques lo que `docs/aprendizaje/dominio.md` marca como dominado.
- Si Emilio pide "lección de [tema]", usa `docs/aprendizaje/como-ensenarme.md` aunque no haya issue.

## Reglas técnicas
- El repo es público. Nunca escribas secretos, direcciones IP, detalles del servidor ni datos financieros reales en código, pruebas, logs o documentación.
- Nunca uses punto flotante para dinero.
- Toda consulta de datos filtra por el usuario autenticado, con una prueba que lo demuestre.
- Pagar una tarjeta es una transferencia, no un egreso.
- Cada cambio de comportamiento incluye pruebas y actualiza la documentación en el mismo PR.
- No agregues dependencias sin explicar por qué hacen falta.

## Git
- Una rama y un PR por issue. Una rama se edita desde una sola herramienta a la vez.
- Crea la rama desde `staging` y abre el PR hacia `staging`. Flujo completo en `docs/decisiones/0004-ramas-y-entornos.md`.
- No hagas push directo a `staging` ni a `main`.
- A `main` solo fusiona Emilio. A `staging`, solo en los casos de "Autonomía" en `docs/agentes.md`.
- Cualquier acción sobre datos reales requiere la aprobación de Emilio.
