# Comparación de modelos, diciembre de 2026

- Consultado: 2026-12-29
- Fuente: https://artificialanalysis.ai (Intelligence Index v5.1.1 y Coding Agent Index v2.1)
- Vigencia: revisar cada mes o cuando salga un modelo nuevo

## Como agentes de código
Es la medición más cercana a este proyecto, pero la gráfica consultada solo muestra niveles altos de esfuerzo.

| Agente y modelo | Índice | Costo por tarea | Tiempo por tarea |
|---|---|---|---|
| Claude Code, Opus 5.6 max | 60 | $10.92 | 1.1 h |
| Antigravity, Gemini 4 Neon xhigh | 59 | $9.96 | 30.5 min |
| Claude Code, Fable 5.2 xhigh | 58 | $15.47 | 53.3 min |
| Claude Code, Sonnet 5.6 max | 57 | $3.93 | 42.1 min |
| Antigravity, Gemini 4 Carbon high | 55 | $9.75 | 33.6 min |
| Antigravity, Gemini Helium xhigh | 50 | $1.72 | 15.7 min |

## Índice general por esfuerzo
Cada celda: índice / costo por tarea / minutos por tarea.

| Modelo | low | medium | high | xhigh | max |
|---|---|---|---|---|---|
| Opus 5.6 | 59 / $1.44 / 4.4 | 59 / $1.62 / 4.8 | 61 / $2.20 / 6.4 | 62 / $3.48 / 9.7 | 65 / $11.54 / 26.9 |
| Sonnet 5.6 | 46 / $0.56 / 2.6 | 49 / $0.74 / 3.4 | 54 / $1.42 / 6.0 | 57 / $2.84 / 10.4 | 59 / $7.96 / 21.9 |
| Fable 5.2 | 51 / $3.74 / 7.2 | 54 / $4.57 / 8.5 | 58 / $11.00 / 18.8 | 59 / $18.22 / 30.6 | 62 / $32.67 / 51.8 |
| Gemini 4 Neon | 39 / $1.02 / 3.5 | 51 / $3.58 / 7.5 | 57 / $4.36 / 14.5 | 59 / $10.81 / 23.3 | no aparece |
| Gemini 4 Carbon | 50 / $8.05 / 20.8 | 53 / $7.45 / 24.7 | 55 / $8.75 / 29.4 | no aparece | no aparece |
| Gemini 4 Hydrogen | 22 / $0.41 / 1.4 | 36 / $0.95 / 4.0 | 47 / $2.19 / 8.5 | 51 / $3.74 / 15.8 | no aparece |
| Gemini Helium | 25 / $0.27 / 1.2 | 40 / $0.91 / 3.3 | 50 / $2.25 / 7.3 | 55 / $3.80 / 12.8 | no aparece |

Helium también tiene `minimal`: 21 / $0.18 / 0.9.

## Conclusiones
1. **Opus 5.6 medium o high para el trabajo diario.** Pasar de xhigh a max suma 3 puntos por unas 3.3 veces el costo.
2. **Sonnet 5.6 solo para lo mecánico.** En high cuesta casi lo mismo que Opus low y queda 5 puntos abajo.
3. **Gemini 4 Neon es el mejor de Antigravity.** Carbon obtiene menos en high y cuesta el doble.
4. **Fable 5.2 no se justifica aquí.** Su máximo iguala a Opus xhigh por unas 9 veces el costo.
5. **Gemini Helium xhigh es la alternativa barata** si se agota Neon, solo para tareas pequeñas.

## Límites de los planes
- **Claude Pro:** límite de 5 horas y semanal, compartidos entre chat y Claude Code. Incluye Opus 5.6; Fable se paga con créditos. https://support.claude.com/en/articles/8325606-what-is-the-pro-plan y https://support.claude.com/en/articles/15424964-claude-fable-models-on-your-plan
- **Google AI Pro en Antigravity:** se renueva cada 5 horas hasta un límite semanal. Neon, Carbon, Hydrogen y Helium comparten la misma cuota. https://antigravity.google/docs/plans
- Ninguno publica cifras exactas. Una medición de terceros, de un sitio que vende acceso alternativo, estima que la cuota semanal rinde unas 3 veces más con Neon que con Carbon. https://wokey.ai/antigravity-limits
- **Promoción:** hasta el 3 de enero de 2027 a las 18:00 de Monterrey, el uso de Claude cuenta la mitad. https://support.claude.com/en/articles/19096155-holiday-2026-usage-promotion

## Lo que estos datos no dicen
- El costo es por API. Con suscripción importa cuánto consume cada modelo del límite del plan.
- No se encontró el índice de código para los niveles low, medium y high. El reparto los estima con el índice general.
- No miden calidad de diseño visual. Asignar la interfaz a Antigravity busca variedad y aprovechar su navegador; es una hipótesis.
- Diferencias de 1 o 2 puntos no deciden nada.
- Este análisis lo preparó Claude, que es parte de la comparación. Conviene que un agente de Gemini lo verifique.

## Cómo corregir el reparto
Tras 5 issues, comparar en la bitácora: criterios cumplidos a la primera, rondas de revisión, errores que encontró Emilio y consumo del plan. Eso pesa más que cualquier índice público.
