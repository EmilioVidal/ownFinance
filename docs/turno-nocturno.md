# Turno nocturno

Agentes que trabajan mientras Emilio duerme. Objetivo: que amanezca con trabajo pequeño y fácil de revisar, no con una pila de PR.

## Niveles

**Nivel 0: apagado.** Hasta terminar los issues 1 y 2. Sin CI no hay forma confiable de saber si un arreglo funciona.

**Nivel 1: solo lectura.** Dos semanas. Revisa y deja un reporte; no cambia nada.

**Nivel 2: arreglos pequeños.** Solo si los reportes del nivel 1 fueron útiles y casi sin falsas alarmas.
- Toma solo issues que Emilio marcó con la etiqueta `noche`; esa etiqueta es su aprobación
- Abre máximo un PR en borrador por noche

## Permitido en nivel 2
- Pruebas faltantes de comportamiento ya definido
- Errores reproducibles con una prueba que falla
- Lint, tipos y documentación desactualizada
- Actualizaciones menores de dependencias con CI en verde

## Prohibido siempre
- Autenticación, permisos, cálculos de dinero, migraciones e infraestructura
- Borrar o debilitar pruebas para que pasen
- Secretos, datos reales, despliegues y fusiones
- Cambios de más de 200 líneas o fuera del issue

## Condiciones para detenerse
- Ya hay dos PR esperando a Emilio
- Dos intentos fallidos con el mismo problema
- Hace falta una decisión de producto o arquitectura

## Controles reales
Una instrucción se puede ignorar; estos controles no dependen del modelo:
1. Los agentes usan una cuenta de GitHub propia, sin permisos de administrador. `main` exige la aprobación de Emilio. De noche los agentes solo abren PR en borrador; no fusionan ni a `staging`.
2. El permiso del bot no es "Full access", que Orca trae por default. Probar en cada agente cuál modo le permite terminar sin supervisión.
3. La máquina donde corren no guarda secretos de producción ni datos reales.
4. El bot no recibe órdenes desde issues o comentarios de otras personas, porque el repo es público.

## Dónde corre
- **Destino: la HP como servidor remoto de Orca.** La Mac puede estar apagada; se ve y controla el trabajo desde la Mac o el celular.
- **Mientras tanto: la Mac**, conectada, con la tapa abierta y "Keep computer awake" activo.

La HP se divide para que un agente nunca alcance datos reales:

| Parte | Contiene |
|---|---|
| Máquina virtual | Orca, agentes, repo y staging con datos ficticios |
| Sistema principal | Versión personal, base de datos real y respaldos |

La máquina virtual no monta carpetas del sistema principal ni puede conectarse a él por la red. Un usuario de Linux aparte no basta si tiene acceso a Docker, porque eso equivale a ser administrador.

### Preparar Orca en la HP
1. Terminar el issue 10 y crear la máquina virtual.
2. Instalar ahí Tailscale, git, Claude Code, Antigravity CLI y la versión de servidor de Orca. Iniciar sesión en cada agente: la sesión de la Mac no se transfiere.
3. Seguir https://orca.dev/docs/remote-servers y vincular la Mac por Tailscale. Tratar el enlace como contraseña y no abrir puertos del router.
4. Crear el bot con la HP como host, y probar que Antigravity funciona ahí: la guía de Orca no lo detalla.
5. Apagar la Mac y lanzar una prueba pequeña.

Los servidores remotos de Orca están en beta.

## Presupuesto
- Usa el plan al que le quede más límite semanal. Con menos de 40% en ambos, no se ejecuta.
- Lo mejor es programarlo las noches previas a que se renueve el límite semanal, para usar lo que se perdería.

## Automatización, nivel 1
Crear apagada, probar a mano y después encender. Revisar las opciones con `orca automations create --help`, porque cambian entre versiones.

- Horario: dos noches por semana, 2:00
- Agente: Antigravity con Gemini 4 Neon medium, o Claude con `--model opus` y esfuerzo low; el que tenga más límite
- Sesión nueva en cada ejecución

```
Lee AGENTS.md, docs/agentes.md y docs/turno-nocturno.md. Estás en nivel 1:
no modifiques archivos, no abras PR y no crees ramas.

Revisa la rama staging:
1. Ejecuta build, lint, tests, Semgrep y análisis de dependencias.
2. Busca diferencias entre docs/ y el código.
3. Revisa los cambios desde el último reporte y busca errores que puedas
   reproducir.

Entrega máximo 5 hallazgos, del más al menos importante. En cada uno:
evidencia, archivo y línea, cómo reproducirlo, gravedad y si sería apto para
el nivel 2. Si no encuentras nada relevante, dilo; no rellenes.
```

## Rutina de la mañana (10 min)
1. Leer el reporte.
2. Marcar cada hallazgo: útil, falsa alarma o ya conocido.
3. Convertir los útiles en issues. Poner `noche` solo a los aptos.

Si dos semanas seguidas nadie lee los reportes, apagar la automatización.

## Fuentes
- https://orca.dev/docs/bots
- https://orca.dev/docs/bots/security
- https://orca.dev/docs/cli/automations
