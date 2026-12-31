# Cursos y lecturas por issue

Consultado: 2026-12-30. Confirmar precio y vigencia antes de empezar.

## Reglas
1. Máximo un curso activo y una lectura por issue. La práctica diaria de terminal va aparte.
   - **Mientras LFD121 esté activo, es el único curso.** En los demás issues, solo lecturas cortas: de los recursos de la tabla se toma la página o sección que haga falta, no el curso ni el módulo.
   - Los laboratorios necesarios para la parte práctica de un issue, como los de ataque a la API, cuentan como práctica, no como curso, y siguen el límite de 45 minutos.
2. Se toma solo el módulo que sirve para el issue actual, no el curso completo. Excepción: LFD121 (ver [Certificaciones](#certificaciones)).
3. Límite de 45 minutos antes de volver al proyecto.
4. Cada recurso termina en algo aplicado: una prueba, un cambio, una decisión o un ataque simulado a la propia app.
5. Los ejercicios se hacen sin agentes. Ese es su valor.
6. Si dos sesiones seguidas fueron solo de curso, la siguiente es de proyecto.

## Práctica diaria: terminal
De 10 a 15 minutos, uno a la vez.

| Orden | Recurso | Para qué | Ojo |
|---|---|---|---|
| 1 | [cmdchallenge](https://cmdchallenge.com/) | Retos de una línea en el navegador, para ratos cortos | |
| 2 | [Bandit](https://overthewire.org/wargames/bandit/) | Niveles desde cero; practica SSH, archivos y permisos | Necesita una red que permita SSH |
| 3 | [SadServers](https://sadservers.com/scenarios) | Diagnosticar servidores con fallas | Usar los "Public"; los "Pro" y "Business" se pagan |

`systemctl`, `journalctl` y `ss` se practican en Linux, no en la Mac.

## Fase 1a

| Issue | Recurso | Qué tomar | Qué aplicar |
|---|---|---|---|
| 1 y 2. Repo y CI | [GitHub Skills](https://skills.github.com/) | Hello GitHub Actions, Test with Actions y Secure your repository supply chain | Explicar cada paso del CI |
| 1. Git y Docker | [Learn Git Branching](https://learngitbranching.js.org/) y [tutorial de Docker](https://docs.docker.com/get-started/workshop/) | Ramas y merge, si hay huecos; Docker completo, unos 15 minutos y pide cuenta de Docker | Explicar el `docker-compose.yml` línea por línea |
| 3. API | [Full Stack Open](https://fullstackopen.com/en/) | Solo Node, pruebas y TypeScript, si hay huecos | Una prueba de error escrita a mano |
| 4. Modelo de datos | [PG Exercises](https://pgexercises.com/) y [Accounting for Developers](https://www.moderntreasury.com/ebooks/accounting-for-developers) | Joins y agregaciones; la guía dura unos 18 minutos | Revisar la decisión 0001 y dibujar el modelo sin ayuda |
| 5. Autenticación | [Web Security Academy](https://portswigger.net/web-security/all-materials) | Authentication y JWT attacks | Intentar los mismos ataques contra la API local |
| 5. STRIDE | [OWASP Threat Modeling](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html) | Las 6 categorías y las 4 preguntas | Una amenaza por categoría en el login propio |
| 5. Seguridad | [Developing Secure Software, LFD121](https://openssf.org/training/courses/) | 14 a 18 horas; certificado gratis válido por 2 años. Meta: marzo de 2027 | Ver Certificaciones |
| 6. Cuentas y movimientos | Web Security Academy y [How to Scale a Ledger, parte V](https://moderntreasury.com/journal/how-to-scale-a-ledger-part-v) | Access control e IDOR; llaves de idempotencia | Pruebas de acceso ajeno y de envío duplicado |
| 6. Concurrencia | [Race conditions](https://portswigger.net/web-security/race-conditions) y [aislamiento en PostgreSQL](https://www.postgresql.org/docs/current/transaction-iso.html) | Limit overrun; Read Committed y Serializable | Prueba con dos movimientos simultáneos: el saldo debe cuadrar |
| 7. Estadísticas | PG Exercises | Agregaciones y fechas | Escribir a mano una consulta y comparar |
| 8. Interfaz | [React Learn](https://react.dev/learn) | Managing State y "You Might Not Need an Effect" | Quitar un estado o efecto que sobre |
| 9. PWA | [Learn PWA](https://web.dev/learn/pwa) | Service workers, Caching, Web app manifest; Offline data para el issue 12 | Explicar qué se guarda en caché y qué no |
| 10. Servidor | [Linux Upskill Challenge](https://linuxupskillchallenge.org/) | Lecciones de SSH, permisos, servicios, logs y firewall | Hacerlas en la HP |
| 11. Despliegue | [Full Stack Open, Containers](https://courses.mooc.fi/org/uh-cs/courses/full-stack-open-containers) | Construir y configurar entornos | Reducir y asegurar la imagen propia |

## Fases siguientes

| Fase | Recurso | Nota |
|---|---|---|
| 1b en adelante. Seguridad | [Web Security Academy](https://portswigger.net/web-security/all-materials) | Un laboratorio por issue delicado; probarlo después contra la app propia |
| 2. Go | [A Tour of Go](https://go.dev/tour/) y [Learn Go with Tests](https://quii.gitbook.io/learn-go-with-tests/) | El primero para sintaxis; el segundo para practicar |
| 2. Terraform | Tutoriales oficiales: [Docker](https://developer.hashicorp.com/terraform/tutorials/docker-get-started), [State](https://developer.hashicorp.com/terraform/tutorials/state) y [OCI](https://developer.hashicorp.com/terraform/tutorials/oci-get-started) | En ese orden: el primero corre en la Mac, sin nube. Al final, guardar el estado con el [backend `oci`](https://developer.hashicorp.com/terraform/language/backend/oci), en un bucket privado y con versiones |
| 2. Redis | [Get Started with Redis](https://university.redis.io/learningpath/14q8m6gilfwltm) | Gratis, pide cuenta. Tomar solo lo necesario para la cola y el rate limiting |
| 2. OCI | [OCI Foundations y Architect Associate](https://blogs.oracle.com/oracleuniversity/oci-certification-learning-paths-and-exams-2026-updates-now-available) | Primero Foundations y después Architect. Curso y certificación gratis; es la nube del proyecto |
| 4. Kubernetes (opcional) | [Introduction to Kubernetes, LFS158](https://training.linuxfoundation.org/cloud-containers/) y [iximiuz Labs](https://labs.iximiuz.com/) | El plan gratis de iximiuz da 1 hora diaria |
| 5. AWS | [Microcredenciales de AWS](https://skillbuilder.aws/certification/microcredentials) | Ver abajo |

[Killercoda](https://killercoda.com/) queda como alternativa para Kubernetes: su página de precios dice que la cuenta gratis pide tarjeta para verificar, sin cobro.

## Certificaciones

En este orden:
1. **LFD121**, completo, en partes de 30 a 45 minutos desde el issue 5. Meta: marzo de 2027. Si el issue 5 se retrasa, se mueve la meta: no se adelanta el curso ni se apura el issue. Mientras esté activo, los demás recursos siguen la [regla 1](#reglas).
2. **OCI Foundations**, en la Fase 2.
3. **OCI Architect Associate**, después de Foundations.
4. **AWS**, en la Fase 5.

Las microcredenciales de AWS son gratis y prácticas: resolver problemas en una cuenta real con tiempo límite. Son exámenes, no cursos. Se sugieren más de seis meses de práctica, hay que esperar 25 días para repetir y vencen a los 12 meses. Detalle: https://cloudninja.pro/blog/aws-microcredentials-ranked

El proyecto pesa más que los certificados. Ninguno sustituye poder explicar una decisión propia.

## Blogs de ingeniería
Se leen con una pregunta del issue actual, no por suscripción.

| Blog | Para qué |
|---|---|
| [Modern Treasury](https://www.moderntreasury.com/resources/engineering) | Dinero, saldos, idempotencia. El más útil para esta app |
| [Stripe: Ledger](https://stripe.com/blog/ledger-stripe-system-for-tracking-and-validating-money-movement) | Cómo se comprueba que el dinero cuadra |
| [The Go Blog](https://go.dev/blog/) | Concurrencia en Fase 2 |

Son empresas con millones de operaciones. Se toma el principio, no la arquitectura: un libro contable distribuido sería un error aquí. Modern Treasury además vende un producto de este tipo.

**Plantilla de lectura (5 líneas en la bitácora):** problema que tenían, solución, qué costo aceptaron, qué aplica aquí y qué no.

## Prompt para integrar un recurso

```
Voy a empezar el issue __. Lee el issue, docs/aprendizaje/recursos.md y mi
última bitácora.
1. Hazme 3 preguntas para saber qué ya domino. No me enseñes todavía.
2. Según mis respuestas, elige un módulo y máximo una lectura. Comprueba que
   el enlace funciona y sigue siendo gratis.
3. Dime qué partes saltarme y qué debo poder hacer en 45 minutos.
4. Cuando termine, no me resumas el curso: ponme un ejercicio sobre nuestro
   código y revísalo sin darme la solución.
```
