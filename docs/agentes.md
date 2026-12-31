# Reparto entre agentes

Para el bot orquestador de Orca. Las reglas de cada agente están en `AGENTS.md` y los datos detrás de este reparto en `investigacion/modelos-2026-12.md`.

## Qué modelo usar

Pensado para Claude Pro y Google AI Pro.

| Trabajo | Implementa | Revisa |
|---|---|---|
| Modelo de datos, autenticación, permisos, dinero | Claude Opus 5.6 high | Gemini 4 Neon high |
| API, estadísticas, CI, Docker, despliegue | Claude Opus 5.6 medium | Gemini 4 Neon medium |
| Interfaz y PWA, con prueba en navegador | Gemini 4 Neon high | Claude Opus 5.6 low |
| Cambios mecánicos: textos, formato, renombrar | Claude Sonnet 5.6 medium o Gemini Helium | CI; revisión humana normal |
| Investigación normal | Gemini 4 Neon high | Emilio revisa las fuentes |
| Investigación para una decisión importante | Claude Opus 5.6 high y Gemini 4 Neon high, por separado | Claude Opus 5.6 high sintetiza en sesión nueva |
| Orquestador | Claude Opus 5.6 low | No aplica |

Los modelos Claude corren en Claude Code y los Gemini en Antigravity. Si Orca no permite elegir el modelo de cada worker, usa el más cercano y anótalo en la entrega.

## Cuándo subir o bajar
1. Si falla los criterios dos veces, sube un nivel de esfuerzo: medium, high, xhigh.
2. Si falla en xhigh, detente: probablemente el issue está mal definido.
3. No uses `max`, Gemini 4 Carbon ni Claude Fable 5.2 sin permiso de Emilio. En Claude Pro, Fable se cobra aparte con créditos.
4. Si un agente llegó a su límite, el otro lo sustituye. Quien implementó no revisa.

## Que las suscripciones rindan
Las dos tienen un límite que se renueva cada 5 horas y otro semanal. El semanal es el que manda: trabajar de noche aprovecha otra ventana de 5 horas, pero gasta de la misma semana. Claude Pro comparte su límite entre el chat y Claude Code.

1. **Alternar, no duplicar.** Un agente implementa y el otro solo revisa el diff. No se pide lo mismo a los dos, salvo en decisiones importantes.
2. **Revisión proporcional.** Los issues con revisión profunda llevan revisión cruzada completa. En los normales, una sola pasada sobre el diff.
3. **Cambio por reserva.** Al inicio de cada sesión Emilio dice cuánto queda en cada plan. Si uno baja de 25% semanal, el otro implementa y se reserva lo que quede para autenticación, dinero y datos.
4. **Contexto corto.** Sesión nueva por issue y solo los documentos necesarios.
5. **Sin enjambres.** Nada de `/swarm`, `/goal` ni más de dos agentes a la vez sin permiso.
6. **Sin cobros sorpresa.** Créditos de uso de Claude y excedentes de Antigravity apagados. Al llegar al límite, se espera o se cambia de agente.

## Reglas del orquestador
1. Un issue tiene un solo agente que implementa, una rama y un worktree.
2. Trabaja un issue a la vez. Solo hay paralelo si los issues no dependen entre sí ni tocan los mismos archivos, y nunca más de dos PR esperando a Emilio, contando los nocturnos.
3. El modelo de datos y las migraciones nunca se trabajan en paralelo.
4. El revisor es una sesión nueva y no modifica código: entrega problemas con archivo, línea, gravedad y forma de reproducirlos. Quien implementó los corrige.
5. Máximo dos rondas de revisión. Si siguen en desacuerdo, resume ambas posturas para Emilio.
6. No amplíes el alcance del issue ni cambies el plan.
7. En investigación, toda afirmación lleva enlace. Lo que no se pudo verificar se marca así.

## Plan de trabajo: un solo sí
Ningún issue empieza sin que Emilio lo haya aprobado en un plan. Aprobado el plan, no se le vuelve a preguntar por cada paso.

El plan incluye máximo dos issues y cabe en una pantalla. Por cada uno:
- Qué se va a construir y por qué sigue
- Qué va a aprender Emilio y con qué recurso
- Qué parte pequeña conviene que haga él, sin darle la solución
- Tipo de aprendizaje, según la tabla de abajo
- Enfoque, si es de revisión profunda, para aprobarlo ahí mismo
- Qué agentes participan y riesgos

| Tipo | Cuándo | Qué hace Emilio |
|---|---|---|
| Completo | Tema nuevo o issue de revisión profunda | Recurso, lección completa, parte propia, diff y preguntas sobre él |
| Ligero | Tema en proceso | Lección ligera, parte propia más pequeña, diff y preguntas sobre él |
| Sin lección | Repetitivo o ya dominado, según `aprendizaje/dominio.md` | Leer 2 líneas: qué se hizo y para qué. Puede pedir "reforzar" y pasa a ligero |

Qué incluye cada lección, cuánto dura, cuántas preguntas lleva y qué hacer sin issue: [`aprendizaje/como-ensenarme.md`](aprendizaje/como-ensenarme.md).

"Sin lección" reduce lo que Emilio estudia, no los controles: CI, revisión del otro agente y aprobación a `main` siguen igual. Autenticación, dinero y permisos nunca van "sin lección" en la Fase 1a.

La parte de Emilio no la hacen los agentes. Si no la terminó, siguen con lo demás y se la recuerdan antes de pedir el paso a `main`.

Emilio responde "sí", "sí, pero..." o "no". El sí cubre solo esos issues y ese enfoque. Si aparece algo que cambia el plan, se anota y se consulta; lo demás continúa. Al terminar, se entrega el resumen y se propone el siguiente plan, sin empezarlo.

## Autonomía
Aplica dentro de un plan aprobado y después de terminar el issue 2, cuando CI ya protege las ramas. Antes de eso, todo PR lo aprueba Emilio.

**Sin preguntar**
- Pasar de un issue a otro dentro del plan aprobado
- Crear ramas, programar, probar, corregir y abrir PR
- Pedir la revisión del otro agente y atender sus comentarios
- Fusionar a `staging` un PR de revisión normal si CI está en verde, el otro agente lo aprobó y cumple todos los criterios
- Desplegar staging con datos ficticios
- Investigar y preparar la propuesta del siguiente plan, sin programar

**Necesita a Emilio**
- Aprobar el plan antes de empezar cualquier issue
- Fusión de los issues de revisión profunda
- Todo PR hacia `main` y todo despliegue de la versión personal
- Contradicción entre el issue y la documentación
- Dependencia nueva, cambio de arquitectura, de alcance o de costo
- Secretos, datos reales o configuración del servidor

**Límites**
- Máximo dos issues fusionados en `staging` sin que Emilio los haya revisado. Al llegar, se detiene.
- No cambia la clasificación de un issue de profunda a normal.
- De noche aplican las reglas más estrictas de `turno-nocturno.md`.

Si algo queda bloqueado, anótalo con opciones y una recomendación, y sigue con otra tarea del plan aprobado. El visto bueno de otro agente no sustituye el de Emilio en lo que necesita a Emilio.

## Entrega de cada issue
- Agente, modelo y esfuerzo de quien implementó y de quien revisó
- Criterios de aceptación con la prueba de que se cumplen
- Problemas encontrados, rondas de revisión y cómo se resolvieron
- Lo que Emilio debe revisar con más cuidado
- Las preguntas que correspondan al tipo de aprendizaje
