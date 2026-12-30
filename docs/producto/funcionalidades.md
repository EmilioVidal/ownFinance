# Funcionalidades

Qué hace la app y cómo se comporta. El orden de construcción está en `docs/plan/plan-de-implementacion.md`.

## Principio general: Flexibilidad de funcionalidades

Todas las funcionalidades de esta aplicación (a excepción del registro básico de transacciones) son opcionales e independientes entre sí. El usuario puede usar la app sin configurar Tarjetas, sin usar Plan de Ahorro, sin registrar Inversiones, etc.

Esto implica que ningún flujo debe forzar u obligar campos relacionados a una funcionalidad que el usuario no tenga activa/configurada. Por ejemplo:

- Si no hay tarjetas registradas, el flujo de transacción no debe pedir ni mostrar la opción de pagar con tarjeta.
- Si no se usa Plan de Ahorro, no deben aparecer campos de "meta de ahorro" ni "gasto flexible" al registrar una transacción.

Cada funcionalidad nueva que se agregue a este documento debe pensarse con esta idea en mente: ¿qué pasa si el usuario no la usa? La app debe seguir siendo simple y funcional solo con lo básico.

### **Cuentas**

Una cuenta es cualquier lugar donde hay dinero o deuda. Ver la decisión 0001.

- Tipos: efectivo, débito, crédito
- Nombre y color personalizados (sin números de cuenta ni de tarjeta)
- Divisa de la cuenta
- Saldo inicial (en crédito: lo que ya se debe)
- El saldo actual se calcula a partir del saldo inicial y los movimientos; no se captura a mano. Si no coincide con el banco, se registra un ajuste visible
- Al crear el usuario existe una cuenta "Efectivo", así se puede registrar sin configurar nada

### **Ingresar una nueva transacción**

Nota: todos los campos relacionados a Tarjetas o Plan de Ahorro solo aparecen si el usuario tiene esas funcionalidades configuradas/activas.

**Campos comunes**

- Fecha (default: momento de creación, editable)
- Divisa (default: divisa predeterminada de la app, editable)
- Cantidad
- Categoría (lista ordenada por frecuencia de uso)
- Cuenta (default: la última usada; si solo hay una, no se pregunta)

**Tipos de movimiento**

- Ingreso: entra dinero a una cuenta
- Egreso: sale dinero de una cuenta, o aumenta la deuda si es de crédito
- Transferencia: mueve dinero entre dos cuentas propias. No cuenta como ingreso ni como gasto. Solo aparece si hay más de una cuenta

Pagar una tarjeta de crédito es una transferencia de débito a crédito. El gasto ya se contó al comprar.

**Ingreso**

- (campos comunes de arriba)
- Destino dentro del Plan de Ahorro (opcional, si aplica):
  - Sin asignar (default) → se suma al "disponible" del periodo, se reparte después
  - Meta de ahorro específica → se suma directo al saldo de esa meta, sin pasar por el disponible del periodo

**Egreso**

- (campos comunes de arriba)
- Suscripción (opcional) → define recurrencia
- Origen dentro del Plan de Ahorro (opcional, si aplica):
  - Gasto flexible (default)
  - Meta de ahorro específica → descuenta del saldo de esa meta

### **Ingresar Tarjetas**

Se podrá elegir un color y nombre personalizado (lo del nombre es con el objetivo de que no se escriba información “sensible”)

Una tarjeta de crédito es una cuenta de tipo crédito con datos adicionales, todos opcionales:

* Límite de crédito: El tope máximo de dinero que el banco te presta en total.
* Saldo actual (calculado): Lo que ya gastaste y debes pagarle al banco. Es la deuda.
* Saldo disponible (calculado): Límite de crédito − saldo actual.
* Fecha corte
* Fecha límite de pago (elegir días a partir de la fecha de corte para que el sistema lo cuente)
* Límite de gasto en la tarjeta que te quieres proponer
* Pendiente de definir: compras a meses sin intereses (ver `ideas.md`)
* Que pueda mandar notificaciones cuando pasen distintas acciones:
  * Cuando va a cortar la tarjeta
  * Cuando es la fecha de pago
  * Límite de gasto establecido

