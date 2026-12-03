# FlowDesk
flowdesk-churn-analysis
# [FlowDesk] · [La gran idea en una frase]
 
**Rol:** Data Analyst Junior en [FlowDesk]. Le reporto a [VP de Customer Success].
**Datos:** sintéticos, creados para un caso de estudio.
 
## 1. El problema
- **Situación: FlowDesk crece en MRR con tres planes y clientes en cinco países** - qué pasa hoy en el negocio.
- **Complicación: Las cancelaciones suben desde abril de 2026 y el crecimiento podría venir solo de clientes nuevos** - qué cambió o qué preocupa.
- **Pregunta: ¿Qué cuentas están en riesgo o listas para crecer, y qué intervención probamos primero?** - la decisión que hay que tomar.
 
## 2. Hipótesis
| # | Hipótesis | Consulta que la prueba |
|---|---|---|
| H1 |El segmento que pierde más clientes es el mismo que pierde mas dinero | sql/01_tamano.sql |
| H2 |Se van más las cuentas que nunca se activaron en su primer mes, que las que si se activaron | sql/02_donde.sql |
| H3 |Un motivo de cancelación domina, pero cambia si cuentas clientes o dinero | sql/03_cuanto_vale.sql |
 
## 3. Los datos
| # | Tabla | Qué representa cada fila |
|---|---|---|
| 1 | accounts.cvs | una cuenta |
| 2 | churn_events.cvs | un evento de cancelación |
| 3 | feature_usage.cvs | el # de veces que fué usada una función, por fecha y por cliente | 
 
## 4. Hallazgos
| # | Tema | Hallazgo |
|---|---|---|
| H1 | Cancelaciones por Segmento | El segmento que pierde mas clientes es SMB con el 41,3% de cancelaciones y una perdida de mrr que representa apenas el 7,9%, mientras el segmento Enterprise tiene un porcentaje de cancelaciones del 22,1% y su MRR perdido representa el 65,5% del total del mrr perdido.]
### [Título-conclusión del resultado 2]
### [Título-conclusión del resultado 3]
 
## 5. Recomendación
Recomiendo ___ porque ___, y lo mediría con ___.
 
## 6. Límites
Qué dato falta y qué no puedo afirmar con estos datos.

