# Documentación

| Archivo | Responde |
|---|---|
| `producto/funcionalidades.md` | ¿Qué hace la app? |
| `producto/ideas.md` | ¿Qué falta investigar o decidir? |
| `arquitectura/area-tecnica.md` | ¿Con qué se construye y por qué? |
| `plan/plan-de-implementacion.md` | ¿En qué orden? |
| `plan/fase-1a.md` | ¿Qué sigue ahora? |
| `decisiones/` | ¿Por qué se eligió esto? |
| `aprendizaje/metas.md` | ¿Qué quiero aprender y cómo? |
| `agentes.md` | ¿Qué agente hace cada cosa y cuándo se detiene? |
| `turno-nocturno.md` | ¿Qué pueden hacer los agentes de noche? |
| `investigacion/` | ¿Qué datos respaldan las decisiones? |
| [`aprendizaje/como-ensenarme.md`](aprendizaje/como-ensenarme.md) | ¿Cómo me dan una lección los agentes? |
| `aprendizaje/plantilla-concepto.md` | ¿De verdad entendí este concepto? |
| `aprendizaje/dominio.md` | ¿Qué ya sé y no necesita lección? |
| `aprendizaje/recursos.md` | ¿Qué curso o lectura toca en este issue? |
| `prompts/` | Prompts reutilizables para agentes |
| `bitacora.md` | ¿Qué pasó en cada sesión? |

## Reglas
1. Cada dato vive en un solo archivo; los demás lo enlazan.
2. Una idea nueva entra a `ideas.md`. Pasa a `funcionalidades.md` cuando se decide construirla.
3. La documentación cambia en el mismo PR que el código.
4. Una decisión que cambia no se borra: se marca como reemplazada y se crea otra.
5. Este repo es público. Sin contraseñas, tokens, datos financieros reales, direcciones IP ni detalles de seguridad del servidor. Lo personal vive en un repo privado aparte.

## De una idea al código
1. **Feature:** qué puede hacer el usuario y sus reglas de negocio, sin hablar de controladores ni tablas.
2. **Diseño técnico:** datos, endpoints, errores y seguridad.
3. **Issues:** unidades independientes de trabajo, cada una con criterios de aceptación.
