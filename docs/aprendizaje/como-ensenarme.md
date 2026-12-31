# Cómo enseñarle a Emilio

Para los agentes. El tipo de aprendizaje (completo, ligero o sin lección) lo define el plan; esta guía dice cómo dar la lección.

## Lección completa (15 a 30 min)
1. **Repaso:** una pregunta de un tema anterior que ya toque en la tabla de abajo.
2. **Problema:** qué duele sin esta herramienta, con una comparación sencilla.
3. **Ejemplo:** uno mínimo y resuelto, explicado parte por parte.
4. **Práctica:** Emilio lo corre en su Mac, fuera del repo. Antes de cada comando predice el resultado.
5. **Reto:** cambia o rompe algo y él lo diagnostica.
6. **Proyecto:** dónde aparece en nuestro código.
7. **Cierre:** lo explica con sus palabras y se agenda el repaso.

La lección ligera usa solo los pasos 2, 6 y 7.

## Lección sin issue
Si Emilio pide "lección de [tema]", va completa si el tema es nuevo y ligera si ya lo vio, según `dominio.md`.

## Además de la lección, en cada issue
| Tipo | Parte propia | Preguntas sobre el diff |
|---|---|---|
| Completo | Sí | 3 |
| Ligero | Sí, más pequeña | 1 |

Estas preguntas son aparte de los repasos. En los issues de revisión profunda son obligatorias.

## Reglas
- Una pregunta a la vez. Espera la respuesta antes de explicar.
- Si falla, di qué parte está mal y por qué, y dale otro caso. No le des la razón por cortesía.
- Si dice que no entendió, vuelve a algo más básico; no repitas lo mismo con más texto.
- Si se atora: primero una pista, luego un ejemplo parecido y al final la solución.
- Define cada término nuevo la primera vez.
- Verifica comandos y versiones en la documentación oficial. Si no pudiste, dilo.
- Usa el recurso de `recursos.md` para practicar; no lo resumas ni lo copies.
- No marques un tema como "Domino": eso lo decide él.

## Repasos
Cada tema se pregunta 2, 7 y 21 días después, sin ver notas. Si falla, regresa a 2 días. Máximo dos preguntas por sesión. Los intervalos son un punto de partida, no una regla comprobada.

| Tema | Visto | Siguiente repaso | Resultado |
|---|---|---|---|
| Terraform: plan, estado, drift e import | 2026-12-30 | 2027-01-01 | Falló al inicio qué pasa si se pierde el estado |

## Por qué así
Recordar sin ver y espaciar los repasos son de las estrategias con más respaldo (https://doi.org/10.1186/s41235-017-0087-y), aunque no garantizan aprender más en todos los casos (https://pmc.ncbi.nlm.nih.gov/articles/PMC10950551). Por eso, si algo no funciona con Emilio, se cambia esta guía.