Que se pueda elegir desde cuanto tiempo en anticipación notificar y cuantas veces

**Nota técnica confiabilidad de notificaciones:** Dado que en iOS las notificaciones push solo funcionan si la PWA está instalada en la pantalla de inicio (y pueden fallar o no dispararse en ciertos escenarios), no se puede depender únicamente del push como canal de notificación. Se contempla un plan B:

- Notificación in-app al abrir la aplicación (mostrar avisos pendientes apenas el usuario entra, sin depender del sistema push)
- Aviso por correo electrónico como canal alterno, especialmente para el usuario que no instaló la PWA en su pantalla de inicio

### **Plan de Ahorro**

Poder hacer un plan de ahorro con un objetivo.

#### Configuración inicial

- Periodo (semanal / quincenal / mensual)
- Ingreso fijo ESPERADO por periodo (referencia, no obligatorio)
- Monto o % destinado a "gasto flexible" (día a día)
- Regla de distribución DEFAULT para el restante entre metas de ahorro (ej: 50% vacaciones, 25% inversión, 25% futuro) — se usa como sugerencia inicial, editable cada periodo

#### Ingreso real del periodo

- Se calcula automáticamente sumando todas las transacciones tipo "Ingreso" registradas dentro del rango de fechas del periodo (sueldo, chambas extra, cualquier ingreso que se vaya registrando)

#### Distribución del disponible (después de gasto flexible)

- Disponible = Ingreso real del periodo − Gasto flexible **asignado** al periodo. Se usa lo asignado, no lo gastado; la diferencia se ajusta una sola vez, al cierre
- El sistema propone la regla de distribución default sobre ese disponible, pero el usuario puede ajustarla libremente cada periodo:
  - Elegir una o varias metas de ahorro
  - Para cada una, asignar por monto fijo o por porcentaje
- Si el disponible es negativo (el ingreso no alcanzó ni para el gasto flexible), el usuario decide manualmente de dónde recortar (metas y/o Ahorro libre)

#### Metas de ahorro

- Nombre
- Monto objetivo (opcional)
- % o monto asignado (según la distribución del periodo)
- Dónde se está guardando: una de las cuentas registradas (ej. BBVA, Revolut, Efectivo)
- Saldo acumulado

Una meta es una parte **apartada** del saldo de una cuenta, no dinero adicional. Asignar dinero a una meta no es un gasto.

Formas de planear una meta con monto objetivo:

- **Por tiempo:** eliges la fecha y la app calcula cuánto guardar por periodo
- **Por dinero:** eliges cuánto guardar por periodo y la app calcula cuándo llegas. Ejemplo: lentes de 300 USD, guardando 200 USD por semana, se alcanzan en 2 semanas
- **Según tus finanzas:** la app sugiere una aportación a partir del disponible de periodos anteriores. Requiere historial, así que llega después de las otras dos

#### Gasto flexible (presupuesto del periodo)

- Monto asignado según la configuración inicial
- Gastos reales del periodo descontados de este monto
- Al cierre del período, comparar asignado vs. gastado:
  - Sobrante → se suma al "disponible" para repartir entre metas
  - Déficit → se registra, se puede cubrir con "Ahorro libre" o reduce el disponible a repartir ese periodo

#### Ahorro libre / colchón

- Meta especial de uso simple, sin objetivo específico
- Recibe lo que el usuario decida no asignar a ninguna otra meta
- Puede usarse para cubrir déficits de periodos futuros

### **Inversiones en la bolsa**

El objetivo de esta funcionalidad es que desde la app puedas ver también el rendimiento de las inversiones en la bolsa que tengas sin necesidad de ir a la app de GBM
**v1 (MVP) - Entrada manual**

- Registrar un activo: nombre/ticker, tipo (acción, ETF, fondo, etc.)
- Registrar movimientos de compra:
  - Fecha
  - Cantidad de títulos
  - Precio por título al momento de compra
