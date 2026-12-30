# Prompt: revisión del plan con varios agentes

Los agentes solo leen e investigan. Ejecuta dos roles por sesión, uno en cada suscripción, para no agotar los límites. Entrega este archivo al orquestador: cada rol recibe el **contexto común** más su bloque. Usa los modelos de investigación de `docs/agentes.md`: Arquitectura y Seguridad con Claude; Producto e Infraestructura con Antigravity.

## Contexto común

```
Lee AGENTS.md y todo docs/. No modifiques código ni documentos existentes.

El plan puede cambiar, pero cada cambio debe justificarse. Hay dos objetivos
con el mismo peso: que la app se use a diario y que Emilio aprenda. Quiere
aprender Go, Kubernetes, OCI, Vault y observabilidad; puedes proponer algo
mejor, pero explica qué dejaría de aprender. Trabaja solo, de noche, en
sesiones de 60 a 90 minutos.

Investiga cómo se resuelve hoy en la industria. Prefiere documentación
oficial y fuentes de los últimos 12 meses. Distingue entre hecho verificado,
práctica común y opinión tuya. No recomiendes algo solo porque lo usan
empresas grandes.

Entrega máximo 7 hallazgos, del más al menos importante. En cada uno:
- Problema, con archivo y sección
- Evidencia, con enlace
- Alternativas, incluida no cambiar nada
- Costo, beneficio y efecto en el aprendizaje
- Fase en que se haría
Termina con lo que está bien y no debe cambiar.
```

## Roles

```
PRODUCTO: revisa si la Fase 1a es realmente usable y si las reglas de
cuentas, transferencias y ahorro cubren casos reales en México, como meses
sin intereses. Guarda en docs/revision/producto.md
```

```
ARQUITECTURA Y DATOS: revisa el modelo, los límites entre servicios y si cada
microservicio en Go se justifica. Guarda en docs/revision/arquitectura.md
```

```
SEGURIDAD: haz un STRIDE de la Fase 1a. Revisa autenticación, permisos,
respaldos y acceso por Tailscale. Guarda en docs/revision/seguridad.md
```

```
INFRAESTRUCTURA Y COSTOS: verifica los límites gratuitos vigentes de OCI, si
todo cabe en 2 OCPU y 12 GB, y qué debería quedarse en la HP. Guarda en
docs/revision/infraestructura.md
```

## Debate y síntesis
Ejecútalo cuando los cuatro terminen, en una sesión nueva, sin historial de los roles.

```
Lee docs/ y los cuatro archivos de docs/revision/. No modifiques nada más.
1. Señala dónde se contradicen y qué evidencia es más fuerte.
2. Asume que el plan resultante falló en seis meses: di por qué y qué se
   habría notado demasiado tarde.
3. Descarta lo que agregue complejidad sin beneficio para este proyecto.
Guarda en docs/revision/sintesis.md una tabla con cada cambio propuesto,
su motivo, su costo y tu recomendación: aceptar, posponer o rechazar.
Emilio decide. No apliques los cambios.
```

Cada cambio aceptado se registra en `docs/decisiones/`.
