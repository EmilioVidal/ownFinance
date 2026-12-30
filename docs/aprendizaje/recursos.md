# Cursos y lecturas por issue

Consultado: 2026-12-29. Confirmar precio y vigencia antes de empezar.

## Reglas
1. Máximo un curso activo y una lectura por issue.
2. Se toma solo el módulo que sirve para el issue actual, no el curso completo.
3. Límite de 45 minutos antes de volver al proyecto.
4. Cada recurso termina en algo aplicado: una prueba, un cambio, una decisión o un ataque simulado a la propia app.
5. Los ejercicios se hacen sin agentes. Ese es su valor.
6. Si dos sesiones seguidas fueron solo de curso, la siguiente es de proyecto.

## Fase 1a

| Issue | Recurso | Qué tomar | Qué aplicar |
|---|---|---|---|
| 1 y 2. Repo y CI | [GitHub Skills](https://skills.github.com/) | Hello GitHub Actions, Test with Actions y Secure your repository supply chain | Explicar cada paso del CI |
| 3. API | [Full Stack Open](https://fullstackopen.com/en/) | Solo Node, pruebas y TypeScript, si hay huecos | Una prueba de error escrita a mano |
| 4. Modelo de datos | [PG Exercises](https://pgexercises.com/) y [Accounting for Developers](https://www.moderntreasury.com/ebooks/accounting-for-developers) | Joins y agregaciones; la guía dura unos 18 minutos | Revisar la decisión 0001 y dibujar el modelo sin ayuda |
| 5. Autenticación | [Web Security Academy](https://portswigger.net/web-security/all-materials) | Authentication y JWT attacks | Intentar los mismos ataques contra la API local |
| 6. Cuentas y movimientos | Web Security Academy y [How to Scale a Ledger, parte V](https://moderntreasury.com/journal/how-to-scale-a-ledger-part-v) | Access control e IDOR; llaves de idempotencia | Pruebas de acceso ajeno y de envío duplicado |
| 7. Estadísticas | PG Exercises | Agregaciones y fechas | Escribir a mano una consulta y comparar |
| 10. Servidor | [Linux Upskill Challenge](https://linuxupskillchallenge.org/) | Lecciones de SSH, permisos, servicios, logs y firewall | Hacerlas en la HP |
| 11. Despliegue | [Full Stack Open, Containers](https://courses.mooc.fi/org/uh-cs/courses/full-stack-open-containers) | Construir y configurar entornos | Reducir y asegurar la imagen propia |

## Fases siguientes

| Fase | Recurso | Nota |
|---|---|---|
| 1b en adelante. Seguridad | [Web Security Academy](https://portswigger.net/web-security/all-materials) | Un laboratorio por issue delicado; probarlo después contra la app propia |
| 2. Go | [A Tour of Go](https://go.dev/tour/) y [Learn Go with Tests](https://quii.gitbook.io/learn-go-with-tests/) | El primero para sintaxis; el segundo para practicar |
| 4. Kubernetes (opcional) | [Introduction to Kubernetes, LFS158](https://training.linuxfoundation.org/cloud-containers/) y [iximiuz Labs](https://labs.iximiuz.com/) | El plan gratis de iximiuz da 1 hora diaria |
| 2. OCI | [OCI Foundations y Architect Associate](https://blogs.oracle.com/oracleuniversity/oci-certification-learning-paths-and-exams-2026-updates-now-available) | Curso y certificación gratis; es la nube del proyecto |
| 4. Seguridad | [Developing Secure Software, LFD121](https://openssf.org/training/courses/) | 14 a 18 horas; certificado gratis válido por 2 años |
| 5. AWS | [Microcredenciales de AWS](https://skillbuilder.aws/certification/microcredentials) | Ver abajo |

## Certificaciones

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
