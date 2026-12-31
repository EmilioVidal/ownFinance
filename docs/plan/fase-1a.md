# Fase 1a: issues

En orden. Un issue puede tomar varias sesiones; si toma más de tres, se divide.

Los agentes implementan todo. Cambia cuánto revisa Emilio:

- **Profunda:** aprueba el enfoque antes, recorre todo el diff, contesta las preguntas sobre él y rehace una pieza pequeña sin IA.
- **Normal:** los agentes pueden llevarlo hasta `staging`. Antes de pasarlo a `main`, Emilio prueba el resultado, lee el diff y contesta las preguntas que correspondan al tipo de aprendizaje.

Todo entra por PR a `staging` (decisión 0004).

### 1. Base del repositorio
Concepto: monorepo y manejo de secretos. Revisión: normal.
- [ ] Existen `apps/api`, `apps/web` y `docs/`
- [ ] `.gitignore` y `.env.example` están desde el primer commit
- [ ] Existen las ramas `main` y `staging`
- [ ] PostgreSQL levanta con Docker Compose y conserva los datos al reiniciar

### 2. CI
Concepto: qué detecta cada control. Revisión: normal.
- [ ] Cada PR a `staging` o `main` ejecuta build, lint, tests, Semgrep y análisis de dependencias
- [ ] `staging` exige PR y CI en verde; `main` exige además la aprobación de Emilio
- [ ] Los agentes usan una cuenta de GitHub propia sin permisos de administrador; Emilio aprueba

### 3. API mínima
Concepto: ciclo de una petición, validación y errores. Revisión: profunda.
- [ ] `GET /health` comprueba la conexión a la base de datos
- [ ] Los errores tienen un formato único y no exponen detalles internos
- [ ] Los logs ocultan contraseñas, tokens y claves

### 4. Modelo de datos
Concepto: relaciones, restricciones, índices y transacciones de base de datos. Revisión: profunda.
- [ ] Diagrama y migraciones de usuarios, cuentas, categorías y movimientos
- [ ] Decisión registrada sobre cómo se representa el dinero y una transferencia
- [ ] La base de datos rechaza datos inválidos aunque la API falle

### 5. Autenticación
Concepto: hash de contraseñas, JWT, refresh tokens y STRIDE. Revisión: profunda.
- [ ] Registro solo con invitación válida, de un solo uso y con vencimiento
- [ ] Inicio y cierre de sesión; el refresh token rota y se puede revocar
- [ ] Hay límite de intentos de login
- [ ] Un token vencido o alterado se rechaza

### 6. Cuentas y movimientos
Concepto: autorización e idempotencia. Revisión: profunda.
- [ ] Crear, ver, editar y borrar cuentas y movimientos
- [ ] Un usuario no puede ver ni modificar datos de otro
- [ ] Comprar a crédito y pagar la tarjeta cuenta el gasto una sola vez
- [ ] Enviar dos veces el mismo movimiento no lo duplica
- [ ] Dos movimientos simultáneos sobre la misma cuenta dejan el saldo correcto

### 7. Estadísticas en la API
Concepto: agregaciones en SQL. Revisión: profunda.
- [ ] Ingreso contra gasto, gasto por categoría y patrimonio
- [ ] Las transferencias no aparecen como ingreso ni gasto
- [ ] Los totales coinciden con un caso calculado a mano

### 8. Interfaz
Concepto: estado del servidor, formularios y accesibilidad. Revisión: normal. Parte del diseño elegido.
- [ ] Iniciar sesión, registrar, ver lista con filtros y ver resumen
- [ ] Registrar un gasto común pide solo monto; lo demás tiene valor por default
- [ ] Con una sola cuenta no se pregunta cuál usar

### 9. PWA
Concepto: manifest, service worker y caché. Revisión: normal.
- [ ] Se instala en el iPhone desde Safari
- [ ] No guarda respuestas financieras en caché sin haberlo decidido

### 10. Preparar la HP
Concepto: administración segura de Linux. Revisión: profunda.
- [ ] Actualizaciones automáticas, SSH solo con llave y firewall activo
- [ ] Docker y Tailscale instalados; no se suspende al cerrar la tapa
- [ ] PostgreSQL no es accesible desde la red
- [ ] Orca corre en una máquina virtual que no puede ver los datos personales, y sigue trabajando con la Mac apagada

### 11. Despliegue y respaldos
Concepto: imágenes multi-stage, contenedores sin privilegios y recuperación. Revisión: profunda.
- [ ] Staging y la versión personal corren separadas en la HP, con bases de datos y secretos distintos
- [ ] La versión personal abre con HTTPS desde el celular por Tailscale
- [ ] Hay un respaldo diario cifrado fuera de la HP
- [ ] Se restauró un respaldo con éxito antes de capturar datos reales

### 12. Registrar sin conexión (deseable)
Concepto: almacenamiento local y sincronización. Revisión: normal.
- [ ] Un gasto creado en modo avión se envía una sola vez al recuperar conexión
- [ ] La interfaz distingue los movimientos pendientes