- (Opcional) Registrar movimientos de venta con la misma estructura
- Cálculos que el sistema deriva automáticamente:
  - Posición actual (títulos que aún tiene)
  - Costo promedio por título
  - Total invertido
- El usuario puede actualizar manualmente el "valor de mercado actual" si quiere ver su rendimiento, sin necesidad de una API

**v2 - Integración con API de precios**

- Investigar API a usar (candidatas: Alpha Vantage, Twelve Data, yfinance)
- Fetch automático del precio actual por ticker
- Cálculo automático de valor en mercado y rendimiento histórico
- Requiere: manejo seguro de API key, cache de precios (evitar rate limit), manejo de errores si la API falla o el ticker no existe

En GBM la información que me da de mis acciones es

* Mi posición (títulos)
* Valor en el mercado
* Rendimiento histórico
* Costo promedio por título
* Total invertido

### **Exportar Datos**

**Alcance**

- Selección de tipo de datos a exportar (transacciones, inversiones, plan de ahorro, todo)
- Filtro por rango de fechas (reutiliza la misma lógica de filtrado que la sección de Estadísticas)

**Formatos**

- Excel (.xlsx):  formato principal
- CSV: extra de bajo costo una vez que exista Excel
- PDF (reporte visual): posible v2, no prioritario por ahora

**Notas técnicas / de arquitectura**

- Candidato a ser un servicio/worker separado (generación async, posible archivo grande, evita bloquear la app principal)
- Definir método de entrega seguro del archivo (descarga directa, link temporal con expiración, etc.) ya que contiene información financiera sensible

### **Manejo de distintas divisas**

**Configuración**

- Divisa base de la app (la que se usa en reportes/totales generales)
- Cada cuenta/tarjeta puede tener su propia divisa nativa; su saldo se maneja siempre en esa divisa, sin conversión automática

**En transacciones**

- Cada transacción puede registrarse en una divisa distinta a la base
- Tasa de cambio (divisa de la transacción → divisa base), con tres modos posibles:
  1. Automática: se guarda la tasa del día vía API al crear la transacción
  2. Manual: el usuario captura la tasa que sabe que aplicó
  3. Sin registrar: no se guarda tasa histórica; la conversión se hace siempre con la tasa del momento en que se consulta (sin comparación de rendimiento por tipo de cambio)
- La tasa guardada (modo 1 o 2) es editable después, por si el usuario se equivocó o el cambio de divisa "real" ocurrió otro día

**Fuente de tasas de cambio (para modo automático)**

- API externa (ej. exchangerate.host, Open Exchange Rates)

**Ver saldo actual en otra divisa (opcional)**

- Si hay tasa histórica guardada (modo 1 o 2): se puede comparar valor al momento de guardar vs. valor actual (tasa de hoy) — similar al concepto de costo promedio vs. valor de mercado en Inversiones
- Si no hay tasa histórica (modo 3): solo se muestra el valor actual convertido con la tasa de hoy, sin comparación

**Reportes/Estadísticas**

- Los totales consolidados se muestran en la divisa base
- Transacciones con tasa histórica: se convierten con esa tasa guardada (no cambia con el tiempo)
- Transacciones sin tasa histórica (modo 3): se convierten con la tasa del momento de generar el reporte (sí puede variar entre consultas)

### **Estadísticas**

El objetivo de esta sección no es mostrar cada dato posible, sino responder preguntas concretas sobre el dinero: ¿cómo va mi salud financiera en general?, ¿en qué se está yendo mi dinero?, ¿cómo avanzan mis metas de ahorro?, ¿cómo ha rendido lo que tengo invertido? Por eso las métricas están agrupadas por la pregunta que responden, no por tipo de gráfica, y siguen una misma lógica en cada grupo: primero una vista general (dónde estoy), luego una tendencia (cómo he cambiado en el tiempo), y por último el detalle que permite rastrear cualquier número hasta las transacciones que lo generaron.

Todas las métricas se calculan con datos que ya existen en las demás funcionalidades (transacciones, metas, inversiones) esta sección no introduce datos nuevos, solo los organiza y visualiza. Al igual que el resto de la app, los grupos de estadísticas que dependen de una funcionalidad opcional (Plan de Ahorro, Inversiones) solo aparecen si el usuario las tiene activas.

**Salud financiera general**

- Ingreso vs. gasto por periodo
- Flujo neto acumulado (ingreso - gasto) en el tiempo
- Tasa de ahorro: (ingreso − gasto) / ingreso. Con Plan de Ahorro activo, también el % destinado a metas
- Patrimonio consolidado: saldos de efectivo y débito + inversiones (valor actual) − deuda de crédito, convertido a divisa base, con tendencia mes a mes. Las metas no se suman: ya están dentro de las cuentas

**Gasto**

- Gasto por categoría
- Gasto por cuenta / origen (efectivo, tarjeta, meta específica)
- Comparativa de una o varias categorías en el tiempo (rango elegible)
- Presupuesto vs. real (gasto flexible asignado vs. gastado; extensible a categorías si el usuario define presupuestos por categoría)

**Plan de Ahorro**

- Progreso por meta de ahorro (saldo acumulado, con o sin monto objetivo)
- Aportaciones por meta en el tiempo
- Ahorro libre: acumulado y uso histórico para cubrir déficits

**Inversiones**

- Rendimiento por activo (costo promedio vs. valor de mercado)
- Composición del portafolio (% por activo)
- Total invertido vs. valor actual en el tiempo

**Detalle**

- Log de todos los gastos e ingresos como listado (ya contemplado), con filtros por categoría, origen, divisa y rango de fechas

### **Registrar sin conexión**

Deseable en la primera versión, pero no la bloquea.

- Alcance: solo crear movimientos. Editar, transferir y ver estadísticas requieren conexión
- El movimiento queda "pendiente" en el teléfono y se envía al volver la conexión con la app abierta (iOS no lo hace en segundo plano)
- Reintentar el envío nunca crea duplicados
- La interfaz muestra cuáles siguen pendientes

### **Usuarios**

- Registro solo por invitación (decisión 0003)
- Cada usuario ve, edita y exporta únicamente sus datos

### **Registro rápido vía gestos del sistema (iOS Back Tap / Android)**

Fase: extensión (v2 / fase 5 del plan de implementación) depende de que la API de Transacciones esté estable.

No es una funcionalidad que viva dentro de la PWA se logra exponiendo un endpoint de API simple y rápido para creación de transacciones, que se conecta desde fuera de la app usando un token de acceso personal.

**Campos que pide el shortcut (mínimos, por diseño)**

- Cantidad (único campo obligatorio)
- Tipo: Ingreso / Egreso (idealmente como dos shortcuts separados, "Gasto rápido" e "Ingreso rápido", en vez de preguntarlo)

**Todo lo demás toma su valor por default y se puede corregir después dentro de la app, igual que cualquier transacción:**

- Categoría → "Sin categoría" si no se especifica
- Fecha → momento de ejecución del shortcut
- Divisa → divisa base de la app
- Cuenta / origen en Plan de Ahorro → cuenta default elegida por el usuario / gasto flexible

**Apartado en la app: Configuración > Integraciones / Registro rápido**

- Generar un token de acceso personal (Personal Access Token), distinto del login normal, con permisos acotados solo a "crear transacción"
- Ver/copiar el token (idealmente solo visible una vez al generarse)
- Revocar o regenerar el token en cualquier momento
- Guía paso a paso de cómo crear el Atajo en Apple Shortcuts, idealmente con una plantilla de Shortcut descargable/importable
- Múltiples tokens activos posibles, cada uno revocable por separado

**Uso del token**

- iOS: Atajo de Apple Shortcuts (acción "Obtener contenido de URL") disparado por Back Tap, widget de Shortcuts, o botón de Acción
- Android: equivalente vía Google Assistant Routines o apps de automatización (ej. Tasker)

**Seguridad**

- Tokens con permisos mínimos necesarios (principio de menor privilegio)
- Almacenados hasheados en base de datos, nunca en texto plano
- Rate limiting específico en este endpoint (vía Redis)
- Revocación individual sin afectar la sesión normal ni otros tokens

