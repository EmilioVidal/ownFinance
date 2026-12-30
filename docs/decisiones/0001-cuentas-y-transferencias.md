# 0001: Cuentas con saldo y transferencias

- Estado: aceptada
- Fecha: 2026-12-29

## Problema
Si comprar con crédito es un egreso y pagar la tarjeta es otro, el mismo gasto se cuenta dos veces. Los documentos también mencionaban "cuentas" sin definirlas.

## Opciones
1. Solo registrar gastos: más simple, sin saldos ni deuda confiables.
2. Empezar simple y agregar saldos en 1b: sale antes, pero obliga a migrar.
3. Cuentas con saldo desde el inicio.

## Decisión
Opción 3. Efectivo, débito y crédito son cuentas. Los movimientos son ingreso, egreso o transferencia, y pagar una tarjeta es una transferencia.

Ejemplo: con 5,000 en débito, una compra a crédito de 1,000 registra un gasto de 1,000 y una deuda de 1,000. Al pagarla, débito baja a 4,000, la deuda a 0 y el gasto del periodo sigue siendo 1,000.

## Consecuencias
- El modelo de datos inicial es más complejo.
- Para mantener el registro simple, existe una cuenta "Efectivo" por default.
- Las metas de ahorro son apartados dentro de una cuenta y no se suman al patrimonio.
