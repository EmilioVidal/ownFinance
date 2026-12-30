# 0004: Ramas staging y main, y sus entornos

- Estado: aceptada
- Fecha: 2026-12-29

## Problema
Hace falta un lugar para probar sin arriesgar la versión con datos reales, y se quiere practicar un flujo con entorno de pruebas.

## Opciones
1. Solo `main` con ramas cortas: más simple y suficiente para una persona, pero no practica la promoción entre entornos.
2. `staging` y `main`, cada una con su entorno.

## Decisión
Opción 2.

| Rama | Entorno | Datos |
|---|---|---|
| `tipo/numero-descripcion` | Mac | Ficticios |
| `staging` | HP, stack de pruebas | Ficticios |
| `main` | HP, stack personal; OCI desde Fase 2 | Reales |

En la HP, staging vive en la misma máquina virtual que los agentes y la versión personal queda fuera de ella. Son dos stacks de Docker Compose separados: distinta base de datos, secretos, puertos y volúmenes. Los datos reales nunca se copian a staging.

## Flujo
1. Crear la rama desde `staging`. Ejemplo: `feat/6-cuentas`.
2. PR hacia `staging`. Con CI en verde se fusiona con **squash**: los agentes en issues de revisión normal, Emilio en los de revisión profunda.
3. Desplegar staging y probar los criterios del issue.
4. PR de `staging` a `main`, que solo aprueba Emilio. Se fusiona con **merge commit**, no squash, para que las ramas no diverjan.
5. Respaldar la base de datos y desplegar `main`.

Urgencia: la rama sale de `main`, vuelve a `main` por PR y después `main` se integra en `staging`.

## Consecuencias
- Cada cambio pasa por dos PR.
- Las migraciones se prueban en staging antes de tocar datos reales.
- En la Fase 1a el despliegue es un comando manual en la HP. No se usa la HP como runner de GitHub Actions en un repo público.
- Los agentes abren PR con una cuenta de GitHub propia. Así `main` puede exigir la aprobación de Emilio. En `staging` la distinción entre revisión normal y profunda es una regla, no un candado; el riesgo se acepta porque ahí solo hay datos ficticios.
- La protección de ramas de GitHub requiere repo público, o un plan de pago si es privado.

## Fuentes
- https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches
