# Prompt: estado de la HP, siguiente paso y cómo aprenderlo

Se puede repetir cada vez que avance la preparación del servidor. El agente necesita acceso por SSH. Si todavía no existe, entrega los comandos y Emilio pega el resultado.

```
Lee AGENTS.md, docs/turno-nocturno.md, docs/arquitectura/area-tecnica.md y
los issues 10 y 11 de docs/plan/fase-1a.md.

La HP es una Pavilion vieja, x86, 16 GB de RAM. Tiene Linux recién instalado
y la preparación está incompleta. No supongas qué está hecho: compruébalo.

PARTE 1. DIAGNÓSTICO, SOLO LECTURA
No instales, cambies, reinicies ni borres nada. Si no tienes acceso por SSH,
dame los comandos en un solo bloque y espera a que pegue el resultado.
Si un comando necesita sudo, explícame qué hace y deja que yo lo ejecute.
Revisa:
- Distribución, versión, kernel y actualizaciones pendientes
- CPU, soporte de virtualización, RAM, espacio y salud del disco
- SSH: si está activo, si usa llave y si acepta contraseña
- Firewall y puertos que escuchan en la red
- Docker, Compose, Tailscale y Orca: instalados, versión y estado
- Suspensión al cerrar la tapa y arranque automático tras un apagón

Entrega una tabla: requisito, estado (listo, falta, no comprobado),
evidencia y riesgo. Di si la máquina soporta el plan de separar los agentes
en una máquina virtual; si no, propón alternativas.

PARTE 2. SIGUIENTE PASO
Ordena lo que falta. Desarrolla solo el siguiente paso: concepto, comandos,
cómo compruebo que funcionó y cómo lo revierto. Espera mi visto bueno.
En cambios de SSH o firewall, incluye cómo no quedarme fuera.

PARTE 3. USOS Y APRENDIZAJE
Solo si te lo pido. Investiga en documentación oficial y cita enlaces:
1. Máximo 5 usos adicionales, con beneficio, costo, riesgo y fase. Di
   también qué no vale la pena.
2. Para Docker Compose y Tailscale ahora; k3s, Network Policies,
   Prometheus, Grafana y Vault solo al llegar a la Fase 4: qué problema resuelve, qué debo saber antes, un ejercicio
   de menos de 60 minutos y cómo compruebo que lo entendí.

Distingue lo verificado de tu opinión. Guarda solo la parte 3 en
docs/aprendizaje/ruta-servidor-hp.md. Este repo es público: el diagnóstico
entrégamelo en el chat y yo lo guardo en mi repo privado. Nunca incluyas
llaves, contraseñas ni enlaces de vinculación.
```
