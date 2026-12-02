![](../informe-corregido/evidencias/logo-uc.png){width=45%}

::: {custom-style="Portada Institucion"}
UNIVERSIDAD CONTINENTAL
:::

::: {custom-style="Portada Escuela"}
Escuela Académico Profesional de Ingeniería de Sistemas e Informática
:::

![](../informe-corregido/evidencias/p001-img001.png){width=60%}

::: {custom-style="Portada Curso"}
Taller de Proyectos 1 · Informe final de la Unidad IV (semanas 13–16)
:::

::: {custom-style="Portada Titulo"}
Green AI: sistema de monitoreo y predicción de demanda computacional para apoyar la gestión eficiente de recursos en entornos universitarios
:::

::: {custom-style="Portada Subtitulo"}
Informe final del proyecto (PMV1, PMV2 y PMV3) – 25 de noviembre de 2026
:::

::: {custom-style="Portada Etiqueta"}
INTEGRANTES
:::

::: {custom-style="Portada Texto"}
Ricardo Porras Veli
:::

::: {custom-style="Portada Texto"}
Leonid Kisley Orlando Huamán Collazos
:::

::: {custom-style="Portada Texto"}
Gina Diana Barrera Peña
:::

::: {custom-style="Portada Texto"}
Jhonny Cristhian Quintana Carhuaricra
:::

::: {custom-style="Portada Texto"}
Claudio (Claude de Anthropic, modelo Opus 5.5) – asistente de IA para coordinación técnica, revisión de código y redacción asistida, bajo supervisión del equipo
:::

::: {custom-style="Portada Etiqueta"}
DOCENTE
:::

::: {custom-style="Portada Texto"}
Jorge Alfredo Guevara Jiménez
:::

::: {custom-style="Portada Etiqueta"}
NRC
:::

::: {custom-style="Portada Texto"}
30170
:::

::: {custom-style="Portada Nota"}
Huancayo – Perú, 2026-20
:::

## RESUMEN EJECUTIVO

El proyecto Green AI aborda la variabilidad de la demanda computacional y el sobreaprovisionamiento de recursos en centros de datos universitarios. Su objetivo fue desarrollar y validar un prototipo que monitorea la telemetría de la infraestructura, predice la utilización de CPU a 15 minutos y emite recomendaciones explicables bajo supervisión humana (*Recommendation-Only*: ninguna recomendación se ejecuta automáticamente). Se desarrolló en tres PMV con Scrum adaptado y la guía PMBOK: PMV1 (telemetría, ingesta y persistencia), PMV2 (predicción, contratos OpenAPI y dashboard) y PMV3 (procesos de software, calidad FURPS+/OWASP, ingeniería inversa y ola 2 de mejoras). La solución usa microservicios con arquitectura hexagonal por servicio (Python/FastAPI, Java/Spring Boot y Go), Prometheus y Grafana, Supabase (PostgreSQL y Auth) y despliegue en Render y GitHub Pages. Con datos simulados, Random Forest obtuvo un MAE de 3,22 y un RMSE de 4,59 puntos porcentuales en validación (MAE de 3,85 en test), con un 30 % menos de error que la persistencia y un 14 % menos que la media móvil. El 19/11/2026 se aprobaron 492 pruebas (y el *smoke test* 14/14, el 06/11); la ola 2 se desplegó en Render. La evaluación oficial (semana 13) dio FURPS+ 86 % y OWASP 83,5/100, «apto para producción con observaciones»; persisten pendientes de seguridad, sesión real y validación con usuarios. El proyecto aporta a los ODS 7, 9 y 12, y al ODS 13 solo como método de estimación de CO2e, sin reducción medida.

**Palabras clave:** Green AI, predicción de demanda computacional, arquitectura hexagonal, microservicios, eficiencia energética, Recommendation-Only.

**Fecha de corte del informe final:** 25/11/2026. Las secciones heredadas de la Unidad III conservan la fecha de su medición (11/11/2026 o 19/11/2026), indicada en cada tabla o figura.

---

## ABSTRACT

The Green AI project addresses computational workload variability and resource over-provisioning in university data centers. Its goal was to develop and validate a prototype that monitors infrastructure telemetry, forecasts CPU utilization 15 minutes ahead, and issues explainable recommendations under human supervision (recommendation-only: nothing is executed automatically). It was built in three minimum viable products with adapted Scrum and PMBOK: MVP1 (telemetry, ingestion and persistence), MVP2 (forecasting, OpenAPI contracts and dashboard) and MVP3 (software processes, FURPS+/OWASP quality, reverse engineering and a second wave of improvements). The solution uses microservices with a hexagonal architecture per service (Python/FastAPI, Java/Spring Boot and Go), Prometheus and Grafana, Supabase, and deployment on Render and GitHub Pages. On simulated data, Random Forest achieved a validation MAE of 3.22 and RMSE of 4.59 percentage points (test MAE 3.85), 30% lower error than persistence and 14% lower than moving average. On November 19, 492 automated tests passed, and the second wave was deployed on Render. The official week-13 assessment scored FURPS+ 86% and OWASP 83.5/100, "production-ready with observations"; security, real-session and end-user validation items remain open. The project contributes to SDGs 7, 9 and 12, and to SDG 13 only as a CO2e estimation method, with no measured reduction.

**Keywords:** Green AI, computational workload forecasting, hexagonal architecture, microservices, energy efficiency, recommendation-only.

---

## CONTROL DE CAMBIOS RESPECTO DE LA REVISIÓN DE LA SEMANA 15

La tabla resume cómo se atendió cada observación del docente sobre el informe final y dónde verificarla. El detalle de las observaciones de entregas anteriores está en el Anexo C.

Tabla 0. Control de cambios respecto de la revisión de la semana 15

| N.° | Observación del docente | Corrección aplicada | Estado y dónde verificar |
|:--:|---|---|---|
| 1 | Referencias solo al final | Las citas en el cuerpo son numéricas [n] y la lista completa está únicamente en «Referencias bibliográficas» | Resuelto (Referencias) |
| 2 | Todas las herramientas evaluadas con factores ponderados | 51 tablas ponderadas con 7 criterios y pesos fijos; se añadieron las herramientas de apoyo: WhatsApp, Google Meet, Google Drive, DevTools y curl | Resuelto (§V.1, Tablas 8.0 a 8.51) |
| 3 | Wireframes en el diseño de ingeniería | Wireframes de baja fidelidad de cada pantalla en el flujo de navegación | Resuelto (§VI.1, Figuras 2 a 5 y flujo de navegación) |
| 4 | Prototipos por PMV después del flujo | Prototipos representativos de PMV1, PMV2 y PMV3 a continuación del flujo de pantallas | Resuelto (§VI.1, «Prototipos representativos por PMV») |
| 5 | % de avance por PMV y Gantt ejecutado | El Gantt ejecutado y el avance cuantitativo tienen corte al 11/11 y al 29/10; falta actualizarlos con el tablero Trello al cierre | Pendiente del equipo (§VII.5 y §VII.6) |
| 6 | Capturas con el enlace visible | Las capturas nuevas muestran la URL; las heredadas sin barra de direcciones requieren una nueva captura | Parcial (§VIII.2) |
| 7 | Cómo se integraron los servicios Python con Supabase | Nueva subsección con los tres caminos (Auth, Data API mediante el puerto `HistoricalLogsSource`, selección por configuración), Tabla 13.a y prueba en Render | Resuelto (§VI.3) |
| 8 | Diseño del póster según la plantilla del docente | Póster rehecho sobre la plantilla, con 6 secciones y capturas reales de los 3 PMV | Resuelto (Anexo H) |
| 9 | Discusión respecto a los entregables | Discusión por entregable comprometido de cada PMV: qué se prometió, cómo se probó y qué resultó | Resuelto (§VIII.6) |
| 10 | 4 conclusiones | Una conclusión por objetivo específico; las recomendaciones pasan a una sección propia | Resuelto (§X.1 y §X.3) |
| 11 | FURPS+/OWASP: resultados, anexos, hallazgos y corrección | Resultados oficiales, hallazgos y estado de corrección; faltan las capturas de algunas correcciones (p. ej., columna `password`) | Parcial (§VIII.7 y Anexo F) |
| 12 | Enlace directo a los adaptadores Supabase/SQLite | Enlaces a los archivos y líneas en la rama `main` | Resuelto (Anexo G) |
| 13 | Repasar las competencias | El informe sigue los atributos ICACIT del sílabo; se espera confirmación del docente sobre las «6 competencias» | Pendiente de confirmación |
| 14 | Imagen del póster en el informe | Póster insertado como figura | Resuelto (Anexo H, Figura H.1) |
| 15 | Cómo se miden los falsos positivos | Método explícito: hallazgos contrastados con el código, 7 verdaderos y 1 falso de 8 (12,5 %); para el modelo, umbral de 80 % y matriz de confusión como trabajo futuro | Resuelto (§V.2) |
| 16 | Dataset del benchmark (revisión ICACIT del 30/11) | Se corrigió a 864 registros simulados de un nodo cada 5 min (01–03/09/2026), verificados contra `sample_dataset.json` | Resuelto (§VIII.1, Tabla 29 y §X.1) |

---

# I. ANÁLISIS DEL PROBLEMA

Las variaciones de carga en los servicios digitales universitarios pueden provocar situaciones de saturación o baja utilización de recursos computacionales. El problema central consiste en cómo identificar y anticipar estos cambios para fundamentar decisiones de asignación de capacidad, evaluando rigurosamente su efecto energético mediante experimentación verificable.

A escala internacional, la Agencia Internacional de Energía estimó que los centros de datos consumieron aproximadamente 415 TWh de electricidad en 2024, equivalentes al 1,5 % de la demanda eléctrica mundial [10], con proyecciones que alcanzan 945 TWh para 2030. Si bien estas cifras evidencian la relevancia global de la eficiencia energética en infraestructuras digitales, no constituyen mediciones del consumo en la Universidad Continental.

Green AI investiga el problema en un entorno experimental controlado mediante métricas simuladas. La plataforma utiliza Prometheus para la recolección de telemetría temporal, Python para el preprocesamiento de variables y modelos de aprendizaje automático para pronosticar la utilización de CPU. La comparación formal entre valores observados y predichos mediante MAE y RMSE permite evaluar la exactitud predictiva frente a modelos de referencia. Este entorno permite comprobar la viabilidad técnica del sistema sin intervenir infraestructura institucional en producción ni imputar ahorros de energía no medidos físicamente.

## 1.1 Identificación y formulación del problema

La administración de infraestructura computacional requiere un balance constante entre la capacidad aprovisionada, el comportamiento dinámico de los servicios y el consumo energético. En las instituciones de educación superior, plataformas como el Aula Virtual y los portales académicos experimentan fluctuaciones severas asociadas al calendario académico (procesos de matrícula, evaluaciones parciales y entrega de calificaciones). Estas variaciones generan decisiones reactivas que pueden derivar en sobredimensionamiento o degradación del servicio.

A nivel institucional, los registros históricos públicos evidenciaron que el Aula Virtual de la Universidad Continental pasó en periodos de alta demanda de aproximadamente 1 000 estudiantes simultáneos a picos de 8 000 concurrentes, motivando incrementos reactivos de capacidad en nube (dato **referencial no verificado**: proviene de registros públicos no archivados y no se dispone de una fuente citable en ISO 690; se conserva solo como contexto y no sustenta ningún resultado del proyecto). No obstante, en la actualidad no se dispone de una auditoría energética institucional ni de telemetría física por servidor que cuantifique el desperdicio energético. Por ello, el presente proyecto se desarrolla y evalúa sobre un entorno controlado de 50 nodos simulados con telemetría multirrecurso, delimitación que asegura reproducibilidad experimental sin comprometer servicios productivos.

### Caracterización del proceso (AS-IS frente a TO-BE)

El análisis del proceso operativo mediante el modelo SIPOC identifica que los proveedores de carga (estudiantes, docentes y sistemas académicos) generan entradas heterogéneas (solicitudes HTTP, consultas a bases de datos y tareas de laboratorio). En el estado actual (**AS-IS**), la gestión opera reactivamente: los administradores observan consolas de monitoreo descriptivo tras la ocurrencia de incidentes o aplican umbrales estáticos sin capacidad prospectiva. 

En la propuesta (**TO-BE**), la telemetría se recopila periódicamente, se almacena de forma estructurada, se procesa en ventanas temporales continuas y se somete a inferencia predictiva para un horizonte de 15 minutos. Posteriormente, las estimaciones pasan a un motor de políticas que evalúa restricciones operativas y de nivel de servicio (SLA), emitiendo sugerencias explicables bajo el principio *Recommendation-Only*. La decisión final de intervención permanece bajo control de administradores humanos, manteniendo trazabilidad completa.

### Causas y factores asociados: Diagrama de Ishikawa

El análisis de causalidad estructurado bajo el esquema de las 6M para el efecto «Adaptación reactiva o ineficiente de recursos computacionales a la demanda» identifica los siguientes factores:

Tabla 1. Análisis de causalidad del problema bajo el esquema de las 6M

| Dimensión (6M) | Factores y causas identificadas |
|---|---|
| **Método** | Asignación basada en estado instantáneo o umbrales estáticos fijos; toma de decisiones sin predicción de demanda; ausencia de políticas operativas formalizadas. |
| **Medición** | Carencia de telemetría energética directa por servidor; métricas dispersas sin integración en ventanas temporales; falta de indicadores de costo computacional de la propia analítica. |
| **Máquina** | Capacidad aprovisionada con holguras estáticas que no siguen la variabilidad de la carga; interacción multivariable no lineal entre CPU, memoria, red y disco. |
| **Mano de obra** | Dependencia de ajustes manuales reactivos ante alertas de saturación; carga operativa excesiva en el diagnóstico de incidentes. |
| **Materiales (Datos)** | Series temporales con valores ausentes y ruido; mezcla de procedencias de datos; falta de datasets institucionales públicos con mediciones de potencia física. |
| **Medio (Entorno)** | Estacionalidad marcada por el calendario académico universitario; restricciones de SLA y seguridad que condicionan la reasignación de cargas. |

La causa raíz identificada consiste en la limitada integración sistemática entre series temporales históricas, modelos predictivos ligeros y evaluación explícita de restricciones operativas en el flujo de decisión técnica.

### Árbol de problemas y análisis de relaciones causa-efecto

Con la finalidad de complementar el análisis desarrollado mediante el diagrama de Ishikawa, se elaboró el árbol de problemas del proyecto Green AI, el cual permite representar jerárquicamente las causas raíz, las causas indirectas y directas, el problema central y sus posibles efectos sobre la gestión de recursos computacionales en entornos universitarios.

A diferencia del diagrama de Ishikawa, que facilita la identificación y clasificación de los factores asociados a la problemática, el árbol de problemas establece las relaciones de causalidad que permiten comprender cómo la limitada integración de mecanismos predictivos y las restricciones en la gestión de recursos pueden afectar la capacidad de anticipación y adaptación ante variaciones de la demanda computacional.

![Árbol de problemas del proyecto Green AI](../informe-corregido/evidencias/arbol-problemas.png){width=75%}

*Figura 1. Árbol de problemas del proyecto Green AI: relaciones entre causas y efectos.*

**Análisis de las relaciones causa-efecto**

***Causas raíz e indirectas.*** Se identifican como factores estructurales la limitada integración de datos históricos de telemetría con modelos predictivos de Machine Learning y la ausencia de mecanismos integrados de observabilidad y restricciones operativas. Estas condiciones pueden favorecer una gestión reactiva basada en umbrales estáticos, cuya capacidad de adaptación se ve limitada por la variabilidad temporal y heterogeneidad de las cargas de trabajo.

***Causas directas y problema central.*** La limitada anticipación de cambios futuros en la demanda y el posible desajuste entre los recursos asignados y los requerimientos computacionales constituyen las causas directas del problema central: la dificultad para adaptar eficientemente los recursos computacionales frente a la demanda variable de los *workloads* universitarios.

***Efectos directos e indirectos.*** Entre las consecuencias potenciales se identifican la subutilización o saturación puntual de recursos, la variabilidad en los tiempos de respuesta y la necesidad de ajustes operativos reactivos. Estas situaciones pueden incrementar el riesgo de degradación de los niveles de servicio (SLA/SLO), elevar el consumo energético respecto de escenarios de gestión más eficientes y aumentar la complejidad de administración de la infraestructura.

**Sustentación cuantitativa y delimitación metodológica**

Como soporte experimental del análisis, Green AI dispone de un conjunto de datos sintéticos compuesto por 100 000 registros de telemetría asociados a 50 recursos computacionales simulados, identificados mediante códigos de hardware. El conjunto incluye variables como utilización de CPU y RAM, temperatura, potencia representada en watts, valores predictivos y cumplimiento de restricciones operativas.

Estos datos permiten analizar patrones simulados de utilización y explorar escenarios de demanda computacional. Sin embargo, no constituyen mediciones directas de los servidores físicos de la Universidad Continental ni acreditan por sí mismos la existencia de pérdidas energéticas o incumplimientos reales de SLA.

Por tanto, las relaciones representadas en el árbol deben interpretarse como un modelo causal de la problemática que fundamenta la solución propuesta, cuya magnitud e impacto requieren validación mediante experimentación controlada y, posteriormente, telemetría de infraestructura física autorizada.

### Análisis cuantitativo del dataset del proyecto

Para estudiar cuantitativamente los patrones de demanda en ausencia de telemetría física institucional, el proyecto generó un conjunto de datos sintético representativo de 50 servidores universitarios durante el periodo del 10/07/2026 al 17/09/2026 (`software/data-processing/datasets/raw/synthetic_greenai/BD_GreenAi.xlsx`, 100 000 registros). El análisis descriptivo de este dataset refleja las siguientes características operativas:

Tabla 2. Indicadores cuantitativos observados en el conjunto de datos sintético

| Indicador cuantitativo | Valor observado en dataset sintético |
|---|---|
| CPU promedio / mediana / percentil 95 (p95) | 50,1 % / 50,1 % / 86,4 % (rango: 5,0 % – 99,0 %) |
| Proporción de tiempo en baja utilización (CPU < 30 %) | 24,6 % de los registros temporales |
| Proporción de tiempo en alta utilización (CPU > 80 %) | 11,3 % de los registros temporales |
| Memoria RAM promedio / percentil 95 (p95) | 45,2 % / 81,7 % |
| Potencia media / percentil 95 (columna referencial `energia_watts`) | 318 W / 630 W (capacidad nominal asignada: 450 W – 800 W) |
| Registros con incumplimiento de SLA (`cumple_sla = false`) | 6,13 % del total de muestras |

![Consola de Windows (15/11/2026): pandas sobre BD_GreenAi.xlsx calcula 100 000 registros de 50 servidores, CPU media 50,1 %, p95 86,4 %, RAM 45,2 %/81,7 %, potencia 318/630 W y 6,13 % de registros sin SLA](../informe-corregido/evidencias-nube/captura-M02-dataset-estadisticos.png)
*Figura 1.a. Cálculo de los indicadores de la Tabla 2 con pandas sobre el dataset sintético (herramienta: Python 3 + pandas).*

Se subraya que estas cifras provienen de un generador sintético y no representan mediciones físicas de servidores de la Universidad Continental. Su propósito exclusivo es calibrar los componentes de ingesta, preprocesamiento y entrenamiento de modelos.

### Restricciones del proyecto

El desarrollo de la solución se encuentra sujeto a las siguientes restricciones técnicas e institucionales:
1. No intervenir la infraestructura institucional de producción de la universidad sin autorización expresa.
2. Declarar la procedencia simulada o sintética de los datos, evitando presentar métricas generadas como mediciones físicas.
3. No equiparar directamente el porcentaje de uso de CPU con consumo eléctrico sin un modelo de potencia validado o instrumentación física.
4. No declarar porcentajes de ahorro energético institucional ni reducción de emisiones sin una comparación experimental directa con línea base.
5. Mantener un modo operativo estrictamente de solo recomendación (*Recommendation-Only*), sin ejecutar acciones automáticas sobre servidores.
6. Ajustarse al ciclo académico (cierre del periodo lectivo el 30/11/2026) con un equipo de 4 integrantes y costo monetario directo de S/ 0,00 mediante herramientas de código abierto.

### Formulación del problema

**Problema general:**  
¿Cómo desarrollar y validar un prototipo experimental que integre monitoreo de infraestructura, procesamiento de series temporales y predicción de demanda computacional para apoyar decisiones explicables de asignación de recursos en un entorno universitario, manteniendo trazabilidad y considerando restricciones de servicio y eficiencia energética?

**Problemas específicos:**  
- **PE1 (alineado a PMV1):** ¿Cómo recolectar, almacenar y consultar de forma continua y reproducible la telemetría multirrecurso proveniente de nodos de cómputo en un entorno experimental controlado?  
- **PE2 (alineado a PMV2):** ¿Con qué nivel de error modelos de Machine Learning pueden pronosticar la utilización de CPU a corto plazo frente a modelos de referencia simples y cómo transformar dichas estimaciones en recomendaciones explicables bajo supervisión humana?  
- **PE3 (alineado a PMV3):** ¿En qué medida una estrategia basada en predicción optimiza la utilización de recursos y reduce el consumo energético estimado en comparación con una línea base reactiva bajo condiciones experimentales controladas?

## 1.2 Objetivos del proyecto

### Objetivo general

Desarrollar y validar un prototipo experimental (Green AI) que integre monitoreo de infraestructura, procesamiento de series temporales y predicción de demanda computacional para apoyar recomendaciones explicables de asignación de recursos en entornos universitarios, garantizando trazabilidad, cumplimiento de niveles de servicio y evaluación de eficiencia energética.

### Objetivos específicos

1. **OE1 (PMV1 – Observabilidad y viabilidad técnica):** Implementar la recolección continua, persistencia estructurada y consulta de métricas de infraestructura para 50 nodos simulados mediante la integración de Simulator, Prometheus, Monitoring y API Gateway con autenticación, validando contratos OpenAPI y pruebas de integración.  
2. **OE2 (PMV2 – Predicción y recomendación explicable):** Evaluar y servir mediante API modelos de Machine Learning para predecir la utilización de CPU a 15 minutos frente a baselines (persistencia y media móvil), logrando un error cuantitativamente menor en validación cronológica y emitiendo recomendaciones operativas explicables bajo supervisión humana (*Recommendation-Only* con `executionAllowed=false`).  
3. **OE3 (PMV3 – Experimentación comparativa y eficiencia):** Comparar experimentalmente la estrategia Green AI frente a una línea base estática/reactiva bajo escenarios de carga equivalentes, evaluando su impacto en utilización de recursos, cumplimiento de SLA y consumo energético físico/trapezoidal ($E = \int P(t) dt$).
4. **OE4 (PMV3 – Procesos de software, calidad y entregables finales):** Definir, documentar y verificar los procesos de ingeniería del proyecto (desarrollo con flujo Git `test`→`main` y *pull requests* revisados, integración y despliegue continuo, y gestión en Trello con DoD); realizar la ingeniería inversa del sistema (7 fases), los reportes de calidad FURPS+/OWASP con re-medición, las pruebas con usuarios finales (con acta de reunión) y las pruebas de rendimiento y métricas de ML; y entregar el informe final con guía de uso, el artículo científico en inglés, el póster y el video de sustentación con 7 operaciones demostradas. Este objetivo se ejecutó en el Sprint 7 (17/11–23/11/2026) y se cierra en el Sprint 8; sus resultados reales, incluidos los pendientes, se reportan en §VIII.2.3.

### Alineación con los Objetivos de Desarrollo Sostenible (ODS)

El proyecto se vincula formalmente con la Agenda 2030 a través de los siguientes objetivos:
- **ODS 7 (Energía asequible y no contaminante):** Meta 7.3 (duplicar la tasa de mejora de la eficiencia energética), aportando metodologías para mitigar el consumo eléctrico superfluo en centros de cómputo educativos.
- **ODS 9 (Industria, innovación e infraestructura):** Fomento de infraestructura tecnológica resiliente y sostenible mediante software de observabilidad y analítica predictiva moderna.
- **ODS 12 (Producción y consumo responsables):** Racionalización del uso de recursos computacionales, combatiendo la sobreasignación de hardware y obsolescencia prematura.
- **ODS 13 (Acción por el clima):** el proyecto aporta **un método de estimación**, no una reducción medida: la energía se modela con $P(u)$ y la huella de CO2e se etiqueta como «estimada» en el dashboard (F-06). No se dispone de mediciones eléctricas físicas ni de un factor de emisión oficial aplicado a datos reales, por lo que **no se declara ninguna reducción de emisiones**. Indicador propuesto para trabajo futuro: kWh medidos por PDU frente a kWh modelados, con el factor de emisión del SEIN publicado por el COES.

---

# II. CONOCIMIENTOS DE INGENIERÍA APLICADOS / RELACIONADOS

El desarrollo de Green AI requiere la articulación rigurosa de fundamentos matemáticos, computacionales, ciencias naturales y principios avanzados de ingeniería de software. Cada concepto aplicado se relaciona directamente con los componentes implementados en el monorepo.

## a. Conocimientos en matemáticas y computación

### Series temporales y formulación de regresión supervisada

Las métricas de infraestructura constituyen series temporales multivariables donde cada registro representa una observación ordenada cronológicamente: $x(t) \in \mathbb{R}^d$. El problema de predicción de CPU se formula como una tarea de regresión supervisada multivariable:

$$\hat{y}(t+h) = f(x(t), x(t-1), \dots, x(t-k))$$

Donde $h$ representa el horizonte de predicción seleccionado (3 pasos temporales de 5 minutos, equivalentes a 15 minutos en el futuro) y $k$ la cantidad de retardos temporales considerados. En el monorepo, este tratamiento se implementa en `software/prediction/src/preprocessing` y se configura en `config/config.yaml`.

### Ingeniería de características y división temporal sin fuga

Para capturar la dinámica de la carga sin incurrir en fuga de información (*data leakage*), se generan:
1. Retardos temporales (*lags* 1, 2 y 3) para la utilización de CPU y memoria.
2. Estadísticas de ventana móvil: promedio móvil, desviación estándar, mínimo y máximo sobre periodos de 15, 30 y 60 minutos.
3. Variables temporales cíclicas: la hora del día ($H \in [0, 23]$) y el día de la semana ($D \in [0, 6]$) se proyectan mediante transformaciones sinusoidales:
   $$\text{hora}_{\sin} = \sin\left(\frac{2\pi H}{24}\right), \quad \text{hora}_{\cos} = \cos\left(\frac{2\pi H}{24}\right)$$
   $$\text{día}_{\sin} = \sin\left(\frac{2\pi D}{7}\right), \quad \text{día}_{\cos} = \cos\left(\frac{2\pi D}{7}\right)$$

La partición de datos se realiza cronológicamente en proporciones 70 % entrenamiento, 15 % validación y 15 % prueba, prohibiendo el reordenamiento aleatorio (*shuffle*). Esta restricción matemática se valida mediante la suite automatizada `tests/unit/test_anti_leakage.py`.

### Tasas de variación y conversión de unidades

Determinadas métricas extraídas de los sistemas operativos corresponden a contadores acumulativos monotónicos. Para obtener la magnitud instantánea de utilización, se aplica la tasa de cambio temporal:

$$\text{Tasa} = \frac{\Delta \text{Contador}}{\Delta t}$$

El servicio Monitoring conserva las unidades del catálogo original de Prometheus, mientras que Data Processing efectúa conversiones normalizadas hacia porcentajes utilizables por el predictor (por ejemplo, ratio $[0, 1]$ escalado a $[0, 100] \%$).

### Métricas de error en regresión y aclaración sobre clasificación

Para evaluar la exactitud predictiva de los modelos frente a las observaciones reales, se aplican métricas estadísticas expresadas en puntos porcentuales (pp) de CPU:

$$\text{MAE} = \frac{1}{n} \sum_{i=1}^n |y_i - \hat{y}_i|$$

$$\text{RMSE} = \sqrt{\frac{1}{n} \sum_{i=1}^n (y_i - \hat{y}_i)^2}$$

$$\text{sMAPE} = \frac{100\%}{n} \sum_{i=1}^n \frac{2|y_i - \hat{y}_i|}{|y_i| + |\hat{y}_i|}$$

El MAE proporciona la magnitud del error absoluto medio lineal, mientras que el RMSE penaliza fuertemente las desviaciones severas en picos de demanda. Las evaluaciones se estratifican por regímenes de carga (baja, normal, alta y picos). 

**Aclaración metodológica:** Las métricas de clasificación binaria (Precisión, Exhaustividad y Puntaje F1) solo son aplicables si se define una tarea discreta de detección de eventos. Dado que el núcleo de Prediction resuelve un problema de regresión continua, métricas como F1 no aplican ni se utilizan en la evaluación del sistema, retirando cualquier valor histórico no fundamentado.

## b. Conocimientos en ciencias naturales

### Relación entre potencia, energía y cálculo integral

El consumo energético se fundamenta en la relación física entre potencia instantánea $P(t)$ expresada en watts (W) y el tiempo transcurrido:

$$E = \int_{t_1}^{t_2} P(t) \, dt$$

Para series discretas muestreadas a intervalos $\Delta t_i = t_{i+1} - t_i$, se implementa la aproximación numérica mediante la regla del trapecio en `software/prediction/src/service/recommendations.py`:

$$E \approx \sum_{i=1}^{m-1} \frac{P(t_i) + P(t_{i+1})}{2} \cdot \Delta t_i$$

La energía resultante en watt-segundos (Joules) se transforma a kilowatt-hora dividiendo entre $3,6 \times 10^6\text{ J/kWh}$. El sistema exige que existan lecturas válidas de potencia física para calcular energía; en caso contrario, se abstiene de declarar consumos reales.

### Estimación de emisiones de gases de efecto invernadero

La estimación de emisiones de dióxido de carbono equivalente ($CO_2e$) se modela como:

$$\text{Emisiones } CO_2e = E \cdot FE$$

Donde $FE$ corresponde al factor de emisión del sistema eléctrico interconectado correspondiente. En concordancia con la norma internacional ISO/IEC 21031:2024 (*Software Carbon Intensity* - SCI) [11], el servicio rechaza solicitudes de cálculo de emisiones si el cliente no proporciona un factor de emisión respaldado por una fuente oficial y verificable.

## c. Conocimientos de ingeniería de software y sistemas distribuidos

### Arquitectura hexagonal (Puertos y Adaptadores)

Para garantizar independencia tecnológica y alta testabilidad, los microservicios aplican arquitectura hexagonal. El dominio central concentra la lógica de negocio y reglas de política operativa, comunicándose con el exterior únicamente mediante puertos (interfaces abstractas). Los adaptadores implementan el acceso a tecnologías concretas:
- **Monitoring (Java/Spring Boot):** Separa `QueryMetrics` (puerto de entrada) de `MetricsSource` (puerto de salida), permitiendo obtener datos desde Prometheus en producción o desde fixtures estáticos en pruebas unitarias.
- **Data Processing (Python/FastAPI):** Expone el puerto `HistoricalLogsSource`, implementado por el adaptador Supabase/PostgREST en la nube y por el adaptador SQLite en desarrollo local.
- **Prediction (Python/FastAPI):** Mantiene la política de recomendación pura en `src/recommendations/policy.py` completamente desacoplada del transporte HTTP y de bibliotecas de inferencia.

### Sistemas distribuidos, contratos y seguridad

La interoperabilidad se estructura sobre APIs REST documentadas mediante especificaciones OpenAPI 3.1. Se aplican técnicas de paginación basada en cursores (*keyset pagination* sobre timestamp e identificador), control de concurrencia y propagación del encabezado de correlación `X-Request-Id` para trazabilidad de solicitudes.

La seguridad perimetral se delega en el API Gateway, que valida tokens JWT emitidos por Supabase Auth (algoritmos ES256/RS256), aplicando control de acceso basado en roles (RBAC: `ADMIN` y `OPERATOR`) y políticas CORS restrictivas.

### Selección tecnológica ponderada

La selección de las herramientas base se resume en la Tabla 3 y se detalla en las Tablas 3.a a 3.d mediante matrices ponderadas (adecuación 30 %, ecosistema 25 %, integración 20 %, rendimiento 15 % y curva de aprendizaje 10 %; escala de 1 a 5). La Tabla 3 muestra los totales redondeados a un decimal. Los puntajes son juicio del equipo, no mediciones; el detalle por criterio se documentó con posterioridad a la selección, con apoyo de un asistente de IA, y está pendiente de validación del equipo.

Tabla 3. Selección de las tecnologías base del proyecto

| Componente | Alternativas evaluadas | Tecnología seleccionada | Justificación técnica |
|---|---|---|---|
| Inferencia y ML | Python (4,8) · Java (3,1) · Go (2,6) | Python (scikit-learn, pandas) | Madurez y soporte de bibliotecas especializadas en series temporales. |
| Observabilidad | Prometheus (4,7) · InfluxDB (3,9) · Zabbix (3,4) | Prometheus | Modelo *pull* eficiente, lenguaje PromQL y estándar de facto. |
| API Gateway | Go stdlib (4,3) · Spring Cloud (4,0) · Nginx (3,2) | Spring Cloud (base) / Go (alternativa) | Spring Cloud como pasarela base (Docker Compose); `render.yaml` declara la alternativa ligera en Go (16 MB imagen) para el entorno de desarrollo en Render. |
| Persistencia | Supabase/Postgres (4,6) · MySQL (3,8) · MongoDB (3,3) | PostgreSQL (Supabase) + SQLite local | Integridad relacional, soporte SQL y perfil SQLite sin dependencias externas. |

Tabla 3.a. Detalle ponderado de la Tabla 3: Inferencia y ML

| Criterio de evaluación | Peso | Python | Java | Go |
|---|---|---|---|---|
| Adecuación | 30 % | 5 | 3 | 2 |
| Ecosistema | 25 % | 5 | 3 | 2 |
| Integración | 20 % | 5 | 3 | 3 |
| Rendimiento | 15 % | 4 | 4 | 4 |
| Curva de aprendizaje | 10 % | 4 | 2 | 3 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,75** | **3,05** | **2,60** |

**Justificación.** Python obtiene el mayor total por adecuación, ecosistema e integración; empata en rendimiento con Java y Go dentro de esta matriz.

Tabla 3.b. Detalle ponderado de la Tabla 3: Observabilidad

| Criterio de evaluación | Peso | Prometheus | InfluxDB | Zabbix |
|---|---|---|---|---|
| Adecuación | 30 % | 5 | 4 | 3 |
| Ecosistema | 25 % | 5 | 4 | 4 |
| Integración | 20 % | 5 | 3 | 3 |
| Rendimiento | 15 % | 4 | 5 | 3 |
| Curva de aprendizaje | 10 % | 3 | 3 | 4 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,65** | **3,85** | **3,35** |

**Justificación.** Prometheus obtiene el mayor total; InfluxDB se valora mejor en rendimiento y Zabbix en curva de aprendizaje.

Tabla 3.c. Detalle ponderado de la Tabla 3: API Gateway

| Criterio de evaluación | Peso | Go stdlib | Spring Cloud | Nginx |
|---|---|---|---|---|
| Adecuación | 30 % | 5 | 4 | 3 |
| Ecosistema | 25 % | 3 | 5 | 3 |
| Integración | 20 % | 5 | 4 | 3 |
| Rendimiento | 15 % | 5 | 3 | 5 |
| Curva de aprendizaje | 10 % | 3 | 3 | 2 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,30** | **4,00** | **3,20** |

**Justificación.** Go obtiene el mayor total (4,30) frente a Spring Cloud Gateway (4,00). Spring Cloud fue la pasarela base, mejor valorada en ecosistema; la alternativa en Go es la que declara `render.yaml` para el entorno de desarrollo en Render.

Tabla 3.d. Detalle ponderado de la Tabla 3: Persistencia

| Criterio de evaluación | Peso | Supabase/Postgres | MySQL | MongoDB |
|---|---|---|---|---|
| Adecuación | 30 % | 5 | 4 | 3 |
| Ecosistema | 25 % | 5 | 4 | 4 |
| Integración | 20 % | 4 | 3 | 3 |
| Rendimiento | 15 % | 4 | 4 | 3 |
| Curva de aprendizaje | 10 % | 4 | 4 | 3 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,55** | **3,80** | **3,25** |

**Justificación.** Supabase/PostgreSQL obtiene el mayor total; empata con MySQL en rendimiento y curva de aprendizaje. La Tabla 12 evalúa solo el motor, con otros criterios, por lo que sus puntajes no son comparables con estos.

---

# III. EL INGENIERO Y LA SOCIEDAD

Esta sección responde a la competencia profesional «El Ingeniero y la Sociedad» de la rúbrica ICACIT del curso, que evalúa el análisis y la evaluación del impacto de la solución considerando desarrollo sostenible, sociedad, economía, salud y seguridad, marcos legales y medio ambiente. Los aspectos evaluados se cubren así: la justificación social, en el apartado III.a; la justificación económica, en III.b; la justificación ambiental, en III.c; los acontecimientos tecnológicos y científicos que influenciaron la propuesta, en III.d y en los antecedentes que la siguen; el marco legal y la responsabilidad ética, en III.e; y la salud, la seguridad y los riesgos operativos, en III.f.

## a. Justificación social

Green AI contribuye a la continuidad y estabilidad de los servicios digitales que dan soporte a los procesos formativos universitarios. Los beneficiarios directos son los equipos de tecnologías de la información y administradores de sistemas, mientras que los estudiantes y docentes constituyen beneficiarios indirectos al disponer de plataformas académicas estables durante periodos críticos de alta demanda.

Para mitigar el riesgo de degradación del servicio por desaprovisionamientos erróneos, la solución adopta un enfoque exclusivo de recomendación (*Recommendation-Only* con `executionAllowed=false`). Cada sugerencia emitida por el sistema se acompaña de explicabilidad técnica (nivel de demanda proyectado, margen de seguridad y umbrales evaluados), exigiendo la revisión y aprobación humana antes de cualquier intervención en infraestructura.

## b. Justificación económica

La solución busca optimizar los costos operacionales asociados al dimensionamiento excesivo de infraestructura en centros de datos. Al emplear exclusivamente tecnologías de código abierto y plataformas con capas gratuitas de evaluación, el costo de licenciamiento monetario del desarrollo es de S/ 0,00. 

En términos de ahorro económico, el proyecto no declara cifras de reducción monetaria no verificadas experimentalmente. Los beneficios económicos potenciales deberán calcularse a partir de la energía física evitada multiplicada por la tarifa eléctrica institucional, restando los costos computacionales adicionales del monitoreo y la inferencia (*Green-in AI*).

## c. Justificación ambiental

La relevancia ambiental radica en la reducción potencial de emisiones contaminantes indirectas asociadas al consumo eléctrico de servidores ociosos. Sin embargo, el proyecto reconoce que el propio funcionamiento del software analítico (Prometheus, API Gateway, servicios de procesamiento y modelos de Machine Learning) consume memoria y ciclos de CPU. Por ello, un balance energético neto queda pendiente; todo análisis de impacto ambiental debe distinguir estrictamente entre potencia medida (W), energía acumulada (kWh) y emisiones calculadas ($CO_2e$).

## d. Acontecimientos tecnológicos y científicos relacionados

El proyecto se enmarca en la evolución de la computación verde (*Green Computing*), la observabilidad distribuida y el aprendizaje automático aplicado a la gestión proactiva de recursos. Si bien plataformas como Kubernetes y sistemas de mensajería como RabbitMQ son tecnologías relevantes en arquitecturas de producción a gran escala, el sistema implementado en PMV1 y PMV2 opera sobre Docker Compose en local y servicios en la nube (Render y GitHub Pages), manteniendo RabbitMQ y Kubernetes exclusivamente como referencias conceptuales de escalabilidad futura.

## e. Marco legal, institucional y responsabilidad ética

Tabla 4. Normas legales y estándares aplicables y medidas técnicas de cumplimiento

| Norma legal / estándar | Ámbito de aplicación en el proyecto | Medidas técnicas de cumplimiento implementadas |
|---|---|---|
| **Ley N.° 29733 y D.S. N.° 016-2024-JUS** (Protección de Datos Personales) | Cuentas de usuario para administradores y operadores técnicos. | **Implementado:** la telemetría técnica no contiene datos personales; Supabase Auth gestiona correos y roles. **Parcial (H-02 / F-01):** el 12/11/2026 se verificaron en la consola de Supabase 3 políticas «Permitir todo» y las columnas `password` y `password_hash`. La columna `password` está corregida según el equipo, sin evidencia adjunta aún; las políticas RLS siguen pendientes. |
| **D. Leg. N.° 1412** (Ley de Gobierno Digital) | Interoperabilidad e intercambio de datos en el sector público/académico. | Adopción de arquitecturas abiertas basadas en estándares REST y especificaciones OpenAPI 3.1. |
| **Ley N.° 30096** (Delitos Informáticos) | Seguridad perimetral y prevención de accesos no autorizados. | **Implementado y verificado:** JWT y RBAC (ADMIN, OPERATOR, VIEWER) en los Gateways Java y Go (19 y 40 pruebas al 19/11/2026). **Parcial (H-01):** Prediction y Data Processing siguen accesibles directamente en Render; desde el Sprint 7 las rutas de decisiones de Prediction exigen el secreto `X-Green-Gateway-Secret` y responden 401 sin él (verificado el 25/11/2026). **Pendiente:** *rate limiting* y auditoría de 401/403 (OW-05, OW-12). |
| **ISO/IEC 21031:2024 (SCI)** | Especificación de intensidad de carbono del software. | **Implementado:** la energía y el CO2e se muestran con la etiqueta «modelada/estimada» (F-06). **Pendiente:** factor de emisión oficial aplicado a mediciones reales (HU-10 sin resultado medido). |

**Responsabilidad ética:** El equipo asume el compromiso de reportar exclusivamente resultados reproducibles, absteniéndose de imputar reducciones de consumo eléctrico o emisiones ambientales sin mediciones experimentales físicas directas. Asimismo, la ingeniería inversa (Unidad IV) registró dos hallazgos críticos: H-01 (Prediction y Data Processing pueden invocarse en Render sin pasar por el Gateway) y H-02 (políticas RLS «Permitir todo» y columna `password` en texto plano). H-01 está mitigado de forma parcial; de H-02, la columna está corregida según el equipo, sin evidencia adjunta aún, y las políticas RLS siguen pendientes (§VIII.7).

## f. Salud, seguridad y riesgos operativos

Los riesgos técnicos identificados comprenden la sobrecarga de servidores por recolección excesiva de métricas, saturación en memoria por procesamiento de series extensas y degradación de servicios por recomendaciones inadecuadas. Las medidas preventivas adoptadas incluyen: ejecución en contenedores aislados con límites de memoria (`deploy.resources.limits`), recolección con cadencia fija de 5 minutos, abstención de recomendación ante datos incompletos o desactualizados y mantenimiento de la decisión final bajo supervisión humana.

---

## ANTECEDENTES

La fundamentación teórica se estructura a partir de la literatura científica indexada sobre eficiencia energética y Machine Learning aplicado a centros de datos:

### Antecedentes sobre eficiencia energética y gestión de recursos

#### Antecedente 1. Beloglazov, Abawajy y Buyya (2012) [17]
Beloglazov, Abawajy y Buyya investigaron la gestión eficiente de recursos en centros de datos en la nube mediante técnicas de consolidación dinámica de máquinas virtuales. Los autores demostraron que mantener servidores subutilizados genera un desperdicio significativo de energía, proponiendo heurísticas para migrar cargas y suspender nodos ociosos manteniendo acuerdos de nivel de servicio (SLA). Este antecedente respalda en Green AI la necesidad de evaluar el compromiso entre ahorro energético y calidad del servicio, si bien Green AI restringe su alcance a recomendaciones consultivas sin apagado autónomo de servidores.

#### Antecedente 2. Ji et al. (2021) [2]
Ji et al. abordaron la optimización conjunta del consumo energético en centros de datos integrando servidores y sistemas de refrigeración. Desarrollaron un esquema que combina predicción de carga mediante redes recurrentes multivariables (MM-GRU) con políticas de planificación y migración de tareas. Los resultados comprobaron que anticipar la demanda computacional permite optimizar el aprovisionamiento térmico y eléctrico frente a estrategias meramente reactivas. Este trabajo sustenta en Green AI la separación funcional entre el monitoreo de telemetría, la predicción de carga y la toma de decisiones operativas.

#### Antecedente 3. Sharma y Garg (2020) [3]
Sharma y Garg diseñaron AGEN, un planificador consciente de la energía para centros de datos en la nube basado en redes neuronales artificiales (ANN). Evaluado en el simulador CloudSim sobre más de 18 millones de instancias, el enfoque reportó reducciones de consumo de hasta 45 % en escenarios de alta carga y 71 % en carga ligera, reduciendo significativamente el tiempo total de ejecución (*makespan*). Este estudio evidencia el potencial del aprendizaje automático para optimizar la asignación de recursos, aunque sus resultados provienen de simulaciones sintéticas, ratificando la prudencia de Green AI de no extrapolar ahorros simulados a entornos institucionales reales sin instrumentación física.

### Antecedentes sobre integración de Machine Learning para predicción de cargas

#### Antecedente ML-1. Khan et al. (2022) [1]
Khan et al. plantearon un enfoque centrado en Machine Learning para la predicción de cargas de trabajo y la estimación de estados energéticos (*energy states*) a nivel de máquinas virtuales utilizando trazas reales del centro de datos Bitbrains (1 250 VMs en *fastStorage* y 500 VMs en *Rnd* con muestreo a 5 minutos). Para la predicción de demanda evaluaron algoritmos lineales (Linear Regression, Ridge, ElasticNet) y redes neuronales recurrentes GRU, demostrando que GRU alcanzó el menor RMSE en todas las cargas analizadas. Para la estimación del estado energético, propusieron el algoritmo de agrupamiento TSSAP (*Time Series Similarity Affinity Propagation*), el cual **superó en un 87,48 % la precisión del algoritmo de agrupamiento tradicional Affinity Propagation (AP)**. 

*Corrección analítica:* Se enfatiza que el 87,48 % reportado por Khan et al. corresponde a la ganancia en la calidad del agrupamiento de estados energéticos y no a una supuesta precisión del 87,48 % en la predicción temporal de carga de CPU. Green AI adopta la misma cadencia temporal (5 minutos), pero prioriza modelos de árboles de decisión (Random Forest) para reducir el costo computacional de la propia inferencia.

#### Antecedente ML-2. Verdecchia, Sallou y Cruz (2023) [6]
Verdecchia, Sallou y Cruz realizaron una revisión sistemática exhaustiva de la literatura sobre computación verde aplicada a la inteligencia artificial (*Green AI*), analizando 98 publicaciones indexadas. La investigación formaliza la distinción entre *Green-by-AI* (uso de modelos inteligentes para optimizar sistemas externos) y *Green-in-AI* (optimización de la eficiencia y reducción de la huella computacional del propio modelo de aprendizaje automático). Reportaron que las reducciones de energía en la literatura oscilan ampliamente entre 13 % y 115 % según el dominio evaluado. Este estudio guía directamente el diseño de Green AI al imponer modelos predictivos livianos cuyo costo computacional no neutralice los beneficios de la optimización.

#### Antecedente ML-3. Bolón-Canedo et al. (2024) [7]
Bolón-Canedo et al. examinaron los desafíos contemporáneos de Green AI, alertando sobre el consumo energético exponencial asociado al entrenamiento de arquitecturas complejas de Deep Learning y señalando que las herramientas de estimación de carbono suelen subestimar las emisiones reales. Este antecedente fundamenta la decisión técnica de Green AI de descartar redes neuronales profundas de alto consumo en su etapa experimental, seleccionando en su lugar modelos tabulares eficientes (Random Forest) evaluados sobre métricas de error rigurosas y verificables.

### Síntesis comparativa de antecedentes frente a Green AI

Tabla 5. Síntesis comparativa de Green AI frente a los antecedentes

| Dimensión | Green AI | Khan et al. (2022) [1] | Ji et al. (2021) [2] | Sharma y Garg (2020) [3] |
|---|---|---|---|---|
| **Fuente de datos** | Telemetría simulada (50 nodos, cadencia 5 min) | Trazas reales Bitbrains (5 min) | Trazas reales de centro de datos | Simulación sintética en CloudSim |
| **Modelo predictivo** | Random Forest / baselines (árboles ligeros) | GRU recurrente frente a lineales | Red recurrente MM-GRU | Red neuronal artificial (ANN) |
| **Métricas clave** | MAE 3,22 pp; RMSE 4,59 pp (validación 15 min) | Menor RMSE con GRU; clustering +87,48 % | Reducción de consumo térmico | Consumo −45 % a −71 % (simulado) |
| **Gestión energética** | Estimación trapezoidal ($E = \int P dt$); sin ahorro inventado | Estimación de estados de energía | Optimización conjunta con climatización | Asignación y planificación de tareas |
| **Modo de operación** | *Recommendation-Only* con supervisión humana | Soporte a consolidación autónoma | Planificación y migración dinámica | Planificación autónoma de tareas |

---

# IV. METODOLOGÍA EMPLEADA

Para el desarrollo del proyecto se seleccionó un enfoque de ciclo de vida ágil frente a los modelos predictivo e híbrido, tras evaluar criterios ponderados adaptados al entorno experimental:

Tabla 6. Evaluación ponderada de los enfoques de ciclo de vida

| Criterio de evaluación | Peso | Predictivo | Ágil | Híbrido |
|---|---|---|---|---|
| Capacidad para gestionar cambios frecuentes | 25 % | 2 | 5 | 4 |
| Adecuación ante incertidumbre experimental alta | 20 % | 2 | 5 | 4 |
| Soporte para entregas incrementales verificables | 20 % | 2 | 5 | 5 |
| Integración de retroalimentación de asesor/usuarios | 20 % | 3 | 5 | 4 |
| Gestión de restricciones académicas y temporales | 15 % | 4 | 4 | 5 |
| **Puntaje ponderado** | **100 %** | **2,50** | **4,85** | **4,35** |

Para la gestión de ingeniería se adaptó el marco Scrum [12] sobre Kanban, XP y Scrumban, obteniendo el mayor puntaje (4,85 sobre 5,00) debido a su compatibilidad con la estructura de tres Productos Mínimos Viables (PMV) distribuidos en 8 Sprints de dos semanas:

Tabla 7. Evaluación ponderada de los marcos de gestión de ingeniería

| Criterio de selección del marco | Peso | Scrum | Kanban | XP | Scrumban |
|---|---|---|---|---|---|
| Adecuación a equipo de 4 personas + asistente IA | 20 % | 5 | 4 | 4 | 4 |
| Soporte para iteraciones con revisión formal docente | 20 % | 5 | 3 | 4 | 4 |
| Gestión visual del flujo de trabajo | 15 % | 4 | 5 | 3 | 5 |
| Integración de retroalimentación periódica | 15 % | 5 | 3 | 5 | 4 |
| Gestión del alcance mediante Product Backlog priorizado | 15 % | 5 | 4 | 4 | 4 |
| Compatibilidad con entregas progresivas en 3 PMV | 15 % | 5 | 3 | 4 | 4 |
| **Puntaje ponderado** | **100 %** | **4,85** | **3,65** | **4,00** | **4,15** |

### Adaptación académica y aportes por PMV

La ejecución de Scrum se adaptó a la disponibilidad de los estudiantes mediante sincronizaciones técnicas tres veces por semana y refinamiento del backlog integrado a la planificación del Sprint. El trabajo técnico se estructuró en tres hitos:
1. **PMV1 (Semanas 1–6):** Observabilidad y viabilidad técnica. Se diseñó el generador de telemetría, la recolección en Prometheus, el servicio de monitoreo en Spring Boot y el API Gateway, validando contratos OpenAPI y persistencia inicial.
2. **PMV2 (Semanas 7–12):** Predicción de demanda y recomendaciones explicables. Se implementó el pipeline de Machine Learning (Random Forest a 15 min), el servicio Data Processing con adaptadores de datos y el motor de recomendaciones consultivas (*Recommendation-Only* con `executionAllowed=false`).
3. **PMV3 (Semanas 13–14; resultados del Sprint 7 en §VIII.2.3, con pendientes):** Procesos de software, calidad y entregables finales de la Unidad IV. Definición del proceso de desarrollo y de CI/CD, ingeniería inversa del sistema, reportes de calidad FURPS+/OWASP (olas 2 y 3, con re-medición), pruebas con usuarios finales y pruebas de rendimiento y de ML, informe final con guía de uso, artículo científico, póster y video de sustentación. La comparación frente a la línea base ya se ejecutó sobre el conjunto de prueba (§VIII.3.1).

#### Aportes principales identificados

- **Adopción de asistentes de IA bajo supervisión humana:** Integración de Claude (modelo Opus 5.5) como asistente técnico para soporte en coordinación, refactorización y redacción asistida, verificando manualmente cada producto antes de su adopción.
- **Validación progresiva de viabilidad:** Cada incremento entregó suites de pruebas automatizadas y contratos OpenAPI antes de habilitar dependencias en capas superiores.
- **Desacoplamiento estricto entre predicción y ejecución operacional:** Establecimiento del principio *Recommendation-Only*, garantizando que ninguna predicción matemática altere directamente la infraestructura sin supervisión humana.

---

# V. USO DE HERRAMIENTAS MODERNAS

Esta sección responde a la competencia profesional «Uso de Herramientas Modernas» de la rúbrica ICACIT del curso (atributo AG-I11), que evalúa el uso integrado de herramientas de ingeniería, computación, gestión, modelado, desarrollo, calidad, datos, IA y comunicación, justificando su selección y sus limitaciones. Los aspectos evaluados se cubren así: el uso integrado de herramientas y la justificación de su selección, en el criterio de selección inicial y en V.1; el reconocimiento de sus limitaciones, incluida la evaluación de los asistentes de IA, en V.2; y la comprobación cuantitativa de su aplicación mediante resultados medidos, en V.3.

La selección de herramientas se evaluó con factores ponderados: adecuación técnica (25 %), funcionalidad (20 %), integración (15 %), costo monetario (10 %), seguridad (10 %), escalabilidad (10 %) y usabilidad (10 %), priorizando tecnologías de código abierto e instrumentos reproducibles. La Tabla 8.0 indica en qué matriz se evalúa cada herramienta (Tablas 3.a a 3.d, 6, 7, 12, 13 y 8.1 a 8.47).

## 1. Herramientas empleadas con evidencia en el repositorio

*Las cantidades de pruebas de este capítulo corresponden a la ejecución del 15/11/2026 (435 aprobadas). Tras el Sprint 7, la ejecución del 19/11/2026 registró 492 aprobadas (Tabla 30.a).*

Tabla 8. Herramientas empleadas, su aplicación y limitaciones reconocidas

| Categoría | Herramienta (versión) | Rol y aplicación en el proyecto | Limitación técnica reconocida |
|---|---|---|---|
| **Simulación** | Simulator propio (Python 3.12 CLI) | Generación de telemetría de 50 servidores (10 pruebas unitarias). | Datos sintéticos; no reproduce perturbaciones físicas no modeladas. |
| **Observabilidad** | Prometheus 3.13 | Recolección temporal y consultas PromQL de métricas de CPU y memoria. | Retención local orientada al corto plazo; no sustituye almacén histórico relacional. |
| **Backend Monitoreo** | Java 21, Spring Boot 3.x | Ingesta y catálogo de métricas (`software/monitoring`, 112 pruebas). | Alto consumo de memoria de la JVM (~239 MiB en reposo, `docker stats`, 15/11/2026). |
| **API Gateway** | Spring Cloud Gateway (Java 21) | Pasarela perimetral, JWT, RBAC y CORS (`software/gateway`, 12 pruebas). | Imagen pesada (520 MB) y huella de memoria elevada (~283 MiB en reposo). |
| **Gateway Ligero** | Go 1.25 stdlib (`gateway-go`) | Alternativa creada de alto rendimiento (32 pruebas; 0 diferencias en 39 casos). | Imagen reducida (16,2 MB) y ~8 MiB RAM; pendiente de prueba de carga con tráfico concurrente real. |
| **Ingesta y Datos** | Python 3.12, FastAPI, pandas | Normalización y ventanas temporales (`software/data-processing`, 121 pruebas). | Pandas carga estructuras completas en memoria RAM. |
| **Machine Learning** | scikit-learn, XGBoost, NumPy | Entrenamiento y evaluación de modelos (`software/prediction`, 100 pruebas). | Modelos de árboles no extrapolan tendencias fuera del rango de entrenamiento. |
| **Persistencia** | Supabase (PostgreSQL + Auth) / SQLite | Almacén relacional, usuarios y roles; perfil SQLite local sin red externa. | Plan gratuito en nube; SQLite carece de RLS nativo y procedimientos PL/pgSQL. |
| **Contenedores** | Docker, Docker Compose | Empaquetado y ejecución reproducible de microservicios locales (`green-ai-mono`). | Compose local no resuelve orquestación distribuida multihost. |
| **Frontend Web** | HTML5, JavaScript nativo, CSS3, Nginx | Interfaz de visualización y consumo de API Gateway (48 pruebas). | Frontend estático; requiere refresco programado para datos en vivo. |
| **Contratos** | OpenAPI 3.1 | Documentación de interfaces y esquemas de intercambio de datos. | Exige sincronización manual al modificar contratos de dominio. |
| **Gestión y Código** | Trello, Git / GitHub | Tablero Kanban y monorepo estructurado con ramas `main` y `test`. | Trello ofrece métricas cuantitativas limitadas frente a Jira. |
| **Asistentes de IA** | Claude Code, Antigravity CLI 1.5.2, Graphify 0.9.96 | Asistencia en redacción, refactorización, indexación AST y revisión de código. | Riesgo de falsos positivos y respuestas vacías; requiere validación humana obligatoria. |

*Nota de honestidad técnica:* Herramientas como SonarQube, JMeter, Kubernetes y OWASP ZAP no se reportan como utilizadas con evidencia en esta etapa, quedando catalogadas como trabajo futuro, fuera del alcance del periodo lectivo.

### Evaluación ponderada de las herramientas utilizadas

**Método.** Cada alternativa se califica de 1 (deficiente) a 5 (muy adecuada) en los siete criterios; en costo monetario, 5 significa sin desembolso para el alcance académico. El puntaje ponderado es la suma de cada puntaje por su peso. **Los puntajes son juicio del equipo, no mediciones ni pruebas comparativas**: las alternativas no se implementaron salvo cuando se indica. La evaluación se documentó con posterioridad a la adopción de las herramientas; los criterios y puntajes fueron redactados con apoyo de un asistente de IA y están pendientes de validación del equipo. Los totales se calcularon mediante un script. Una diferencia pequeña entre totales no debe interpretarse como superioridad concluyente. Cuando la herramienta usada no obtiene el mayor puntaje, se declara en la justificación.

Tabla 8.0. Resumen de herramientas utilizadas y tabla de evaluación correspondiente

| Herramienta | Categoría | Aplicación | Tabla | Puntaje (sobre 5,00) | ¿Mayor puntaje? |
|---|---|---|---|---|---|
| Python (lenguaje de inferencia y ML) | Lenguajes | Data Processing, Prediction, Simulator | 3 y 3.a | 4,75 | Sí |
| Prometheus 3.13 | Observabilidad | métricas y PromQL | 3 y 3.b | 4,65 | Sí |
| Go 1.25, biblioteca estándar | Pasarela | `software/gateway-go` | 3 y 3.c | 4,30 | Sí |
| Spring Cloud Gateway 2025.1.3 + Spring Security (OAuth2) | Pasarela | `software/gateway` | 3 y 3.c | 4,00 | No |
| Supabase (PostgreSQL administrado) | Persistencia | nube | 3, 3.d y 12 | 4,55 (3.d) | Sí |
| PostgreSQL (motor) | Persistencia | modelo relacional | 12 | 4,75 | Sí |
| Scrum con apoyo Kanban | Gestión (marco) | Sprints y PMV | 6 y 7 | 4,85 | Sí |
| Arquitectura hexagonal en microservicios | Diseño (estilo) | servicios del backend | 13 | 4,30 | Sí |
| Java 21 + Spring Boot 4.1.1 | Lenguajes, frameworks y bibliotecas de servidor | `software/monitoring` | 8.1 | 4,80 | Sí |
| FastAPI 0.141.1 (con Pydantic y Uvicorn 0.53.0) | Lenguajes, frameworks y bibliotecas de servidor | `software/data-processing`, `software/prediction` | 8.2 | 4,80 | Sí |
| httpx 0.28.1 | Lenguajes, frameworks y bibliotecas de servidor | adaptadores de Data Processing y pruebas | 8.3 | 4,70 | Sí |
| Simulator propio (Python 3.12 + prometheus-client) | Lenguajes, frameworks y bibliotecas de servidor | `software/simulator` | 8.4 | 4,40 | Sí |
| pandas + NumPy | Lenguajes, frameworks y bibliotecas de servidor | Data Processing y Prediction | 8.5 | 4,60 | Sí |
| fpdf2 2.9.0 | Lenguajes, frameworks y bibliotecas de servidor | reporte histórico (HU-13) | 8.6 | 4,40 | Sí |
| HTML5, CSS3 y JavaScript nativo | Frontend | `software/frontend` | 8.7 | 4,30 | No |
| Chart.js 4.4.8 | Frontend | dashboard de telemetría | 8.8 | 4,50 | Sí |
| Font Awesome 6.4.0 y Google Fonts (Inter, Fira Code) | Frontend | páginas del frontend | 8.9 | 4,70 | Sí |
| Nginx 1.28.0 | Frontend | contenedor local del frontend | 8.10 | 4,70 | Sí |
| Supabase Auth (cliente supabase-js 2.117.1) | Datos, autenticación y persistencia | registro, inicio de sesión y JWT | 8.11 | 4,50 | Sí |
| PostgREST (incluido en Supabase; imagen v13.0.7 en pruebas de contrato) | Datos, autenticación y persistencia | adaptador Supabase de Data Processing | 8.12 | 4,50 | Sí |
| SQLite | Datos, autenticación y persistencia | perfil local y repositorio de decisiones HU-07 | 8.13 | 4,30 | Sí |
| scikit-learn 1.9.1 (Random Forest); XGBoost 2.1.4 como alternativa entrenada | Aprendizaje automático | `software/prediction` | 8.14 | 4,50 | Sí |
| MLflow | Aprendizaje automático | trazabilidad del entrenamiento | 8.15 | 4,60 | Sí |
| Jupyter + statsmodels | Aprendizaje automático | cuaderno de análisis exploratorio | 8.16 | 4,50 | Sí |
| Matplotlib + seaborn | Aprendizaje automático | gráficas de evaluación | 8.17 | 4,40 | Sí |
| joblib | Aprendizaje automático | artefacto del modelo | 8.18 | 4,30 | Sí |
| YAML (PyYAML 6.0.3) | Aprendizaje automático | `software/prediction/config` | 8.19 | 4,70 | Sí |
| Docker + Docker Compose | Contenedores, nube, repositorio y automatización | imágenes y stack local | 8.20 | 4,70 | Sí |
| Render (plan gratuito) | Contenedores, nube, repositorio y automatización | `render.yaml` | 8.21 | 4,40 | Sí |
| GitHub Pages | Contenedores, nube, repositorio y automatización | `.github/workflows/pages.yml` | 8.22 | 4,20 | No |
| Git + GitHub | Contenedores, nube, repositorio y automatización | monorepo, ramas `main` y `test` | 8.23 | 4,90 | Sí |
| GitHub Actions | Contenedores, nube, repositorio y automatización | `.github/workflows/ci.yml` | 8.24 | 4,80 | Sí |
| Maven | Contenedores, nube, repositorio y automatización | `pom.xml` de Monitoring y Gateway | 8.25 | 4,60 | Sí |
| pip con versiones declaradas (Data Processing y Prediction) y uv + Hatchling (Simulator) | Contenedores, nube, repositorio y automatización | `requirements*.txt`, `uv.lock` | 8.26 | 4,05 | No |
| PowerShell y scripts Python | Contenedores, nube, repositorio y automatización | `herramientas_IA`, scripts de verificación | 8.27 | 4,60 | Sí |
| Grafana 12.4.0 | Observabilidad y contratos | entorno local de observabilidad | 8.28 | 4,80 | Sí |
| Micrometer/Actuator (Java) y prometheus-client (Python) | Observabilidad y contratos | exposición de métricas | 8.29 | 4,50 | Sí |
| OpenAPI 3.1 + Swagger UI | Observabilidad y contratos | documentación de las API | 8.30 | 4,80 | Sí |
| pytest + pytest-cov (unittest en el Simulator) | Pruebas y calidad | pruebas de servicios Python | 8.31 | 4,80 | Sí |
| JUnit 5 + Spring Boot Test (con json-schema-validator en Monitoring) | Pruebas y calidad | Monitoring y Gateway Java | 8.32 | 4,80 | Sí |
| Paquete `testing` con `go vet` y detector de carreras | Pruebas y calidad | `software/gateway-go` | 8.33 | 4,60 | Sí |
| `node --test` (Node.js 22) | Pruebas y calidad | `software/frontend/tests` | 8.34 | 4,30 | No |
| promtool | Pruebas y calidad | reglas de Prometheus | 8.35 | 4,50 | Sí |
| Contenedores PostgreSQL 17.6 + PostgREST | Pruebas y calidad | `compose.contract-postgres.yml` | 8.36 | 4,60 | Sí |
| Script propio en Python (`carga_transacciones.py`) | Pruebas y calidad | carga de 601 transacciones contra Render | 8.37 | 3,65 | No |
| Trello | Gestión, diseño, documentación y difusión | tablero Kanban del proyecto | 8.38 | 4,20 | No |
| PlantUML | Gestión, diseño, documentación y difusión | diagramas de componentes, despliegue y EDT | 8.39 | 4,60 | Sí |
| Pandoc + python-docx + Microsoft Word (pypdfium2 para revisión) | Gestión, diseño, documentación y difusión | `herramientas_IA/exportacion` | 8.40 | 4,50 | Sí |
| Scripts con Pillow | Gestión, diseño, documentación y difusión | `gantt_render.py`, `terminal_a_png.py` | 8.41 | 4,10 | No |
| openpyxl | Gestión, diseño, documentación y difusión | matriz FURPS+ en Excel | 8.42 | 4,50 | Sí |
| Playwright + Microsoft Edge + ffmpeg | Gestión, diseño, documentación y difusión | `herramientas_IA/video` | 8.43 | 4,20 | Sí |
| Claude Code | Asistentes de inteligencia artificial y apoyo a agentes | coordinación, refactorización, redacción y revisión | 8.44 | 4,50 | Sí |
| Antigravity CLI 1.5.2 (`agy`) | Asistentes de inteligencia artificial y apoyo a agentes | encargos delegados y revisiones | 8.45 | 4,30 | Sí |
| Graphify 0.9.96 | Asistentes de inteligencia artificial y apoyo a agentes | consulta del grafo del código | 8.46 | 4,45 | Sí |
| Skill Ponytail (copia local) | Asistentes de inteligencia artificial y apoyo a agentes | `.agents/skills` | 8.47 | 4,40 | Sí |
| WhatsApp (grupo) | Herramientas de apoyo a la colaboración y al diagnóstico | Coordinación diaria asíncrona del Daily Scrum adaptado | 8.48 | 4,10 | Sí |
| Google Meet | Herramientas de apoyo a la colaboración y al diagnóstico | Sprint Review, retrospectivas y reuniones del equipo | 8.49 | 4,60 | Sí |
| Google Drive | Herramientas de apoyo a la colaboración y al diagnóstico | Video demostrativo, consulta con el experto y archivos de entrega | 8.50 | 4,60 | Sí |
| DevTools del navegador + curl | Herramientas de apoyo a la colaboración y al diagnóstico | Diagnóstico de respuestas 401/422 y verificación de rutas de salud en Render | 8.51 | 4,60 | Sí |

#### Lenguajes, frameworks y bibliotecas de servidor

Tabla 8.1. Evaluación ponderada del lenguaje y framework del Monitoring Service

| Criterio de evaluación | Peso | Java 21 + Spring Boot | Python + FastAPI | Go (net/http) |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 4 | 4 |
| Funcionalidad | 20 % | 5 | 4 | 3 |
| Integración | 15 % | 5 | 4 | 4 |
| Costo monetario | 10 % | 5 | 5 | 5 |
| Seguridad | 10 % | 5 | 4 | 5 |
| Escalabilidad | 10 % | 5 | 3 | 4 |
| Usabilidad | 10 % | 3 | 5 | 4 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,80** | **4,10** | **4,00** |

**Justificación.** Se mantiene Spring Boot por su tipado, validación, Actuator y soporte de pruebas integrado. Sus debilidades son el consumo en reposo (~239 MiB, `docker stats`, 15/11/2026) y una puesta en marcha más compleja que las alternativas. Java 21 + Spring Boot obtiene 4,80, frente a 4,10 de Python + FastAPI, la siguiente alternativa. Al menos una alternativa la supera en: usabilidad.

Tabla 8.2. Evaluación ponderada del framework de API para los servicios Python

| Criterio de evaluación | Peso | FastAPI + Uvicorn | Flask + Gunicorn | Django REST Framework |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 4 | 3 |
| Funcionalidad | 20 % | 5 | 3 | 4 |
| Integración | 15 % | 5 | 4 | 4 |
| Costo monetario | 10 % | 5 | 5 | 5 |
| Seguridad | 10 % | 4 | 4 | 5 |
| Escalabilidad | 10 % | 4 | 3 | 4 |
| Usabilidad | 10 % | 5 | 4 | 3 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,80** | **3,80** | **3,85** |

**Justificación.** FastAPI genera el contrato OpenAPI a partir de los tipos y valida las entradas con Pydantic. Django REST incluye más controles de seguridad y administración, a cambio de una estructura mayor que la requerida. FastAPI + Uvicorn obtiene 4,80, frente a 3,85 de Django REST Framework, la siguiente alternativa. Al menos una alternativa la supera en: seguridad.

Tabla 8.3. Evaluación ponderada del cliente HTTP

| Criterio de evaluación | Peso | httpx | requests | aiohttp |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 4 | 4 |
| Funcionalidad | 20 % | 5 | 3 | 4 |
| Integración | 15 % | 5 | 4 | 4 |
| Costo monetario | 10 % | 5 | 5 | 5 |
| Seguridad | 10 % | 4 | 4 | 4 |
| Escalabilidad | 10 % | 4 | 4 | 5 |
| Usabilidad | 10 % | 4 | 5 | 3 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,70** | **4,00** | **4,10** |

**Justificación.** httpx ofrece modo síncrono y asíncrono y se usa también en las pruebas. requests es más sencillo y aiohttp puede rendir mejor con alta concurrencia asíncrona, escenario que no se midió. httpx obtiene 4,70, frente a 4,10 de aiohttp, la siguiente alternativa. Al menos una alternativa la supera en: escalabilidad, usabilidad.

Tabla 8.4. Evaluación ponderada de la solución de simulación de telemetría

| Criterio de evaluación | Peso | Simulator propio | CloudSim Plus | stress-ng sobre equipos reales |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 3 | 2 |
| Funcionalidad | 20 % | 4 | 4 | 3 |
| Integración | 15 % | 5 | 2 | 3 |
| Costo monetario | 10 % | 5 | 5 | 5 |
| Seguridad | 10 % | 4 | 4 | 2 |
| Escalabilidad | 10 % | 3 | 5 | 2 |
| Usabilidad | 10 % | 4 | 3 | 3 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,40** | **3,55** | **2,75** |

**Justificación.** El simulador propio controla semilla, inventario y escenarios y publica métricas en el formato que consume Prometheus. CloudSim Plus está orientado a modelar centros de datos a mayor escala; los datos del simulador propio son sintéticos y no validan comportamiento físico. Simulator propio obtiene 4,40, frente a 3,55 de CloudSim Plus, la siguiente alternativa. Al menos una alternativa la supera en: escalabilidad.

Tabla 8.5. Evaluación ponderada de las bibliotecas de procesamiento de datos

| Criterio de evaluación | Peso | pandas + NumPy | Polars | Biblioteca estándar de Python |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 4 | 2 |
| Funcionalidad | 20 % | 5 | 4 | 2 |
| Integración | 15 % | 5 | 3 | 2 |
| Costo monetario | 10 % | 5 | 5 | 5 |
| Seguridad | 10 % | 4 | 4 | 4 |
| Escalabilidad | 10 % | 3 | 5 | 2 |
| Usabilidad | 10 % | 4 | 4 | 3 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,60** | **4,05** | **2,60** |

**Justificación.** pandas y NumPy se integran directamente con scikit-learn y las ventanas temporales. pandas conserva las estructuras completas en memoria. pandas + NumPy obtiene 4,60, frente a 4,05 de Polars, la siguiente alternativa. Al menos una alternativa la supera en: escalabilidad.

Tabla 8.6. Evaluación ponderada de la generación de reportes PDF

| Criterio de evaluación | Peso | fpdf2 | ReportLab | WeasyPrint |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 4 | 3 |
| Funcionalidad | 20 % | 4 | 5 | 4 |
| Integración | 15 % | 5 | 3 | 4 |
| Costo monetario | 10 % | 5 | 5 | 5 |
| Seguridad | 10 % | 4 | 4 | 3 |
| Escalabilidad | 10 % | 3 | 4 | 4 |
| Usabilidad | 10 % | 4 | 3 | 2 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,40** | **4,05** | **3,55** |

**Justificación.** El reporte es tabular y breve, por lo que bastó una biblioteca ligera. ReportLab tiene más capacidades de composición. fpdf2 obtiene 4,40, frente a 4,05 de ReportLab, la siguiente alternativa. Al menos una alternativa la supera en: funcionalidad, escalabilidad.


#### Frontend

Tabla 8.7. Evaluación ponderada de la tecnología base del frontend

| Criterio de evaluación | Peso | HTML/CSS/JS nativo | React + Vite | Vue + Vite |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 4 | 4 |
| Funcionalidad | 20 % | 3 | 5 | 5 |
| Integración | 15 % | 5 | 4 | 4 |
| Costo monetario | 10 % | 5 | 5 | 5 |
| Seguridad | 10 % | 4 | 4 | 4 |
| Escalabilidad | 10 % | 3 | 5 | 5 |
| Usabilidad | 10 % | 5 | 3 | 4 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,30** | **4,30** | **4,40** |

**Justificación.** La opción nativa se eligió porque no requiere compilación ni dependencias de construcción y se publica directamente como sitio estático. La diferencia con Vue es pequeña; si la interfaz crece, conviene reevaluar. **No es la opción mejor puntuada:** HTML/CSS/JS nativo obtiene 4,30 y Vue + Vite 4,40. Al menos una alternativa la supera en: funcionalidad, escalabilidad.

Tabla 8.8. Evaluación ponderada de la biblioteca de gráficos

| Criterio de evaluación | Peso | Chart.js | Apache ECharts | D3.js |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 4 | 3 |
| Funcionalidad | 20 % | 4 | 5 | 5 |
| Integración | 15 % | 5 | 4 | 3 |
| Costo monetario | 10 % | 5 | 5 | 5 |
| Seguridad | 10 % | 4 | 4 | 4 |
| Escalabilidad | 10 % | 3 | 5 | 4 |
| Usabilidad | 10 % | 5 | 4 | 2 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,50** | **4,40** | **3,70** |

**Justificación.** Chart.js cubre las series temporales requeridas con poca configuración. ECharts y D3 ofrecen mayor funcionalidad y mejor manejo de volúmenes grandes. Chart.js obtiene 4,50, frente a 4,40 de Apache ECharts, la siguiente alternativa. Al menos una alternativa la supera en: funcionalidad, escalabilidad.

Tabla 8.9. Evaluación ponderada de los iconos y tipografías

| Criterio de evaluación | Peso | Font Awesome + Google Fonts | Bootstrap Icons + fuentes del sistema | Material Symbols + fuentes locales |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 4 | 4 |
| Funcionalidad | 20 % | 5 | 3 | 4 |
| Integración | 15 % | 5 | 4 | 4 |
| Costo monetario | 10 % | 5 | 5 | 5 |
| Seguridad | 10 % | 3 | 5 | 5 |
| Escalabilidad | 10 % | 4 | 4 | 4 |
| Usabilidad | 10 % | 5 | 4 | 3 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,70** | **4,00** | **4,10** |

**Justificación.** La combinación usada es completa y fácil de incorporar. Depende de CDN de terceros, por lo que puntúa menos en seguridad y privacidad que las fuentes del sistema o alojadas localmente. Font Awesome + Google Fonts obtiene 4,70, frente a 4,10 de Material Symbols + fuentes locales, la siguiente alternativa. Al menos una alternativa la supera en: seguridad.

Tabla 8.10. Evaluación ponderada del servidor de archivos estáticos

| Criterio de evaluación | Peso | Nginx | Caddy | Apache HTTP Server |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 4 | 4 |
| Funcionalidad | 20 % | 5 | 4 | 4 |
| Integración | 15 % | 5 | 4 | 4 |
| Costo monetario | 10 % | 5 | 5 | 5 |
| Seguridad | 10 % | 4 | 5 | 4 |
| Escalabilidad | 10 % | 5 | 4 | 3 |
| Usabilidad | 10 % | 3 | 5 | 3 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,70** | **4,30** | **3,90** |

**Justificación.** Nginx es suficiente y conocido para servir archivos estáticos en Docker. Caddy simplifica la configuración y HTTPS, ventaja que no se aprovecha en el entorno local. Nginx obtiene 4,70, frente a 4,30 de Caddy, la siguiente alternativa. Al menos una alternativa la supera en: seguridad, usabilidad.


#### Datos, autenticación y persistencia

Tabla 8.11. Evaluación ponderada del servicio de autenticación

| Criterio de evaluación | Peso | Supabase Auth | Firebase Authentication | Keycloak autoalojado |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 4 | 3 |
| Funcionalidad | 20 % | 4 | 4 | 5 |
| Integración | 15 % | 5 | 4 | 3 |
| Costo monetario | 10 % | 5 | 5 | 5 |
| Seguridad | 10 % | 4 | 4 | 5 |
| Escalabilidad | 10 % | 4 | 5 | 5 |
| Usabilidad | 10 % | 4 | 4 | 2 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,50** | **4,20** | **3,90** |

**Justificación.** Supabase Auth comparte proyecto con la base de datos y emite JWT que valida el Gateway. Keycloak ofrece más control, con un costo operativo mayor. Supabase Auth obtiene 4,50, frente a 4,20 de Firebase Authentication, la siguiente alternativa. Al menos una alternativa la supera en: funcionalidad, seguridad, escalabilidad.

Tabla 8.12. Evaluación ponderada de la interfaz de acceso a datos en la nube

| Criterio de evaluación | Peso | PostgREST | Hasura | API propia con SQLAlchemy |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 3 | 4 |
| Funcionalidad | 20 % | 4 | 5 | 4 |
| Integración | 15 % | 5 | 3 | 4 |
| Costo monetario | 10 % | 5 | 5 | 3 |
| Seguridad | 10 % | 4 | 4 | 4 |
| Escalabilidad | 10 % | 4 | 4 | 4 |
| Usabilidad | 10 % | 4 | 3 | 3 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,50** | **3,80** | **3,80** |

**Justificación.** PostgREST expone el esquema sin escribir una capa adicional. La seguridad depende de que las políticas RLS sean correctas; su verificación en Supabase sigue pendiente (hallazgo H-02). PostgREST obtiene 4,50, frente a 3,80 de Hasura, la siguiente alternativa. Al menos una alternativa la supera en: funcionalidad.

Tabla 8.13. Evaluación ponderada de la base de datos local de desarrollo y pruebas

| Criterio de evaluación | Peso | SQLite | PostgreSQL en contenedor | DuckDB |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 4 | 3 |
| Funcionalidad | 20 % | 4 | 5 | 4 |
| Integración | 15 % | 5 | 3 | 4 |
| Costo monetario | 10 % | 5 | 5 | 5 |
| Seguridad | 10 % | 3 | 5 | 3 |
| Escalabilidad | 10 % | 2 | 5 | 2 |
| Usabilidad | 10 % | 5 | 3 | 3 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,30** | **4,25** | **3,45** |

**Justificación.** SQLite permite trabajar sin red ni servidor. PostgreSQL en contenedor es más fiel a producción; SQLite carece de RLS y de PL/pgSQL. SQLite obtiene 4,30, frente a 4,25 de PostgreSQL en contenedor, la siguiente alternativa. Al menos una alternativa la supera en: funcionalidad, seguridad, escalabilidad.


#### Aprendizaje automático

Tabla 8.14. Evaluación ponderada de la biblioteca de modelado

| Criterio de evaluación | Peso | scikit-learn | XGBoost | TensorFlow/Keras |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 4 | 2 |
| Funcionalidad | 20 % | 4 | 5 | 5 |
| Integración | 15 % | 5 | 4 | 3 |
| Costo monetario | 10 % | 5 | 5 | 5 |
| Seguridad | 10 % | 4 | 4 | 4 |
| Escalabilidad | 10 % | 3 | 5 | 5 |
| Usabilidad | 10 % | 5 | 3 | 2 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,50** | **4,30** | **3,55** |

**Justificación.** scikit-learn aporta el modelo seleccionado y una interfaz uniforme. XGBoost se entrenó y comparó (Tabla 26): obtuvo menor latencia (5,29 frente a 9,46 ms) pero mayor MAE de validación (3,46 frente a 3,22 pp). TensorFlow no se evaluó experimentalmente. scikit-learn obtiene 4,50, frente a 4,30 de XGBoost, la siguiente alternativa. Al menos una alternativa la supera en: funcionalidad, escalabilidad.

Tabla 8.15. Evaluación ponderada del registro de experimentos

| Criterio de evaluación | Peso | MLflow | Weights & Biases | DVC |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 4 | 3 |
| Funcionalidad | 20 % | 5 | 5 | 4 |
| Integración | 15 % | 5 | 4 | 4 |
| Costo monetario | 10 % | 5 | 3 | 5 |
| Seguridad | 10 % | 3 | 4 | 4 |
| Escalabilidad | 10 % | 4 | 5 | 4 |
| Usabilidad | 10 % | 4 | 5 | 3 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,60** | **4,30** | **3,75** |

**Justificación.** MLflow funciona en local y sin cuenta. Weights & Biases se valora mejor en escala y facilidad de uso; el MLflow local no tiene control de acceso configurado como parte del proyecto. MLflow obtiene 4,60, frente a 4,30 de Weights & Biases, la siguiente alternativa. Al menos una alternativa la supera en: seguridad, escalabilidad, usabilidad.

Tabla 8.16. Evaluación ponderada del entorno de análisis exploratorio

| Criterio de evaluación | Peso | Jupyter + statsmodels | Google Colab + statsmodels | Scripts de Python |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 4 | 3 |
| Funcionalidad | 20 % | 5 | 4 | 3 |
| Integración | 15 % | 5 | 3 | 4 |
| Costo monetario | 10 % | 5 | 5 | 5 |
| Seguridad | 10 % | 3 | 3 | 4 |
| Escalabilidad | 10 % | 3 | 4 | 2 |
| Usabilidad | 10 % | 4 | 5 | 4 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,50** | **3,95** | **3,45** |

**Justificación.** El cuaderno local permite inspeccionar autocorrelación y gráficos junto al texto. Los cuadernos dificultan la revisión de cambios y la reproducibilidad frente a un script. Jupyter + statsmodels obtiene 4,50, frente a 3,95 de Google Colab + statsmodels, la siguiente alternativa. Al menos una alternativa la supera en: seguridad, escalabilidad, usabilidad.

Tabla 8.17. Evaluación ponderada de las bibliotecas de visualización de resultados

| Criterio de evaluación | Peso | Matplotlib + seaborn | Plotly | Altair |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 4 | 3 |
| Funcionalidad | 20 % | 4 | 5 | 4 |
| Integración | 15 % | 5 | 4 | 4 |
| Costo monetario | 10 % | 5 | 5 | 5 |
| Seguridad | 10 % | 4 | 4 | 4 |
| Escalabilidad | 10 % | 3 | 4 | 3 |
| Usabilidad | 10 % | 4 | 4 | 5 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,40** | **4,30** | **3,85** |

**Justificación.** Producen figuras estáticas adecuadas para el informe. Plotly ofrece interactividad. Matplotlib + seaborn obtiene 4,40, frente a 4,30 de Plotly, la siguiente alternativa. Al menos una alternativa la supera en: funcionalidad, escalabilidad, usabilidad.

Tabla 8.18. Evaluación ponderada del formato de serialización del modelo

| Criterio de evaluación | Peso | joblib | pickle | ONNX |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 4 | 3 |
| Funcionalidad | 20 % | 4 | 3 | 4 |
| Integración | 15 % | 5 | 4 | 3 |
| Costo monetario | 10 % | 5 | 5 | 5 |
| Seguridad | 10 % | 2 | 2 | 4 |
| Escalabilidad | 10 % | 3 | 2 | 4 |
| Usabilidad | 10 % | 5 | 5 | 3 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,30** | **3,60** | **3,60** |

**Justificación.** joblib es la vía directa para modelos de scikit-learn. No es seguro cargar artefactos de origen no confiable. joblib obtiene 4,30, frente a 3,60 de pickle, la siguiente alternativa. Al menos una alternativa la supera en: seguridad, escalabilidad.

Tabla 8.19. Evaluación ponderada del formato de configuración del pipeline

| Criterio de evaluación | Peso | YAML (PyYAML) | JSON | TOML |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 3 | 4 |
| Funcionalidad | 20 % | 5 | 3 | 4 |
| Integración | 15 % | 5 | 5 | 5 |
| Costo monetario | 10 % | 5 | 5 | 5 |
| Seguridad | 10 % | 4 | 4 | 4 |
| Escalabilidad | 10 % | 3 | 3 | 3 |
| Usabilidad | 10 % | 5 | 4 | 4 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,70** | **3,70** | **4,15** |

**Justificación.** YAML admite comentarios y estructuras anidadas legibles. Debe cargarse con funciones seguras. YAML (PyYAML) obtiene 4,70, frente a 4,15 de TOML, la siguiente alternativa.


#### Contenedores, nube, repositorio y automatización

Tabla 8.20. Evaluación ponderada de la solución de contenedores

| Criterio de evaluación | Peso | Docker + Compose | Podman + Compose | Entornos nativos sin contenedores |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 4 | 2 |
| Funcionalidad | 20 % | 5 | 4 | 2 |
| Integración | 15 % | 5 | 4 | 3 |
| Costo monetario | 10 % | 5 | 5 | 5 |
| Seguridad | 10 % | 4 | 5 | 2 |
| Escalabilidad | 10 % | 3 | 3 | 2 |
| Usabilidad | 10 % | 5 | 3 | 2 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,70** | **4,00** | **2,45** |

**Justificación.** Docker aporta reproducibilidad local y Render construye los servicios desde Dockerfile. Podman se valora mejor en seguridad por operar sin demonio; Compose no orquesta varios equipos. Docker + Compose obtiene 4,70, frente a 4,00 de Podman + Compose, la siguiente alternativa. Al menos una alternativa la supera en: seguridad.

Tabla 8.21. Evaluación ponderada de la plataforma de despliegue de servicios

| Criterio de evaluación | Peso | Render | Railway | Fly.io |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 4 | 4 |
| Funcionalidad | 20 % | 4 | 4 | 5 |
| Integración | 15 % | 5 | 4 | 4 |
| Costo monetario | 10 % | 5 | 3 | 3 |
| Seguridad | 10 % | 3 | 3 | 4 |
| Escalabilidad | 10 % | 3 | 4 | 5 |
| Usabilidad | 10 % | 5 | 4 | 3 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,40** | **3,80** | **4,10** |

**Justificación.** Render despliega desde el repositorio con un Blueprint y sin desembolso. El plan usado suspende servicios por inactividad (arranque en frío medido de 12,6 a 69,5 s). Las condiciones comerciales de las alternativas no se verificaron para esta tabla. Render obtiene 4,40, frente a 4,10 de Fly.io, la siguiente alternativa. Al menos una alternativa la supera en: funcionalidad, seguridad, escalabilidad.

Tabla 8.22. Evaluación ponderada del alojamiento del frontend

| Criterio de evaluación | Peso | GitHub Pages | Netlify | Vercel |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 4 | 4 |
| Funcionalidad | 20 % | 3 | 5 | 5 |
| Integración | 15 % | 5 | 4 | 4 |
| Costo monetario | 10 % | 5 | 4 | 4 |
| Seguridad | 10 % | 3 | 4 | 4 |
| Escalabilidad | 10 % | 3 | 5 | 4 |
| Usabilidad | 10 % | 5 | 4 | 3 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,20** | **4,30** | **4,10** |

**Justificación.** GitHub Pages se integra con el repositorio y basta para un sitio estático. Las alternativas aportan vistas previas y mayor control de cabeceras. **No es la opción mejor puntuada:** GitHub Pages obtiene 4,20 y Netlify 4,30. Al menos una alternativa la supera en: funcionalidad, seguridad, escalabilidad.

Tabla 8.23. Evaluación ponderada del control de versiones y repositorio

| Criterio de evaluación | Peso | Git + GitHub | Git + GitLab | Git + Bitbucket |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 4 | 4 |
| Funcionalidad | 20 % | 5 | 5 | 4 |
| Integración | 15 % | 5 | 4 | 3 |
| Costo monetario | 10 % | 5 | 5 | 4 |
| Seguridad | 10 % | 4 | 4 | 4 |
| Escalabilidad | 10 % | 5 | 5 | 4 |
| Usabilidad | 10 % | 5 | 4 | 3 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,90** | **4,40** | **3,75** |

**Justificación.** GitHub concentra repositorio, revisiones, Actions y Pages. Git + GitHub obtiene 4,90, frente a 4,40 de Git + GitLab, la siguiente alternativa.

Tabla 8.24. Evaluación ponderada de la integración continua

| Criterio de evaluación | Peso | GitHub Actions | GitLab CI/CD | Jenkins |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 4 | 3 |
| Funcionalidad | 20 % | 5 | 5 | 5 |
| Integración | 15 % | 5 | 3 | 3 |
| Costo monetario | 10 % | 5 | 5 | 5 |
| Seguridad | 10 % | 4 | 4 | 3 |
| Escalabilidad | 10 % | 4 | 5 | 5 |
| Usabilidad | 10 % | 5 | 4 | 2 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,80** | **4,25** | **3,70** |

**Justificación.** Actions no requiere servidor propio. Jenkins ofrece mayor control a cambio de administración. GitHub Actions obtiene 4,80, frente a 4,25 de GitLab CI/CD, la siguiente alternativa. Al menos una alternativa la supera en: escalabilidad.

Tabla 8.25. Evaluación ponderada de la construcción de los servicios Java

| Criterio de evaluación | Peso | Maven | Gradle | Ant + Ivy |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 4 | 2 |
| Funcionalidad | 20 % | 4 | 5 | 3 |
| Integración | 15 % | 5 | 4 | 3 |
| Costo monetario | 10 % | 5 | 5 | 5 |
| Seguridad | 10 % | 4 | 4 | 3 |
| Escalabilidad | 10 % | 4 | 5 | 2 |
| Usabilidad | 10 % | 5 | 3 | 2 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,60** | **4,30** | **2,75** |

**Justificación.** Maven es la herramienta ya configurada en los proyectos Spring, con su ejecutor `mvnw` en el repositorio. Maven obtiene 4,60, frente a 4,30 de Gradle, la siguiente alternativa. Al menos una alternativa la supera en: funcionalidad, escalabilidad.

Tabla 8.26. Evaluación ponderada de la gestión de dependencias Python

| Criterio de evaluación | Peso | pip + requirements | uv + Hatchling | Poetry |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 4 | 5 | 4 |
| Funcionalidad | 20 % | 3 | 5 | 4 |
| Integración | 15 % | 5 | 5 | 4 |
| Costo monetario | 10 % | 5 | 5 | 5 |
| Seguridad | 10 % | 4 | 4 | 4 |
| Escalabilidad | 10 % | 3 | 5 | 4 |
| Usabilidad | 10 % | 5 | 4 | 3 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,05** | **4,80** | **4,00** |

**Justificación.** pip se conserva en Data Processing y Prediction por simplicidad; uv ya se usa en el Simulator por su archivo de bloqueo. Unificar la gestión en uv queda como mejora. **No es la opción mejor puntuada:** pip + requirements obtiene 4,05 y uv + Hatchling 4,80. Al menos una alternativa la supera en: adecuación técnica, funcionalidad, escalabilidad.

Tabla 8.27. Evaluación ponderada del lenguaje de automatización operativa

| Criterio de evaluación | Peso | PowerShell + Python | Bash + Python | Make + Python |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 4 | 3 |
| Funcionalidad | 20 % | 5 | 4 | 3 |
| Integración | 15 % | 5 | 4 | 3 |
| Costo monetario | 10 % | 5 | 5 | 5 |
| Seguridad | 10 % | 4 | 4 | 3 |
| Escalabilidad | 10 % | 3 | 3 | 2 |
| Usabilidad | 10 % | 4 | 4 | 4 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,60** | **4,00** | **3,20** |

**Justificación.** El equipo trabaja en Windows. La portabilidad a otros sistemas es menor que con herramientas POSIX. PowerShell + Python obtiene 4,60, frente a 4,00 de Bash + Python, la siguiente alternativa.


#### Observabilidad y contratos

Tabla 8.28. Evaluación ponderada de la herramienta de tableros

| Criterio de evaluación | Peso | Grafana | Kibana | Interfaz web de Prometheus |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 2 | 3 |
| Funcionalidad | 20 % | 5 | 4 | 2 |
| Integración | 15 % | 5 | 3 | 5 |
| Costo monetario | 10 % | 5 | 4 | 5 |
| Seguridad | 10 % | 4 | 4 | 3 |
| Escalabilidad | 10 % | 5 | 5 | 3 |
| Usabilidad | 10 % | 4 | 2 | 4 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,80** | **3,25** | **3,40** |

**Justificación.** Grafana consume Prometheus y admite tableros versionados. En el proyecto se ejecuta en local; no figura en el despliegue de Render. Grafana obtiene 4,80, frente a 3,40 de Interfaz web de Prometheus, la siguiente alternativa.

Tabla 8.29. Evaluación ponderada de la instrumentación de métricas

| Criterio de evaluación | Peso | Micrometer + prometheus-client | OpenTelemetry | StatsD |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 4 | 2 |
| Funcionalidad | 20 % | 4 | 5 | 3 |
| Integración | 15 % | 5 | 4 | 5 |
| Costo monetario | 10 % | 5 | 5 | 5 |
| Seguridad | 10 % | 4 | 4 | 2 |
| Escalabilidad | 10 % | 3 | 5 | 2 |
| Usabilidad | 10 % | 5 | 2 | 3 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,50** | **4,20** | **3,05** |

**Justificación.** Son las bibliotecas más directas para Prometheus. OpenTelemetry cubre además trazas y registros, que el proyecto no implementa. Micrometer + prometheus-client obtiene 4,50, frente a 4,20 de OpenTelemetry, la siguiente alternativa. Al menos una alternativa la supera en: funcionalidad, escalabilidad.

Tabla 8.30. Evaluación ponderada de la especificación de contratos

| Criterio de evaluación | Peso | OpenAPI + Swagger UI | Colecciones de Postman | Esquema GraphQL |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 3 | 2 |
| Funcionalidad | 20 % | 5 | 4 | 4 |
| Integración | 15 % | 5 | 4 | 3 |
| Costo monetario | 10 % | 5 | 3 | 5 |
| Seguridad | 10 % | 4 | 3 | 4 |
| Escalabilidad | 10 % | 4 | 3 | 4 |
| Usabilidad | 10 % | 5 | 5 | 3 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,80** | **3,55** | **3,35** |

**Justificación.** OpenAPI se corresponde con las API REST. La exposición de Swagger UI debe restringirse en producción. OpenAPI + Swagger UI obtiene 4,80, frente a 3,55 de Colecciones de Postman, la siguiente alternativa.


#### Pruebas y calidad

Tabla 8.31. Evaluación ponderada del marco de pruebas Python

| Criterio de evaluación | Peso | pytest + pytest-cov | unittest | nose2 |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 4 | 3 |
| Funcionalidad | 20 % | 5 | 3 | 3 |
| Integración | 15 % | 5 | 5 | 4 |
| Costo monetario | 10 % | 5 | 5 | 5 |
| Seguridad | 10 % | 4 | 4 | 3 |
| Escalabilidad | 10 % | 4 | 3 | 3 |
| Usabilidad | 10 % | 5 | 5 | 3 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,80** | **4,05** | **3,35** |

**Justificación.** pytest ofrece accesorios y parametrización. El Simulator usa unittest, sin dependencias añadidas. pytest + pytest-cov obtiene 4,80, frente a 4,05 de unittest, la siguiente alternativa.

Tabla 8.32. Evaluación ponderada de las pruebas Java

| Criterio de evaluación | Peso | JUnit 5 + Spring Test | TestNG | Spock |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 4 | 3 |
| Funcionalidad | 20 % | 5 | 4 | 4 |
| Integración | 15 % | 5 | 4 | 3 |
| Costo monetario | 10 % | 5 | 5 | 5 |
| Seguridad | 10 % | 4 | 4 | 3 |
| Escalabilidad | 10 % | 4 | 4 | 4 |
| Usabilidad | 10 % | 5 | 3 | 4 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,80** | **4,00** | **3,60** |

**Justificación.** Es el soporte incluido en los iniciadores de pruebas de Spring. JUnit 5 + Spring Test obtiene 4,80, frente a 4,00 de TestNG, la siguiente alternativa.

Tabla 8.33. Evaluación ponderada de las pruebas Go

| Criterio de evaluación | Peso | testing estándar | testing + Testify | Ginkgo + Gomega |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 4 | 3 |
| Funcionalidad | 20 % | 4 | 5 | 5 |
| Integración | 15 % | 5 | 4 | 3 |
| Costo monetario | 10 % | 5 | 5 | 5 |
| Seguridad | 10 % | 5 | 4 | 3 |
| Escalabilidad | 10 % | 4 | 4 | 4 |
| Usabilidad | 10 % | 4 | 5 | 3 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,60** | **4,40** | **3,70** |

**Justificación.** La biblioteca estándar evita dependencias en la pasarela. Testify aporta aserciones más legibles. testing estándar obtiene 4,60, frente a 4,40 de testing + Testify, la siguiente alternativa. Al menos una alternativa la supera en: funcionalidad, usabilidad.

Tabla 8.34. Evaluación ponderada de las pruebas del frontend

| Criterio de evaluación | Peso | node --test | Vitest | Jest |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 4 | 4 |
| Funcionalidad | 20 % | 3 | 5 | 5 |
| Integración | 15 % | 5 | 4 | 4 |
| Costo monetario | 10 % | 5 | 5 | 5 |
| Seguridad | 10 % | 5 | 4 | 4 |
| Escalabilidad | 10 % | 3 | 4 | 4 |
| Usabilidad | 10 % | 4 | 5 | 5 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,30** | **4,40** | **4,40** |

**Justificación.** Se eligió `node --test` porque no agrega dependencias; la diferencia total es pequeña. No sustituye las pruebas de interfaz en navegador. **No es la opción mejor puntuada:** node --test obtiene 4,30 y Vitest 4,40. Al menos una alternativa la supera en: funcionalidad, escalabilidad, usabilidad.

Tabla 8.35. Evaluación ponderada de la validación de reglas de alerta

| Criterio de evaluación | Peso | promtool | pint | Revisión manual |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 4 | 2 |
| Funcionalidad | 20 % | 4 | 5 | 1 |
| Integración | 15 % | 5 | 3 | 2 |
| Costo monetario | 10 % | 5 | 3 | 5 |
| Seguridad | 10 % | 4 | 4 | 2 |
| Escalabilidad | 10 % | 3 | 4 | 1 |
| Usabilidad | 10 % | 5 | 3 | 4 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,50** | **3,85** | **2,20** |

**Justificación.** promtool acompaña a Prometheus y valida las reglas; pint agrega comprobaciones de calidad. promtool obtiene 4,50, frente a 3,85 de pint, la siguiente alternativa. Al menos una alternativa la supera en: funcionalidad, escalabilidad.

Tabla 8.36. Evaluación ponderada de las pruebas de contrato con base de datos

| Criterio de evaluación | Peso | PostgreSQL + PostgREST en Compose | Testcontainers | Dobles simulados (mocks) |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 4 | 2 |
| Funcionalidad | 20 % | 5 | 4 | 2 |
| Integración | 15 % | 5 | 4 | 3 |
| Costo monetario | 10 % | 5 | 5 | 5 |
| Seguridad | 10 % | 4 | 4 | 3 |
| Escalabilidad | 10 % | 4 | 4 | 2 |
| Usabilidad | 10 % | 3 | 4 | 5 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,60** | **4,10** | **2,85** |

**Justificación.** Reproduce la interfaz usada por el adaptador sin tocar la nube. Requiere Docker y no replica Supabase Auth. PostgreSQL + PostgREST en Compose obtiene 4,60, frente a 4,10 de Testcontainers, la siguiente alternativa. Al menos una alternativa la supera en: usabilidad.

Tabla 8.37. Evaluación ponderada de las pruebas de carga

| Criterio de evaluación | Peso | Script propio | k6 | Apache JMeter |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 4 | 5 | 4 |
| Funcionalidad | 20 % | 2 | 5 | 5 |
| Integración | 15 % | 5 | 4 | 3 |
| Costo monetario | 10 % | 5 | 5 | 5 |
| Seguridad | 10 % | 4 | 4 | 4 |
| Escalabilidad | 10 % | 2 | 5 | 5 |
| Usabilidad | 10 % | 4 | 4 | 3 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **3,65** | **4,65** | **4,15** |

**Justificación.** Se usó porque reproduce el flujo autenticado de la aplicación con poco código; no constituye una prueba de estrés. Se recomienda k6 como trabajo futuro. **No es la opción mejor puntuada:** Script propio obtiene 3,65 y k6 4,65. Al menos una alternativa la supera en: adecuación técnica, funcionalidad, escalabilidad.


#### Gestión, diseño, documentación y difusión

Tabla 8.38. Evaluación ponderada de la herramienta de gestión del tablero

| Criterio de evaluación | Peso | Trello | GitHub Projects | Jira |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 4 | 4 |
| Funcionalidad | 20 % | 3 | 4 | 5 |
| Integración | 15 % | 5 | 5 | 3 |
| Costo monetario | 10 % | 5 | 5 | 4 |
| Seguridad | 10 % | 3 | 4 | 4 |
| Escalabilidad | 10 % | 3 | 4 | 5 |
| Usabilidad | 10 % | 5 | 4 | 2 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,20** | **4,25** | **3,95** |

**Justificación.** Trello se mantiene por su sencillez y porque el historial del proyecto y sus evidencias ya están en ese tablero. **No es la opción mejor puntuada:** Trello obtiene 4,20 y GitHub Projects 4,25. Al menos una alternativa la supera en: funcionalidad, seguridad, escalabilidad.

Tabla 8.39. Evaluación ponderada de la herramienta de modelado

| Criterio de evaluación | Peso | PlantUML | Mermaid | draw.io |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 4 | 4 |
| Funcionalidad | 20 % | 5 | 4 | 4 |
| Integración | 15 % | 5 | 5 | 4 |
| Costo monetario | 10 % | 5 | 5 | 5 |
| Seguridad | 10 % | 4 | 4 | 3 |
| Escalabilidad | 10 % | 4 | 4 | 3 |
| Usabilidad | 10 % | 3 | 4 | 5 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,60** | **4,25** | **4,00** |

**Justificación.** El texto de PlantUML se versiona junto al código. draw.io es más fácil para la edición visual. PlantUML obtiene 4,60, frente a 4,25 de Mermaid, la siguiente alternativa. Al menos una alternativa la supera en: usabilidad.

Tabla 8.40. Evaluación ponderada de la producción de documentos

| Criterio de evaluación | Peso | Pandoc + python-docx + Word | LaTeX (Overleaf) | Google Docs |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 4 | 3 |
| Funcionalidad | 20 % | 5 | 4 | 3 |
| Integración | 15 % | 5 | 3 | 4 |
| Costo monetario | 10 % | 5 | 4 | 5 |
| Seguridad | 10 % | 4 | 4 | 3 |
| Escalabilidad | 10 % | 3 | 4 | 4 |
| Usabilidad | 10 % | 3 | 2 | 5 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,50** | **3,65** | **3,65** |

**Justificación.** El flujo genera el documento desde Markdown versionado. Word requiere licencia (el proyecto no registró desembolso por ella) y el flujo es menos amigable que un editor colaborativo. Pandoc + python-docx + Word obtiene 4,50, frente a 3,65 de LaTeX (Overleaf), la siguiente alternativa. Al menos una alternativa la supera en: escalabilidad, usabilidad.

Tabla 8.41. Evaluación ponderada de la generación del diagrama de Gantt y de imágenes de evidencia

| Criterio de evaluación | Peso | Scripts con Pillow | GanttProject | Microsoft Project |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 4 | 3 |
| Funcionalidad | 20 % | 3 | 4 | 5 |
| Integración | 15 % | 5 | 4 | 3 |
| Costo monetario | 10 % | 5 | 5 | 2 |
| Seguridad | 10 % | 4 | 4 | 4 |
| Escalabilidad | 10 % | 3 | 4 | 4 |
| Usabilidad | 10 % | 3 | 5 | 2 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,10** | **4,20** | **3,40** |

**Justificación.** Los scripts permiten regenerar las figuras desde el repositorio, aunque exigen programar cada cambio visual. **No es la opción mejor puntuada:** Scripts con Pillow obtiene 4,10 y GanttProject 4,20. Al menos una alternativa la supera en: funcionalidad, escalabilidad, usabilidad.

Tabla 8.42. Evaluación ponderada del llenado de la matriz de calidad

| Criterio de evaluación | Peso | openpyxl | Edición manual en Excel | XlsxWriter |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 3 | 2 |
| Funcionalidad | 20 % | 5 | 3 | 3 |
| Integración | 15 % | 5 | 3 | 4 |
| Costo monetario | 10 % | 5 | 3 | 5 |
| Seguridad | 10 % | 3 | 3 | 4 |
| Escalabilidad | 10 % | 3 | 4 | 3 |
| Usabilidad | 10 % | 4 | 5 | 4 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,50** | **3,30** | **3,30** |

**Justificación.** openpyxl permite modificar la plantilla existente del docente; XlsxWriter está orientado a crear libros nuevos. openpyxl obtiene 4,50, frente a 3,30 de Edición manual en Excel, la siguiente alternativa. Al menos una alternativa la supera en: seguridad, escalabilidad, usabilidad.

Tabla 8.43. Evaluación ponderada de la grabación y edición del video

| Criterio de evaluación | Peso | Playwright + ffmpeg | OBS Studio | Barra de juegos de Windows |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 4 | 2 |
| Funcionalidad | 20 % | 4 | 4 | 2 |
| Integración | 15 % | 5 | 4 | 5 |
| Costo monetario | 10 % | 5 | 5 | 5 |
| Seguridad | 10 % | 3 | 3 | 3 |
| Escalabilidad | 10 % | 3 | 4 | 2 |
| Usabilidad | 10 % | 3 | 5 | 5 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,20** | **4,10** | **3,15** |

**Justificación.** La automatización hace repetibles los recorridos y la codificación. OBS Studio es más fácil de operar manualmente. Playwright + ffmpeg obtiene 4,20, frente a 4,10 de OBS Studio, la siguiente alternativa. Al menos una alternativa la supera en: escalabilidad, usabilidad.


#### Asistentes de inteligencia artificial y apoyo a agentes

Tabla 8.44. Evaluación ponderada del asistente de IA coordinador

| Criterio de evaluación | Peso | Claude Code | GitHub Copilot | Cursor |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 4 | 4 |
| Funcionalidad | 20 % | 5 | 4 | 4 |
| Integración | 15 % | 5 | 4 | 4 |
| Costo monetario | 10 % | 3 | 4 | 3 |
| Seguridad | 10 % | 4 | 4 | 4 |
| Escalabilidad | 10 % | 4 | 4 | 4 |
| Usabilidad | 10 % | 4 | 5 | 4 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,50** | **4,10** | **3,90** |

**Justificación.** Se valoró su trabajo sobre el repositorio y desde la terminal. Requiere suscripción (ya disponible) y verificación humana; no se hizo una comparación experimental con las alternativas. Declaración de posible sesgo: el borrador de esta matriz se redactó con la propia herramienta evaluada. Claude Code obtiene 4,50, frente a 4,10 de GitHub Copilot, la siguiente alternativa. Al menos una alternativa la supera en: costo monetario, usabilidad.

Tabla 8.45. Evaluación ponderada del agente de IA delegado

| Criterio de evaluación | Peso | Antigravity CLI | Codex CLI | Gemini CLI |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 4 | 2 |
| Funcionalidad | 20 % | 4 | 4 | 3 |
| Integración | 15 % | 5 | 4 | 3 |
| Costo monetario | 10 % | 4 | 3 | 3 |
| Seguridad | 10 % | 3 | 4 | 3 |
| Escalabilidad | 10 % | 4 | 4 | 4 |
| Usabilidad | 10 % | 4 | 4 | 3 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,30** | **3,90** | **2,85** |

**Justificación.** Se usa con la cuota del plan y sin créditos de pago. Presentó respuestas vacías con estado `SUCCESS`. Gemini CLI quedó descartada porque, según la verificación del 06/11/2026 (`docs/TOOLS_EVALUATION.md`), ya no atendía la cuenta disponible. Antigravity CLI obtiene 4,30, frente a 3,90 de Codex CLI, la siguiente alternativa. Al menos una alternativa la supera en: seguridad.

Tabla 8.46. Evaluación ponderada de la herramienta de indexación de código

| Criterio de evaluación | Peso | Graphify | Universal Ctags | Búsqueda textual (ripgrep) |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 3 | 3 |
| Funcionalidad | 20 % | 5 | 3 | 2 |
| Integración | 15 % | 4 | 3 | 4 |
| Costo monetario | 10 % | 5 | 5 | 5 |
| Seguridad | 10 % | 4 | 4 | 5 |
| Escalabilidad | 10 % | 4 | 3 | 2 |
| Usabilidad | 10 % | 3 | 4 | 5 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,45** | **3,40** | **3,45** |

**Justificación.** Aporta relaciones entre elementos y consultas acotadas en local. El grafo es un índice y no prueba la ejecución. Graphify obtiene 4,45, frente a 3,45 de Búsqueda textual (ripgrep), la siguiente alternativa. Al menos una alternativa la supera en: seguridad, usabilidad.

Tabla 8.47. Evaluación ponderada de la guía de simplicidad para agentes

| Criterio de evaluación | Peso | Skill Ponytail | Reglas propias en AGENTS.md | Sin guía específica |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 4 | 2 |
| Funcionalidad | 20 % | 4 | 3 | 1 |
| Integración | 15 % | 5 | 5 | 3 |
| Costo monetario | 10 % | 5 | 5 | 5 |
| Seguridad | 10 % | 4 | 4 | 3 |
| Escalabilidad | 10 % | 3 | 3 | 2 |
| Usabilidad | 10 % | 4 | 5 | 3 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,40** | **4,05** | **2,45** |

**Justificación.** Orienta a los agentes hacia cambios mínimos. Su efecto no se midió. Skill Ponytail obtiene 4,40, frente a 4,05 de Reglas propias en AGENTS.md, la siguiente alternativa. Al menos una alternativa la supera en: usabilidad.

#### Herramientas de apoyo a la colaboración y al diagnóstico

Estas herramientas no forman parte del producto, pero se usaron en la gestión y en la verificación del proyecto; se evalúan con el mismo método y los mismos pesos.

Tabla 8.48. Evaluación ponderada de la mensajería del equipo

| Criterio de evaluación | Peso | WhatsApp (grupo) | Telegram | Slack (plan gratuito) |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 4 | 4 | 3 |
| Funcionalidad | 20 % | 4 | 4 | 5 |
| Integración | 15 % | 4 | 3 | 4 |
| Costo monetario | 10 % | 5 | 5 | 4 |
| Seguridad | 10 % | 4 | 4 | 4 |
| Escalabilidad | 10 % | 3 | 4 | 4 |
| Usabilidad | 10 % | 5 | 4 | 3 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,10** | **3,95** | **3,85** |

**Justificación.** Todos los integrantes ya lo usaban, lo que eliminó el costo de adopción. Slack integra mejor con GitHub, pero añadía una herramienta más para un equipo de cuatro personas. WhatsApp (grupo) obtiene 4,10, frente a 3,95 de la siguiente alternativa. Uso en el proyecto: coordinación diaria asíncrona del Daily Scrum adaptado (Tabla 22).

Tabla 8.49. Evaluación ponderada de las reuniones virtuales

| Criterio de evaluación | Peso | Google Meet | Zoom (plan gratuito) | Microsoft Teams |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 5 | 5 |
| Funcionalidad | 20 % | 4 | 4 | 4 |
| Integración | 15 % | 5 | 4 | 4 |
| Costo monetario | 10 % | 5 | 4 | 5 |
| Seguridad | 10 % | 4 | 4 | 5 |
| Escalabilidad | 10 % | 4 | 4 | 5 |
| Usabilidad | 10 % | 5 | 4 | 3 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,60** | **4,25** | **4,45** |

**Justificación.** Se accede con las mismas cuentas Google que el equipo ya usaba para Drive, sin instalar software adicional. Teams lo supera en seguridad y escalabilidad, pero es menos usable fuera del entorno institucional. Google Meet obtiene 4,60, frente a 4,45 de la siguiente alternativa. Uso en el proyecto: Sprint Review, retrospectivas y reuniones del equipo (Tabla 22); Zoom se usó solo porque lo impuso el organizador del congreso (Anexo E).

Tabla 8.50. Evaluación ponderada del almacenamiento compartido de archivos

| Criterio de evaluación | Peso | Google Drive | Microsoft OneDrive | Dropbox (plan gratuito) |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 5 | 4 |
| Funcionalidad | 20 % | 4 | 4 | 3 |
| Integración | 15 % | 5 | 4 | 3 |
| Costo monetario | 10 % | 5 | 5 | 4 |
| Seguridad | 10 % | 4 | 5 | 4 |
| Escalabilidad | 10 % | 4 | 4 | 3 |
| Usabilidad | 10 % | 5 | 4 | 4 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,60** | **4,45** | **3,55** |

**Justificación.** Permite compartir por enlace el video y los entregables con el docente; OneDrive lo iguala o supera en seguridad. Google Drive obtiene 4,60, frente a 4,45 de la siguiente alternativa. Uso en el proyecto: video demostrativo, consulta con el experto y archivos de entrega (Anexo A).

Tabla 8.51. Evaluación ponderada de la inspección de peticiones HTTP

| Criterio de evaluación | Peso | DevTools del navegador + curl | Postman | HTTPie |
|---|---|---|---|---|
| Adecuación técnica | 25 % | 5 | 4 | 4 |
| Funcionalidad | 20 % | 4 | 5 | 4 |
| Integración | 15 % | 5 | 4 | 4 |
| Costo monetario | 10 % | 5 | 4 | 5 |
| Seguridad | 10 % | 5 | 4 | 5 |
| Escalabilidad | 10 % | 4 | 4 | 4 |
| Usabilidad | 10 % | 4 | 5 | 4 |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,60** | **4,30** | **4,20** |

**Justificación.** Vienen con el navegador y el sistema operativo, y la salida de curl queda como evidencia reproducible en consola. Postman es más cómodo para colecciones, pero exige cuenta y sincroniza datos en la nube. DevTools del navegador + curl obtiene 4,60, frente a 4,30 de la siguiente alternativa. Uso en el proyecto: diagnóstico de respuestas 401/422 y verificación de rutas de salud en Render (Figura VIII.25 y capturas de consola de la sección VIII.2).

## 2. Reconocimiento de limitaciones y evaluación de asistentes de IA

En estricto cumplimiento del atributo de competencia sobre reconocimiento de limitaciones tecnológicas y conforme a la evaluación documentada en `docs/TOOLS_EVALUATION.md`, se sistematizan las restricciones críticas de las herramientas utilizadas:

1. **Huella de recursos en lenguajes de servidor:** La pasarela original en Spring Cloud Gateway demanda 520 MB en imagen Docker y ~283 MiB de RAM en reposo. Para mitigar esta restricción en entornos con recursos limitados (planes gratuitos en la nube con techos de 512 MB), se desarrolló la pasarela alternativa en Go 1.25 (`software/gateway-go`), logrando una imagen de 16,2 MB y un consumo en reposo de ~10 MiB, con 32 pruebas al 15/11/2026, con cero discrepancias funcionales en 39 pruebas diferenciales.
2. **Optimización de imágenes analíticas:** La imagen de Prediction demandaba inicialmente 2,85 GB debido a dependencias superfluas de experimentación (Jupyter, MLflow, Matplotlib). Mediante construcción multi-etapa y segmentación de dependencias de servicio, la imagen se redujo a 510 MB y 122 MiB de RAM en reposo, manteniendo el 100 % de las pruebas operativas (100 pruebas).

![Consola de Windows (15/11/2026): docker images muestra green-ai-workspace-prediction de 2,85 GB, la imagen optimizada de Prediction de 510 MB, el Gateway Spring de 520 MB y el Gateway Go de 16,2 MB](../informe-corregido/evidencias-nube/captura-M03-imagenes-docker.png)
*Figura 1.b. Tamaños de imagen Docker medidos con `docker images`.*

![Consola de Windows (15/11/2026): docker stats --no-stream con el stack local en reposo: Gateway Go 8,0 MiB, Gateway Java 285,7 MiB, Data Processing 89,6 MiB, Monitoring 239,4 MiB, Prometheus 41,6 MiB, Simulator 32,1 MiB y Prediction 140,7 MiB](../informe-corregido/evidencias-nube/captura-M04-docker-stats.png)
*Figura 1.c. Memoria en reposo de cada contenedor medida con `docker stats` (stack local, 15/11/2026).*
3. **Uso de asistentes de inteligencia artificial en el desarrollo:** Se incorporó Claude Code y Antigravity CLI (con modelo Gemini Flash y Claude Sonnet) para acelerar la navegación de código e indexación de relaciones mediante Graphify. Sin embargo, su operación experimental evidenció limitaciones determinantes:
   - En auditorías automáticas de seguridad sobre el Gateway Go, 1 de cada 8 hallazgos emitidos por el agente resultó ser un falso positivo (análisis de cabeceras de proxy).
   - **Cómo se midió ese falso positivo.** La medición proviene de la ejecución 03 registrada en `docs/TOOLS_EVALUATION.md`: una revisión de seguridad de solo lectura de `software/gateway-go` hecha por Antigravity CLI (384 s, estado `SUCCESS`, sin acciones denegadas).
     - **Procedimiento:** el agente emitió 8 hallazgos, cada uno con archivo y línea. Cada hallazgo se contrastó contra el código fuente y, cuando era posible, se reprodujo con una prueba automatizada.
     - **Clasificación:** cada hallazgo se clasificó como **verdadero positivo** si el defecto existía y se reproducía, o como **falso positivo** si el código ya lo impedía.
     - **Resultado:** 7 verdaderos positivos (3 sobre la recarga de claves JWKS; el más grave, un reintento por petición tras un fallo), todos corregidos con su prueba, y 1 falso positivo, la supuesta suplantación mediante la cabecera `X-Forwarded-For`.
     - **Tasa:** falsos positivos / hallazgos emitidos = 1/8 = 12,5 %.
     - **Limitaciones:** es una sola ejecución con 8 hallazgos, así que la cifra describe ese caso y no es una tasa general del agente. Los falsos negativos (defectos que el agente no detectó) no se pueden medir sin una auditoría independiente completa.
   - **Falsos positivos del modelo predictivo.** No aplican de forma directa, porque el modelo es de regresión (predice el % de CPU) y se evalúa con MAE, RMSE y sMAPE. Si se quisiera medirlos, el método previsto es este:
     - Definir como «alerta» una CPU predicha mayor que 80 % (el umbral de SLA).
     - Comparar cada alerta con la CPU real observada 15 minutos después y construir la matriz de confusión.
     - Calcular la tasa de falsos positivos, la precisión y el *recall* sobre el conjunto de prueba.
     - Con el dataset actual el cálculo no sería concluyente: solo 2 de los 864 registros superan el 80 %. Queda como trabajo futuro con datos reales. Mientras tanto, el riesgo de una falsa alarma se contiene con el modo Recommendation-Only: ninguna recomendación se ejecuta sin la aprobación de una persona (HU-07).
   - En ejecuciones desatendidas (*headless*), la herramienta puede registrar códigos de salida 0 con estado `SUCCESS` devolviendo respuestas vacías o interrupciones por tiempo límite.
   - Debido a ello, **todo código, refactorización y texto propuesto por los agentes de IA fue verificado, probado e integrado manualmente por los integrantes del equipo**, manteniendo prohibidos los comandos destructivos o accesos a red no autorizados.

## 3. Resultados cuantitativos medidos con las herramientas

- **Pipeline de Machine Learning (semilla 42):** Random Forest a 15 minutos alcanzó un MAE de 3,22 pp y un RMSE de 4,59 pp en validación, y un MAE de 3,85 pp en el conjunto de prueba, superando al modelo de persistencia (MAE 4,61 pp; −30 % de error) y a la media móvil (MAE 3,74 pp; −14 % de error).
- **Pruebas automatizadas en el monorepo:** Monitoring 112, Gateway Java 12, Gateway Go 32, Data Processing 121 (más 8 omitidas), Prediction 100, Frontend 48, Simulator 10: 435 pruebas aprobadas, ejecutadas el 15/11/2026 (Figuras VIII.3.a a VIII.3.g). El 19/11/2026, tras el Sprint 7, fueron 492 (Tabla 30.a).
- **Verificación integral de salud (*smoke test*):** 14 de 14 pruebas superadas sobre el stack contenerizado completo ejecutado con datos simulados.

---

# VI. DISEÑO DE INGENIERÍA

## VI.1 Listado de Requerimientos funcionales y no funcionales

### Requerimientos funcionales

Tabla 9. Requerimientos funcionales y módulos de implementación

| ID | Requerimiento funcional | Módulo de implementación |
|---|---|---|
| RF-01 | Recopilar métricas de CPU, memoria, red y almacenamiento de nodos de cómputo. | Simulator → Prometheus |
| RF-02 | Recopilar métricas de workloads (solicitudes, concurrencia, throughput y latencia). | Simulator → Prometheus |
| RF-03 | Almacenar métricas históricas con marca temporal y procedencia explícita. | Monitoring / Supabase / SQLite |
| RF-04 | Consultar series históricas por nodo, servicio y ventana temporal. | Monitoring / Data Processing |
| RF-05 | Normalizar y limpiar series temporales tratando valores ausentes. | Data Processing (`src/preprocessing`) |
| RF-06 | Construir retardos (*lags*), medias móviles y variables temporales cíclicas. | Data Processing / Prediction |
| RF-07 | Entrenar y evaluar modelos candidatos (Random Forest, baselines) con partición temporal. | Prediction (`src/training`) |
| RF-08 | Versionar parámetros, métricas y metadatos de datasets y modelos mediante manifiestos. | Prediction (`results/manifest.json`) |
| RF-09 | Servir predicciones de utilización de CPU a 15 minutos mediante endpoint REST protegido. | Prediction (`POST /v1/predictions`) |
| RF-10 | Evaluar alternativas operativas de redistribución de cargas de cómputo. | Prediction (`src/recommendations`) |
| RF-11 | Validar restricciones de SLA, frescura de datos y márgenes de seguridad. | Prediction (`policy.py`) |
| RF-12 | Emitir recomendaciones explicables bajo principio *Recommendation-Only* (`executionAllowed=false`). | Prediction (`POST /v1/recommendations`) |
| RF-13 | Ejecutar experimentos controlados comparando estrategia predictiva frente a línea base. | Experiment Module (PMV3) |
| RF-14 | Calcular consumo energético mediante integración trapezoidal ($E = \int P dt$). | Prediction (`POST /v1/energy`) |
| RF-15 | Comparar valores predichos frente a valores observados en tiempo real. | Frontend / Monitoring |
| RF-16 | Emitir alertas ante riesgos de saturación, subutilización o violación de SLA. | Monitoring / Prediction |
| RF-17 | Generar reportes técnicos exportables en formato CSV y JSON estructurado. | Data Processing / Frontend |
| RF-18 | Autenticar usuarios técnicos mediante tokens JWT seguros. | Gateway / Supabase Auth |
| RF-19 | Administrar permisos mediante control de acceso basado en roles (ADMIN, OPERATOR). | Gateway / Supabase |
| RF-20 | Registrar eventos de auditoría y trazabilidad con encabezados `X-Request-Id`. | Gateway / Microservicios |

### Requerimientos no funcionales

Tabla 10. Requerimientos no funcionales y mecanismos de cumplimiento

| ID | Requerimiento no funcional | Mecanismo técnico de cumplimiento |
|---|---|---|
| RNF-01 | **Seguridad:** Autenticación obligatoria, RBAC, gestión de secretos por variables de entorno y sin credenciales en código. | Supabase Auth + Gateway JWT Verifier. |
| RNF-02 | **Rendimiento:** Latencia de inferencia predictiva p95 inferior a 2,0 segundos bajo condiciones normales. | Modelos Random Forest compactos en memoria. |
| RNF-03 | **Confiabilidad:** Recuperación controlada ante fallos (*fail-fast*) y validación estricta de configuración al arranque. | Manejo de excepciones y códigos de salida explícitos. |
| RNF-04 | **Reproducibilidad:** Trazabilidad absoluta de datos, código fuente, parámetros, semillas y configuraciones. | Semilla fijada (42), manifiestos SHA y Git. |
| RNF-05 | **Mantenibilidad:** Desacoplamiento de lógica de negocio respecto a frameworks externos y bases de datos. | Arquitectura hexagonal por microservicio. |
| RNF-06 | **Observabilidad:** Disponibilidad de métricas internas, registros estructurados y verificación de salud de servicios. | Endpoints `/health` y métricas Prometheus. |
| RNF-07 | **Seguridad operacional:** Prohibición de ejecuciones destructivas autónomas sobre la infraestructura. | Principio *Recommendation-Only* formal. |
| RNF-08 | **Trazabilidad analítica:** Asociación unívoca entre cada recomendación, datos de entrada y reglas evaluadas. | Respuestas con campos `policy_checks` y `origin`. |
| RNF-09 | **Portabilidad:** Despliegue homogéneo y reproducible en plataformas locales y de nube sin dependencias propietarias. | Imágenes Docker y Docker Compose estándar. |

### Historias de usuario por épica y PMV

Tabla 11. Historias de usuario por épica y PMV con criterios de aceptación

| Épica | Historia de Usuario | PMV | Criterios de aceptación (Dado / Cuando / Entonces) |
|---|---|---|---|
| **E1: Observabilidad** | **HU-01:** Como administrador de TI, visualizar en tiempo real métricas de CPU, memoria y red para supervisar la infraestructura. | PMV1 | **Dado** un administrador de TI que accede a la telemetría a través del Gateway; **cuando** consulta las métricas de CPU, memoria y red; **entonces** recibe datos actualizados en intervalos de 15 s. |
| **E1: Observabilidad** | **HU-02:** Como administrador de TI, consultar métricas históricas estructuradas para análisis de patrones. | PMV1 | **Dado** un administrador de TI que requiere series históricas; **cuando** consulta el endpoint de series con filtros temporales; **entonces** obtiene los datos con paginación keyset. |
| **E2: Predicción** | **HU-03:** Como administrador de TI, recibir predicciones de demanda de CPU a 15 minutos para anticipar cargas. | PMV2 | **Dado** un administrador de TI con datos históricos disponibles; **cuando** solicita la predicción de CPU a 15 minutos mediante la API REST; **entonces** recibe la predicción con latencia p95 < 2 s y metadata de origen. |
| **E2: Predicción** | **HU-04:** Como analista de datos, comparar el modelo predictivo frente a baselines bajo los mismos datos. | PMV2 | **Dado** un analista de datos con los mismos datos para el modelo y los baselines; **cuando** evalúa los modelos con validación cronológica; **entonces** se verifica la reducción de MAE frente a persistencia. |
| **E2: Predicción** | **HU-05:** Como analista de datos, versionar y registrar métricas y modelos para reproducibilidad experimental. | PMV2 | **Dado** un analista de datos que entrena y registra modelos; **cuando** finaliza el registro de la configuración y los artefactos; **entonces** se genera un manifiesto técnico con hashes SHA-256 de configuración y artefactos. |
| **E3: Optimización** | **HU-06:** Como administrador de TI, recibir recomendaciones explicables de redistribución de recursos. | PMV2 | **Dado** un administrador de TI que solicita una recomendación de redistribución de recursos; **cuando** el motor de políticas evalúa la solicitud; **entonces** la respuesta incluye la acción sugerida y la justificación explícita de las reglas evaluadas. |
| **E3: Optimización** | **HU-07:** Como administrador de TI, validar y aprobar recomendaciones antes de cualquier ejecución técnica. | PMV2 | **Dado** una recomendación emitida por el sistema; **cuando** el administrador de TI debe validarla antes de cualquier ejecución técnica; **entonces** el modo *Recommendation-Only* (`executionAllowed=false`) impide la ejecución autónoma. Aprobación persistente añadida en el Sprint 7; estado actual: parcial (§VIII.2.3). |
| **E3: Optimización** | **HU-08:** Como administrador de TI, configurar restricciones operativas de SLA y márgenes de seguridad. | PMV2 | **Dado** un administrador de TI que configura restricciones operativas de SLA y márgenes de seguridad; **cuando** los datos están obsoletos o violan los márgenes seguros; **entonces** la política se abstiene de recomendar. |
| **E4: Energía** | **HU-09:** Como directivo, visualizar indicadores de energía física estimada mediante integración numérica. | PMV2-PMV3 | **Dado** un directivo que consulta indicadores de energía y lecturas de potencia disponibles; **cuando** invoca el endpoint `/v1/energy`; **entonces** obtiene la energía estimada mediante cálculo trapezoidal a partir de dichas lecturas. |
| **E4: Energía** | **HU-10:** Como directivo, conocer estimaciones de huella de carbono basadas en factores de emisión oficiales. | PMV3 (trabajo futuro) | **Dado** un directivo que solicita una estimación de huella de carbono; **cuando** no se provee un factor de emisión con fuente verificable; **entonces** el sistema rechaza la estimación. |
| **E5: Visualización** | **HU-11:** Como administrador de TI, disponer de un dashboard interactivo con métricas y predicciones. | PMV2 | **Dado** un administrador de TI con acceso a la interfaz web; **cuando** abre el dashboard servido por Nginx y conectado al Gateway; **entonces** dispone de una interfaz estática responsiva con métricas y predicciones. |
| **E5: Visualización** | **HU-12:** Como administrador de TI, recibir alertas visuales ante saturación o riesgo de incumplimiento de SLA. | PMV2-PMV3 | **Dado** un administrador de TI atento a la saturación o al riesgo de incumplimiento de SLA; **cuando** se presenta una de esas condiciones; **entonces** la interfaz muestra alertas diferenciadas por código de severidad (alta, media, normal). |
| **E5: Visualización** | **HU-13:** Como directivo, exportar reportes consolidados en formatos abiertos estructurados. | PMV3 | **Dado** un directivo que requiere reportes consolidados; **cuando** solicita la exportación de históricos y recomendaciones; **entonces** obtiene los datos en formato CSV y JSON. |
| **E6: Seguridad** | **HU-14:** Como administrador, restringir el acceso a endpoints operativos mediante roles diferenciados. | PMV3 | **Dado** un administrador que restringe el acceso a endpoints operativos por roles; **cuando** una solicitud llega sin el rol `ADMIN` requerido; **entonces** recibe una respuesta HTTP 403 Forbidden. |
| **E6: Seguridad** | **HU-15:** Como usuario autorizado, registrar e iniciar sesión de forma segura mediante credenciales. | PMV1 | **Dado** un usuario autorizado con credenciales; **cuando** se registra e inicia sesión con éxito en Supabase Auth; **entonces** se emite un token JWT válido. |
| **E7: Experimentación** | **HU-16:** Como investigador, ejecutar experimentos comparativos frente a una línea base equivalente. | PMV3 | **Dado** un investigador que ejecuta experimentos frente a una línea base equivalente; **cuando** aplica cargas idénticas a ambos escenarios; **entonces** la ejecución es reproducible y permite comparar los indicadores clave. |

### Flujo de navegación de pantallas

El flujo implementado en la aplicación web estática (HTML5/JS servido mediante Nginx, sin frameworks pesados) guía al usuario desde la autenticación hasta la visualización y análisis de telemetría:

$$\text{Inicio} \longrightarrow \text{Registro} \longrightarrow \text{Confirmación} \longrightarrow \text{Inicio de Sesión} \longrightarrow \text{Dashboard Principal} \longrightarrow \text{Consulta de Métricas}$$

Las pantallas se presentan como **wireframes de baja fidelidad** (escala de grises, con valores ilustrativos o vacíos), elaborados a partir del HTML y JavaScript de `software/frontend` en su versión actual. Los números en círculos negros identifican los elementos que se explican debajo de cada figura. Las capturas del software en funcionamiento se presentan en el Capítulo VIII como evidencia de pruebas. Las Figuras 2 a 5 cubren el acceso; los dos últimos pasos del flujo se muestran como prototipos del PMV1 (Figuras 6 y 7).

El flujo comienza en la página pública `index.html`.

![Wireframe de la página de inicio.](wireframes/wf-00-inicio.png){width=90%}

*Figura 2. Wireframe de la página de inicio.*

**(1) Barra de navegación.** Accesos a Inicio, Dashboard, Login y Registro, y cambio de tema claro u oscuro.

**(2) Iniciar sesión.** Lleva al formulario de acceso (Figura 5).

**(3) Registrarse.** Lleva al formulario de creación de cuenta (Figura 3).

**(4) Tarjetas de características.** Resumen informativo. Las tarjetas de predicción e infraestructura conservan en el código el rótulo «En desarrollo».

**Relación con el flujo.** Es el punto de entrada: según tenga o no una cuenta, el usuario pasa al inicio de sesión o al registro.

La página `register.html` crea la cuenta en Supabase Auth (HU-15).

![Wireframe del formulario de registro de usuario.](wireframes/wf-01-registro.png){width=60%}

*Figura 3. Wireframe del formulario de registro de usuario.*

**(1) Encabezado.** Identidad del producto, cambio de tema y enlace «Volver» al inicio.

**(2) Nombre completo.** Se envía como metadato `full_name`, que el disparador copia a `user_profiles`.

**(3) Correo institucional.** Identificador de acceso y destino del correo de confirmación.

**(4) Contraseña.** Credencial gestionada por Supabase Auth.

**(5) Confirmar contraseña.** El formulario rechaza el envío si no coincide o si falta algún campo.

**(6) Registrar operador.** Ejecuta el alta y se deshabilita mientras la solicitud está en curso.

**(7) Mensaje de estado.** Muestra errores o pide revisar el correo para confirmar la cuenta.

**(8) Enlace a inicio de sesión.** Para usuarios que ya tienen cuenta.

**Relación con el flujo.** Tras un alta sin sesión inmediata, el flujo continúa en el correo de confirmación (Figura 4).

La confirmación ocurre fuera de la aplicación, en el cliente de correo del usuario; el texto en inglés corresponde a la plantilla de Supabase Auth.

![Wireframe del correo de confirmación de cuenta (plantilla externa de Supabase Auth).](wireframes/wf-02-correo-confirmacion.png){width=90%}

*Figura 4. Wireframe del correo de confirmación de cuenta (plantilla externa de Supabase Auth).*

**(1) Asunto.** Identifica el mensaje de confirmación de la dirección de correo.

**(2) Remitente y destinatario.** Supabase Auth envía el mensaje al correo registrado.

**(3) Enlace de confirmación.** Valida la dirección; la aplicación indica `login.html` como destino de retorno (`emailRedirectTo`).

**Relación con el flujo.** Conecta el registro con el inicio de sesión.

La página `login.html` autentica al usuario y obtiene el token JWT (HU-15).

![Wireframe del formulario de inicio de sesión.](wireframes/wf-03-login.png){width=60%}

*Figura 5. Wireframe del formulario de inicio de sesión.*

**(1) Encabezado.** Identidad, cambio de tema y retorno al inicio.

**(2) Correo institucional.** Cuenta registrada.

**(3) Contraseña.** Credencial verificada por Supabase Auth.

**(4) Entrar al sistema.** Comprueba que ambos campos estén completos y solicita la sesión.

**(5) Mensaje de estado.** Muestra la bienvenida o el error de autenticación.

**(6) Crear usuario.** Enlace al registro.

**Relación con el flujo.** Con una sesión válida se redirige al dashboard; sin sesión, el dashboard devuelve al usuario a esta página.

### Prototipos representativos por PMV

Se muestran las pantallas más representativas de cada Producto Mínimo Viable. Los wireframes reflejan la interfaz **actual**: las pestañas y la barra superior se consolidaron en incrementos posteriores al PMV1, por lo que su presencia en las figuras no implica que existieran desde ese hito. En las Figuras 9, 10, 11 y 12 se omite el bloque de filtros compartidos para concentrar la vista en la función explicada.

#### PMV1: observabilidad (HU-01 y HU-02)

Corresponde al paso «Dashboard Principal» del flujo.

![Prototipo PMV1: dashboard principal, pestaña Resumen.](wireframes/wf-04-dashboard-resumen.png){width=90%}

*Figura 6. Prototipo PMV1: dashboard principal, pestaña Resumen.*

**(1) Barra superior.** Navegación (Resumen, Racks, Red de flujos), usuario, rol tomado del token, tema y cierre de sesión.

**(2) Filtros compartidos.** Métrica, clúster, servidor y ventana histórica (5, 15 o 60 minutos), con botón de actualización y estado de la consulta.

**(3) Pestañas.** Organizan las funciones del observatorio; las de predicción, reportes y energía pertenecen a incrementos posteriores.

**(4) Indicadores del conjunto.** Media, servidor más y menos cargado y cantidad por encima del 80 %, calculados en pantalla.

**(5) Respuesta, procedencia y cobertura.** Servidores recibidos, origen del dato (simulado, observado o estimado) y completitud de la telemetría.

**(6) Comparación.** Añade servidores al gráfico o selecciona los más y los menos cargados.

**(7) Gráfico histórico.** Evolución temporal de la métrica (media y rango, o la serie del servidor elegido).

**(8) Ver datos en tabla.** Alternativa textual del gráfico, incorporada en el PMV3 (Figura 12).

**Relación con el flujo.** Se llega desde el inicio de sesión; desde aquí se abre el detalle por servidor.

Corresponde al último paso del flujo, «Consulta de Métricas».

![Prototipo PMV1: consulta de métricas por servidor.](wireframes/wf-05-dashboard-detalle.png){width=90%}

*Figura 7. Prototipo PMV1: consulta de métricas por servidor.*

**(1) Pestaña activa.** «Detalle por servidor», con los mismos filtros de la parte superior.

**(2) Estado y advertencias.** Informa el resultado de la consulta.

**(3) Búsqueda.** Filtra por código de servidor e indica cuántos se listan.

**(4) Tabla de valores.** Clúster, servidor, interfaz o sistema de archivos, valor, procedencia, calidad e instante; permite ordenar por clúster, servidor y valor.

**(5) Paginación.** Recorre el listado por páginas.

**Relación con el flujo.** Cierra el recorrido de observabilidad: del resumen agregado se pasa al dato puntual y su calidad.

#### PMV2: predicción y recomendación (HU-03 y HU-06)

Pestaña «Predicción y recomendación», bloque de demanda futura.

![Prototipo PMV2: predicción de CPU a 15 minutos.](wireframes/wf-06-prediccion.png){width=90%}

*Figura 8. Prototipo PMV2: predicción de CPU a 15 minutos.*

**(1) Selección del recurso.** Exige elegir clúster y servidor en los filtros.

**(2) Pestaña activa.** Agrupa predicción y recomendación.

**(3) Estimar CPU.** Solicita el conjunto de datos a Data Processing y la inferencia a Prediction a través del Gateway.

**(4) Estado.** Informa el avance, el resultado o el error (por ejemplo, historial insuficiente).

**(5) Resultado.** CPU estimada (rotulada como estimada), recurso consultado e instante estimado.

**(6) Trazabilidad.** Horizonte y versión del modelo, procedencia de la entrada y dataset utilizado.

**(7) Advertencias.** Limitaciones reportadas por el servicio sobre los datos usados.

**Relación con el flujo.** Parte de la consulta de métricas (Figura 7) y anticipa la demanda que una recomendación debe considerar.

Bloque «Recomendación con restricciones» de la misma pestaña.

![Prototipo PMV2: recomendación con restricciones operativas.](wireframes/wf-07-recomendacion.png){width=90%}

*Figura 9. Prototipo PMV2: recomendación con restricciones operativas.*

**(1) Telemetría complementaria.** Memoria, latencia p95 y porcentaje de errores ingresados por el operador.

**(2) Instante y procedencia.** Fecha del dato (con la opción «Usar ahora») y origen declarado.

**(3) Evaluar.** Envía la solicitud a la política; también pueden cargarse valores de ejemplo.

**(4) Estado.** Lista para revisión humana, bloqueada por restricciones o no evaluable.

**(5) Acción propuesta.** Mantener capacidad, revisar un aumento o una reducción, o sin propuesta.

**(6) Restricciones evaluadas.** Cada comprobación indica si cumple, excede el límite o carece de evidencia. La aplicación las lista como texto; el wireframe las ordena en filas.

**(7) Límites, advertencias y referencia.** Umbrales de demostración (no son un SLA aprobado) e identificador de la recomendación.

**Relación con el flujo.** Toma el servidor seleccionado, calcula su predicción y entrega una propuesta que no se ejecuta (`executionAllowed=false`).

#### PMV3: aprobación humana, reporte y accesibilidad (HU-07, HU-13 y U-02)

La historia HU-07 figura en el PMV2 del backlog (Tabla 11); el registro persistente de la decisión se implementó en el Sprint 7, dentro del PMV3.

![Prototipo PMV3: decisión humana sobre una recomendación (HU-07).](wireframes/wf-08-aprobacion-hu07.png){width=90%}

*Figura 10. Prototipo PMV3: decisión humana sobre una recomendación (HU-07).*

**(1) Recomendación vigente.** Solo puede decidirse la última evaluada; si cambian los datos hay que evaluar de nuevo.

**(2) Aviso.** Registrar una decisión no ejecuta ningún cambio; es un registro de auditoría.

**(3) Comentario.** Opcional, de hasta 500 caracteres.

**(4) Aprobar o Rechazar.** Disponibles para ADMIN y OPERATOR; los demás roles no ven los botones.

**(5) Confirmación.** Informa el registro o el motivo del rechazo (se admite una decisión por usuario y recomendación).

**(6) Historial.** Decisión, usuario, rol, fecha y comentario.

**Relación con el flujo.** Continúa la Figura 9 y añade la revisión humana. En Render la persistencia es SQLite efímera y no se validó de punta a punta con sesión real (§VIII.2.3).

Pestaña «Reportes y experimento» (a la izquierda) y estructura del documento que genera Data Processing (a la derecha, no es una vista dentro de la aplicación). La tarjeta del experimento de la misma pestaña no se dibuja.

![Prototipo PMV3: reporte histórico en PDF (HU-13).](wireframes/wf-09-reporte-pdf.png){width=90%}

*Figura 11. Prototipo PMV3: reporte histórico en PDF (HU-13).*

**(1) Pestaña activa.** Reportes y experimento.

**(2) Filtro.** Código de hardware y rango de fechas.

**(3) Acciones.** Ver el resumen en pantalla o descargar CSV o PDF.

**(4) Estado.** Confirma la descarga o muestra el error.

**(5) Cabecera del PDF.** Título y fecha de generación en UTC.

**(6) Tabla de indicadores.** Hardware, periodo, fuente, registros, CPU, RAM, carga alta, energía modelada y huecos ignorados.

**(7) Leyenda y advertencias.** Incluye «Datos simulados; energía modelada, no medida».

**Relación con el flujo.** Es una salida del análisis histórico para quien decide; usa los registros históricos del servidor y periodo indicados.

Despliegue de «Ver datos en tabla» bajo el gráfico de la pestaña Resumen.

![Prototipo PMV3: tabla accesible equivalente al gráfico (U-02).](wireframes/wf-10-tabla-accesible.png){width=90%}

*Figura 12. Prototipo PMV3: tabla accesible equivalente al gráfico (U-02).*

**(1) Gráfico.** Lleva una descripción textual (`aria-label`) que remite a la tabla.

**(2) Control desplegable.** Muestra u oculta la tabla.

**(3) Título de la tabla.** Describe el contenido y la unidad.

**(4) Encabezados.** Hora y una columna por serie (mínimo, máximo, media y servidores comparados).

**(5) Filas.** Los mismos datos del gráfico; un guion largo indica ausencia de dato.

**Relación con el flujo.** Ofrece una alternativa textual para el paso de consulta de métricas (Figura 6). No se realizó un escaneo axe o Lighthouse.

---

---

## VI.2 Diseño de base de datos

### Evaluación y selección del motor de base de datos

Para la gestión de metadatos de infraestructura, configuraciones de experimentos, perfiles de usuario y registros históricos de trazabilidad, se evaluaron tres alternativas de bases de datos mediante una matriz de selección con ponderación uniforme del 25 %:

Tabla 12. Evaluación ponderada de los motores de base de datos

| Criterio de evaluación | Peso | PostgreSQL | MySQL | MongoDB |
|---|---|---|---|---|
| Adecuación al modelo estructurado | 25 % | 5 | 4 | 3 |
| Integración con el ecosistema de servicios | 25 % | 5 | 5 | 5 |
| Reproducibilidad y soporte de contratos | 25 % | 5 | 5 | 4 |
| Facilidad de operación y mantenimiento | 25 % | 4 | 4 | 4 |
| **Puntaje total (sobre 20)** | **100 %** | **19** | **18** | **16** |
| **Puntaje ponderado (sobre 5,00)** | **100 %** | **4,75** | **4,50** | **4,00** |

Se seleccionó **PostgreSQL** por su robustez relacional, soporte nativo de extensiones temporales y capacidades avanzadas de integridad referencial. Para el despliegue en la nube se emplea **Supabase**, que proporciona PostgreSQL administrado junto con servicios integrados de autenticación (Supabase Auth) y políticas de seguridad por fila (RLS). En paralelo, para garantizar reproducibilidad local y ejecución de pruebas sin dependencia de red externa, se diseñó un perfil con **SQLite** en desarrollo, compartiendo contratos de consulta idénticos con PostgREST.

Las métricas temporales de alta frecuencia se almacenan de forma complementaria en Prometheus, especializando a PostgreSQL para la persistencia transaccional y relacional.

### Diseño lógico y físico de la base de datos

El diseño lógico define las entidades principales: nodos de cómputo (`hardware`), registros temporales de telemetría (`logs`), perfiles de usuario (`user_profiles`) y asignaciones de seguridad (`user_roles`).

![Modelo lógico de la base de datos de Green AI: usuario, hardware y logs en el esquema public, y perfiles y roles asociados a Supabase Auth](../informe-corregido/evidencias/modelo-logico-green-ai.png)  
*Figura 13. Modelo lógico de la base de datos relacional (entidades y relaciones del esquema desplegado).*

El diseño físico traslada las entidades a tablas relacionales con claves foráneas, restricciones de no nulidad, índices en columnas de marca temporal (`timestamp`) y tipos de datos normalizados. El Listado 1 reproduce definiciones versionadas en el repositorio. Las tablas `hardware` y `logs` provienen del esquema de **pruebas de contrato**, que replica el snapshot del 22/09/2026 y omite la tabla `usuario` y su clave foránea; no es un volcado completo de Supabase. Las tablas de perfiles y roles provienen del script de autenticación.

**Listado 1.** Definición física de tablas e índices.

```sql
-- Extracto de software/data-processing/infrastructure/persistence/postgres/contract-schema.sql
CREATE TABLE public.hardware (
    hardware_id     varchar(20) PRIMARY KEY,
    usuario_id      varchar(20) NOT NULL,
    hostname        varchar(100) NOT NULL,
    ip_address      varchar(45) NOT NULL,
    cpu_cores       integer NOT NULL,
    ram_gb          numeric(6,2) NOT NULL,
    max_watts       numeric(6,2) NOT NULL,
    ubicacion_rack  varchar(50),
    estado          varchar(20) DEFAULT 'activo',
    fecha_registro  timestamptz DEFAULT now()
);

CREATE TABLE public.logs (
    log_id               varchar(20) PRIMARY KEY,
    hardware_id          varchar(20) NOT NULL REFERENCES public.hardware(hardware_id) ON DELETE CASCADE,
    "timestamp"          timestamptz NOT NULL,
    cpu_utilization_pct  numeric(5,2) NOT NULL,
    ram_utilization_pct  numeric(5,2) NOT NULL,
    temperatura_celsius  numeric(5,2) NOT NULL,
    energia_watts        numeric(6,2) NOT NULL,
    prediccion_watts     numeric(6,2) NOT NULL,
    accion_recomendada   varchar(100),
    cumple_sla           boolean DEFAULT true
);
CREATE INDEX idx_logs_hardware_timestamp ON public.logs (hardware_id, "timestamp" DESC);
CREATE INDEX idx_logs_timestamp ON public.logs ("timestamp" DESC);

-- Extracto de software/frontend/supabase-auth-setup.sql
create table if not exists public.user_profiles (
  id uuid primary key references auth.users(id) on delete cascade,
  full_name text not null default '',
  created_at timestamptz not null default now()
);

create table if not exists public.user_roles (
  user_id uuid primary key references auth.users(id) on delete cascade,
  role public.app_role not null default 'OPERATOR'
);
```

Los diagramas de 13 entidades (proyectos, clústeres, nodos, cargas, modelos, experimentos, etc.) incluidos en versiones anteriores de este informe correspondían a un diseño conceptual inicial que no se implementó; se reemplazaron por el esquema realmente desplegado.

### Procedimientos almacenados y funciones en base de datos

En atención a las observaciones docentes respecto a la evidencia de lógica de base de datos (indicador 11 de la lista de cotejo), el sistema implementa en Supabase una función PL/pgSQL con privilegios de seguridad elevados (`SECURITY DEFINER`) denominada `public.handle_new_auth_user()`, activada automáticamente mediante un disparador (*trigger*) sobre la tabla `auth.users` (`software/frontend/supabase-auth-setup.sql`). 

Esta función sincroniza de manera segura la creación de cuentas de usuario en el subsistema de autenticación con la tabla relacional `public.user_profiles`, asignando por defecto el rol de `OPERATOR` y configurando las políticas de aislamiento RLS (*Row Level Security*) correspondientes.

**Listado 2.** Función y disparador de sincronización de usuarios (`software/frontend/supabase-auth-setup.sql`).

```sql
create or replace function public.handle_new_auth_user()
returns trigger
language plpgsql
security definer set search_path = ''
as $$
begin
  insert into public.user_profiles (id, full_name)
  values (new.id, coalesce(new.raw_user_meta_data ->> 'full_name', ''))
  on conflict (id) do nothing;

  insert into public.user_roles (user_id, role)
  values (new.id, 'OPERATOR')
  on conflict (user_id) do nothing;

  return new;
end;
$$;

drop trigger if exists on_auth_user_created_green_ai on auth.users;
create trigger on_auth_user_created_green_ai
after insert on auth.users
for each row execute procedure public.handle_new_auth_user();
```

---

## VI.3 Arquitectura de la solución planteada

### Evaluación y selección de la arquitectura de software

Se evaluaron tres estilos arquitectónicos para el prototipo experimental considerando la complejidad de operación y las restricciones académicas:

Tabla 13. Evaluación ponderada de los estilos arquitectónicos

| Criterio de evaluación (peso) | Monolito en capas | Microservicios clásicos | Microservicios con hexagonal (Híbrida) |
|---|---|---|---|
| Desacoplamiento dominio / infraestructura (25 %) | 3 | 3 | 5 |
| Independencia tecnológica por componente (20 %) | 1 | 5 | 5 |
| Testabilidad aislada sin infraestructura (20 %) | 3 | 3 | 5 |
| Viabilidad en planes gratuitos de nube (20 %) | 5 | 2 | 3 |
| Gestionabilidad para equipo de 4 personas (15 %) | 5 | 2 | 3 |
| **Puntaje ponderado (sobre 5,00)** | **3,30** | **3,05** | **4,30** |

Se seleccionó la **arquitectura de microservicios con diseño hexagonal por servicio**, obteniendo 4,30 puntos. Esta arquitectura permite desacoplar la lógica de dominio de los detalles de infraestructura, posibilitando que componentes con requerimientos tecnológicos dispares (Java en monitoreo, Python en Machine Learning, Go en pasarela de acceso) colaboren a través de contratos HTTP/REST explícitos sin acoplamiento binario.

### Estructura de componentes y vista de paquetes UML

La solución se organiza en servicios independientes que aplican arquitectura hexagonal:
- **Simulator (`software/simulator`):** CLI en Python que modela la telemetría temporal de 50 servidores universitarios exportando métricas a Prometheus (10 pruebas unitarias).
- **Monitoring (`software/monitoring`):** Microservicio en Java 21 y Spring Boot con arquitectura hexagonal estricta (puerto `QueryMetrics` y adaptadores Prometheus/Fixture) que expone el catálogo y series de recursos (112 pruebas unitarias).
- **Data Processing (`software/data-processing`):** Servicio en Python y FastAPI que normaliza series temporales y gestiona el acceso a históricos mediante adaptadores intercambiables para Supabase/PostgREST y SQLite local (121 pruebas unitarias).
- **Prediction (`software/prediction`):** Servicio en Python y FastAPI que encapsula el modelo predictivo (Random Forest), el cálculo de energía trapezoidal y el motor de políticas de recomendación (*Recommendation-Only*) (100 pruebas unitarias).
- **API Gateway (`software/gateway` / `gateway-go`):** Pasarela de acceso con validación JWT, RBAC y enrutamiento perimetral. La implementación Java Spring Cloud cuenta con 12 pruebas (19 al 19/11/2026); la alternativa ligera en Go 1.25 stdlib contaba con 32 pruebas automatizadas al 15/11/2026 (40 al 19/11/2026).
- **Frontend (`software/frontend`):** Aplicación web estática en HTML5/JS servida por Nginx que consume exclusivamente los endpoints expuestos por el API Gateway (48 pruebas).

![Vista de paquetes UML](../informe-corregido/evidencias/p033-img009.png)  
*Figura 14. Vista de paquetes UML conceptual inicial (incluye componentes previstos).*

> **Nota aclaratoria sobre la Figura 14:** El diagrama inicial representaba la visión conceptual preliminar con un bus de eventos en RabbitMQ y orquestación externa. La arquitectura implementada en PMV1 y PMV2 opera de forma síncrona mediante APIs REST bajo el API Gateway, integrando la política de recomendación dentro del Prediction Service sin requerir RabbitMQ.

![Vista de componentes actualizada](../informe-corregido/evidencias/componentes-green-ai.png)

*Figura 15. Vista de componentes actualizada: arquitectura hexagonal por microservicio, comunicación REST por el API Gateway y sin RabbitMQ (fuente: herramientas_IA/diagramas/componentes-green-ai.puml).*

### Integración de los servicios Python con Supabase

Supabase cumple dos funciones distintas en Green AI (Figura 15: bloque «Supabase» y flechas «JWKS» y «PostgREST / SQLite»), y cada una llega a los servicios por un camino diferente. Ningún servicio Python usa la librería cliente de Supabase ni una conexión directa a PostgreSQL: los dos caminos son HTTP sobre contratos explícitos.

1. **Identidad (Supabase Auth).** El frontend inicia sesión con `supabase.auth.signInWithPassword` usando la URL del proyecto y la clave publicable (`config.local.js`, nunca la clave de servicio) y obtiene un JWT. El API Gateway valida ese JWT contra el emisor y el conjunto de claves públicas de Supabase (`GATEWAY_AUTH_ISSUER_URI`, `GATEWAY_AUTH_JWK_SET_URI`, audiencia `authenticated`). Solo entonces reenvía la petición a los servicios internos. Para las decisiones HU-07, el Gateway agrega la identidad del usuario en cabeceras y el secreto compartido `X-Green-Gateway-Secret`; sin ese secreto, Prediction responde 401 «Petición no originada en el Gateway» (Figura VIII.46).
2. **Datos históricos (Supabase Data API).** El servicio Data Processing (FastAPI) define el puerto de dominio `HistoricalLogsSource`. Su adaptador `SupabaseHistoricalLogsAdapter` consulta con `httpx` el endpoint PostgREST `GET {SUPABASE_URL}/rest/v1/logs`, con filtros por `hardware_id` y rango de `timestamp`, orden estable y paginación por cursor de 500 filas como máximo. Envía `apikey` y `Authorization: Bearer {SUPABASE_READ_TOKEN}` y traduce los errores HTTP (401/403, 504, 4xx) a errores del dominio. El caso de uso `read_historical_logs` no conoce Supabase: recibe el puerto.
3. **Selección por configuración.** `infrastructure/historical_sources.py` elige el adaptador según `HISTORICAL_SOURCE` (`none`, `supabase` o `sqlite`), validado junto con `SUPABASE_ENABLED`. SQLite solo se admite con `APP_ENV=development` o `test`, porque no replica Auth, RLS ni procedimientos de Supabase. Los secretos se cargan solo desde variables de entorno; el repositorio versiona únicamente `.env.example` vacío.

Tabla 13.a. Puntos de integración entre los servicios y Supabase

| Componente | Uso de Supabase | Mecanismo | Configuración |
|---|---|---|---|
| Frontend | Autenticación de usuarios | `@supabase/supabase-js` con clave publicable | `supabaseUrl`, `supabasePublishableKey` |
| API Gateway (Java/Go) | Validación del JWT emitido por Supabase Auth | Verificación JWKS, emisor y audiencia | `GATEWAY_AUTH_ISSUER_URI`, `GATEWAY_AUTH_JWK_SET_URI` |
| Data Processing (Python) | Lectura de la tabla `logs` (solo `SELECT`) | Adaptador `SupabaseHistoricalLogsAdapter`: `httpx` → PostgREST | `HISTORICAL_SOURCE=supabase`, `SUPABASE_URL`, `SUPABASE_API_KEY`, `SUPABASE_READ_TOKEN` |
| Data Processing (Python, desarrollo) | Sustituto local de la fuente | Adaptador `SqliteHistoricalLogsAdapter` sobre el mismo puerto | `HISTORICAL_SOURCE=sqlite`, `SQLITE_PATH`, `APP_ENV=development` |
| Prediction (Python) | No accede a Supabase; confía en la identidad que reenvía el Gateway | Cabeceras de identidad + `X-Green-Gateway-Secret` | Secreto compartido por variable de entorno |

En el entorno de pruebas en Render, Data Processing se configuró con `HISTORICAL_SOURCE=supabase`, y la consulta `/api/v1/reports/historical-summary` del nodo HW045 (10–11/07) respondió 200 con `source=supabase` y 40 registros. Limitación reconocida: la lectura funciona porque la política RLS de `logs` es permisiva; al endurecerla, `SUPABASE_READ_TOKEN` deberá ser un JWT de lectura dedicado con permiso mínimo de `SELECT`. Los enlaces directos a ambos adaptadores están en el Anexo G.

### Vista de despliegue y topología física

El flujo de procesamiento sigue la secuencia:
$$\text{Simulator} \longrightarrow \text{Prometheus} \longleftarrow \text{Monitoring} \longleftarrow \text{API Gateway} \longleftarrow \text{Frontend}$$
$$\text{Frontend} \longrightarrow \text{API Gateway} \longrightarrow \text{Prediction / Data Processing} \longleftrightarrow \text{Supabase / SQLite}$$

La solución se despliega en dos modalidades verificadas:
1. **Entorno local de desarrollo (`green-ai-mono`):** Orquestado integralmente mediante Docker Compose (`docker-compose.yml`), levantando los contenedores de Simulator, Prometheus, Monitoring, Data Processing, Prediction, API Gateway (Java o Go) y Frontend bajo una red interna aislada, conectando opcionalmente con Supabase externo o SQLite local. Supera la verificación integral *smoke test* de 14/14 casos.
2. **Entorno de calidad en la nube (*Staging* en Render + GitHub Pages):** Los microservicios analíticos se despliegan como servicios web en contenedores sobre Render (`*-dev.onrender.com`), el frontend estático se publica en GitHub Pages mediante HTTPS, y la persistencia de autenticación e históricos opera sobre Supabase en la nube.

![Vista de despliegue UML](../informe-corregido/evidencias/p034-img010.png)  
*Figura 16. Vista de despliegue UML conceptual inicial (incluye orquestación prevista en Kubernetes).*

> **Nota aclaratoria sobre la Figura 16:** El diagrama original mostraba la planificación tentativa con despliegue en clúster Kubernetes. En la implementación real, la solución opera de forma verificada sobre Docker Compose en local y servicios web en Render y GitHub Pages. Kubernetes queda considerado exclusivamente como trabajo futuro para escalamiento a gran escala.

![Vista de despliegue actualizada](../informe-corregido/evidencias/despliegue-green-ai.png)

*Figura 17. Vista de despliegue actualizada: GitHub Pages, seis servicios en Render (rama test), Supabase y Docker Compose local; sin Kubernetes (fuente: herramientas_IA/diagramas/despliegue-green-ai.puml).*

# VII. GESTIÓN DEL PROYECTO

### VII.1. Acta de Constitución del Proyecto (Project Charter)

Tabla 14. Acta de constitución del proyecto (Project Charter)

|Elemento|Descripción|
|---|---|
|Nombre del proyecto|Green AI: Monitoreo y predicción de demanda computacional para apoyar la gestión eficiente de recursos en entornos universitarios (Proyecto 20)|
|Líder del proyecto / Product Owner|Jhonny Cristhian Quintana Carhuaricra (documentación y pruebas)|
|Scrum Master / ML Lead|Gina Diana Barrera Peña (datos y modelos)|
|Backend, contratos e integración|Ricardo Porras Veli|
|Infraestructura, Docker y observabilidad|Leonid Kisley Orlando Huamán Collazos|
|Asistencia técnica de IA|Claude (asistente de IA de Anthropic, bajo supervisión humana estricta para tareas de coordinación técnica, revisión y redacción)|
|Patrocinador / Asesor académico|Ing. Jorge Alfredo Guevara Jiménez|
|Propósito central|Diseñar, desarrollar y evaluar experimentalmente una plataforma inteligente orientada a la observabilidad y predicción de la demanda computacional de CPU en entornos de cómputo universitarios, con la finalidad de emitir recomendaciones desacopladas de optimización de recursos que mitiguen el consumo energético sin degradar los acuerdos de nivel de servicio (SLA). La plataforma opera bajo condiciones de evaluación transparentes y reproducibles sobre datos simulados; las metas de ahorro energético y los umbrales de SLA constituyen variables experimentales de evaluación y no resultados garantizados de forma previa a la ejecución de las pruebas controladas.|
|Presupuesto financiero real|S/ 0.00. El proyecto opera bajo costo monetario de caja nulo, utilizando infraestructura física personal o de laboratorio universitario, herramientas de código abierto (open source) y capas gratuitas (free tier). La valoración comercial referencial de ingeniería y reservas bajo metodología PMBOK se cuantifica en S/ 24,872.40.|
|Gobernanza operativa|Modalidad Recommendation-Only: el servicio de predicción y toma de decisiones opera de manera desacoplada y emite recomendaciones de asignación de recursos estrictamente auditables bajo supervisión humana (`executionAllowed=false`). El sistema no posee autorización para ejecutar acciones autónomas ni modificaciones directas sobre infraestructura en producción. El entorno de ejecución se orquesta mediante Docker Compose (no se implementó clúster Kubernetes ni orquestación física autónoma en producción).|
|Exclusiones del alcance|Acciones correctivas o escalados automáticos sobre infraestructura de producción; medición directa de potencia física mediante hardware eléctrico (se utiliza un modelo proxy lineal matemático P(u) salvo provisión de instrumentación institucional); despliegue institucional definitivo en centros de cómputo universitarios.|

### VII.2. Contexto, Caracterización y Adaptación Metodológica (Tailoring Scrum)

#### VII.2.1. Justificación de la selección metodológica

La definición del enfoque metodológico se sustentó en una evaluación multicriterio ponderada, contrastando el marco ágil frente a modelos tradicionales predictivos e híbridos:

- Enfoque ágil: 4.85 / 5.00.
- Enfoque híbrido: 4.35 / 5.00.
- Enfoque predictivo (Waterfall): 2.50 / 5.00.

Los criterios de ponderación asignados fueron: capacidad de adaptación al cambio (25 %), nivel de incertidumbre técnica experimental en aprendizaje automático (20 %), entrega incremental verificable por Producto Mínimo Viable (20 %), retroalimentación periódica con el asesor (20 %) y restricciones operativas de recursos (15 %).

La adopción de Scrum con elementos de flujo visual Kanban (*Scrumban*) responde a la naturaleza iterativa del modelado predictivo, permitiendo validar la observabilidad (PMV1), los modelos de regresión y el motor de políticas (PMV2), y el aseguramiento del proceso de software con el documento final y su guía de uso (PMV3) en incrementos verificables de dos semanas.

#### VII.2.2. Adaptación de ceremonias y prácticas (Tailoring)

Tabla 15. Adaptación de ceremonias y prácticas Scrum (tailoring)

|Práctica / Ceremonia|Adaptación en el proyecto Green AI|
|---|---|
|Product Backlog|Catálogo de 20 requerimientos funcionales (RF-01 a RF-20) expresados como Historias de Usuario (HU) con criterios de aceptación BDD (Given-When-Then), organizadas por PMV en el tablero oficial de Trello en el workspace UC.|
|Duración de los Sprints|Ocho Sprints en total dentro del ciclo académico: los Sprints 1 a 6 son de 14 días calendario (2 semanas); por el calendario lectivo, que concluye el 30/11/2026, los Sprints 7 y 8 se reducen a una semana cada uno (17/11–23/11 y 24/11–30/11), adaptación (*tailoring*) propia de este proyecto.|
|Daily Scrum adaptado|Sincronizaciones virtuales asíncronas tres veces por semana (lunes, miércoles y viernes) mediante grupo de mensajería (WhatsApp) y registro auditable en tarjetas de Trello, adecuándose a los horarios heterogéneos del equipo.|
|Refinamiento y Planificación|Sesiones integradas de planificación al inicio de cada sprint para priorizar historias, estimar esfuerzo y revisar criterios de aceptación técnicos sin sobrecarga administrativa.|
|Enfoque de procesos en el PMV3|En los Sprints 7 y 8 el trabajo se centra en procesos y entregables de la Unidad IV: flujo Git `test`→`main` con *pull request* revisado, CI/CD documentado, convención `PMVn-HUxx` y DoD por tarjeta en Trello, ingeniería inversa, calidad FURPS+/OWASP por olas, pruebas con usuarios finales, pruebas de rendimiento y de ML, informe final con guía de uso (base: `entregables/guia-de-uso/GUIA-RAPIDA-USUARIO.md`), artículo, póster y video. Cada sprint cierra con Sprint Review y Retrospectiva.|
|Sprint Review y Retrospectiva|Demostración técnica del incremento funcional ante el asesor académico al cierre de cada sprint, y ejecución de análisis retrospectivo formal bajo ciclo PDCA (Plan-Do-Check-Act) al término de cada PMV.|

#### VII.2.3. Matriz de asignación de roles y responsabilidades (RACI)

La gestión operativa del proyecto distribuye las responsabilidades entre los cuatro integrantes del equipo, considerando además la asistencia técnica de inteligencia artificial como soporte de coordinación supervisado. Ante el requisito de 5 roles de la rúbrica S8 frente a un equipo de 4 integrantes, las funciones de aseguramiento de calidad (QA) y operaciones de infraestructura (DevOps) se asumen de manera transversal y compartida entre los integrantes.

Tabla 16. Matriz de asignación de roles y responsabilidades (RACI)

|Actividad / Entregable de ingeniería|Jhonny Quintana (PO)|Gina Barrera (SM/ML)|Ricardo Porras (Dev)|Leonid Huamán (Infra)|Claude (IA)|
|---|---|---|---|---|---|
|Gestión del Product Backlog y priorización de HU|R / A|C|I|I|C|
|Facilitación de ceremonias ágiles y sprints|C|R|I|I|I|
|Orquestación con Docker Compose y observabilidad (Prometheus/Grafana)|I|I|C|R|I|
|Pipeline ETL e imputación de telemetría sintética|I|R|R|C|I|
|Entrenamiento y evaluación de modelos ML (Random Forest y baselines)|I|R|C|I|I|
|API Gateway, microservicios REST y contratos OpenAPI|C|C|R|C|I|
|Policy Engine y recomendaciones en modo Recommendation-Only|A|C|R|C|I|
|Pruebas automatizadas (unitarias, contrato, integración y smoke)|R|C|R|R|C|
|Documentación técnica, trazabilidad y control de cambios|R / A|C|C|C|R|

**Leyenda:**

![](../informe-corregido/evidencias/p037-img011.png)

- **R (Responsible):** integrante responsable de ejecutar la actividad técnica.
- **A (Accountable):** aprobador final y responsable directo de la calidad del entregable.
- **C (Consulted):** persona o soporte consultado durante la ejecución técnica.
- **I (Informed):** integrante que se mantiene informado del avance y resultado.

#### VII.2.4. Mapa de stakeholders (partes interesadas)

![Figura VII.2.4. Mapa de stakeholders](../informe-corregido/evidencias/p037-img012.png)

Figura VII.2.4. Mapa de stakeholders del proyecto Green AI.

El análisis de partes interesadas clasifica a los actores según su nivel de poder e interés:

1. **Promotores clave (Alto interés / Alto poder):** Asesor académico (Ing. Jorge Alfredo Guevara Jiménez) y docente evaluador de la asignatura, quienes validan la rigurosidad metodológica, el cumplimiento de la consigna ICACIT y la aprobación formal de los entregables.
2. **Equipo ejecutor (Alto interés / Alto poder operativo):** Integrantes del equipo de ingeniería de sistemas (Product Owner, Scrum Master y Desarrolladores), responsables directos de la construcción, verificación y despliegue del software.
3. **Interesados operacionales (Medio-alto interés / Poder medio):** Administradores de infraestructura de TI y operadores de centros de datos universitarios, beneficiarios potenciales de las recomendaciones de dimensionamiento y consumo energético.
4. **Comunidad universitaria (Medio interés / Bajo poder):** Docentes, investigadores y estudiantes cuyos servicios computacionales dependen de la alta disponibilidad de los servidores.

![](../informe-corregido/evidencias/p038-img013.png)

Figura VII.2.5. Modelado UML de partes interesadas y flujos de interacción del sistema.

#### VII.2.5. Registro adaptativo y cuantificado de riesgos por PMV (Cálculo del VME)

La gestión de riesgos se abordó de manera cuantitativa vinculando cada amenaza identificada con su probabilidad de ocurrencia y su impacto económico estimado en horas de ingeniería (valoradas a la tarifa de referencia de S/ 30.00 / h). La suma de los Valores Monetarios Esperados (VME = Probabilidad × Impacto) sustenta directamente la Reserva de Contingencia del presupuesto PMBOK:

Tabla 17. Registro cuantitativo de riesgos y planes de respuesta

|ID|Riesgo identificado|PMV|Probabilidad|Impacto (h / S/)|VME (S/)|Plan de respuesta / Mitigación de ingeniería|
|---|---|---|---|---|---|---|
|R1|Indisponibilidad de telemetría institucional en tiempo real por restricciones de acceso|PMV1–3|0.60|40 h (S/ 1,200.00)|S/ 720.00|Desarrollo de un simulador estocástico multirrecurso (Simulator) y uso de un dataset sintético reproducible con 100,000 registros, explicitando el origen simulado en toda la documentación.|
|R2|Límites de recursos en hosting gratuito en la nube (suspensión por inactividad y RAM < 512 MiB)|PMV2–3|0.50|30 h (S/ 900.00)|S/ 450.00|Desarrollo de Gateway alternativo liviano en Go (~16 MB / ~10-16 MiB RAM), optimización multi-etapa de imagen de Prediction (510 MB) y mantenimiento de stack local en Docker Compose como entorno de respaldo.|
|R3|Degradación del desempeño predictivo del modelo o desvío de patrones (data drift)|PMV3|0.40|40 h (S/ 1,200.00)|S/ 480.00|Mantenimiento permanente de modelos baseline de referencia (persistencia y promedio móvil), evaluación del error por régimen de carga e implementación de políticas de seguridad.|
|R4|Configuración de políticas de seguridad permisivas (Row Level Security - RLS) en base de datos cloud|PMV2–3|0.30|50 h (S/ 1,500.00)|S/ 450.00|Aislamiento mediante perfil SQLite para desarrollo local desacoplado, auditoría de endpoints con PostgREST y endurecimiento de políticas de acceso antes del despliegue público.|
|R5|Indisponibilidad temporal o sobrecarga académica de algún integrante del equipo|PMV1–3|0.30|32 h (S/ 960.00)|S/ 288.00|Asignación cruzada de responsabilidades técnicas, centralización en monorepo unificado con un solo Git y documentación exhaustiva de contratos de interfaz OpenAPI.|
|**TOTAL**|**Valor Monetario Esperado acumulado (Reserva de Contingencia)**||||**S/ 2,388.00**||

### VII.3. Plan de calidad y criterios de cierre (Definition of Done - DoD)

Para garantizar la calidad técnica y la gobernanza del producto en cada incremento funcional, se establecieron criterios rigurosos de cierre que condicionan el paso de cualquier Historia de Usuario a la columna *Done*:

1. **Criterios de aceptación BDD:** la funcionalidad debe cumplir estrictamente con los escenarios definidos bajo la sintaxis Given-When-Then (Dado-Cuando-Entonces).
2. **Pruebas automatizadas por servicio:** el código debe contar con pruebas automatizadas que verifiquen su comportamiento dentro del monorepo. Al 15/11/2026, las suites registraban (las cifras del 19/11/2026 están en la Tabla 30.a):
   - Monitoring Service: 112 pruebas verificadas (0 fallos).
   - Gateway Java: 12 pruebas verificadas (0 fallos).
   - Gateway Go: 32 pruebas unitarias y de integración (0 fallos).
   - Data Processing Service: 121 pruebas pasadas (incluyendo 114 de contrato común entre SQLite y PostgreSQL).
   - Prediction Service: 100 pruebas pasadas (suite unitaria y de API).
   - Frontend: 48 pruebas verificadas (13 estructurales y 35 de lógica de presentación).
   - Simulator: 10 pruebas ejecutadas (10/10 en entorno contenedorizado).
   - Verificación de humo integral (Smoke Test): 14/14 escenarios end-to-end exitosos.
3. **Integración continua y control de versiones:** código integrado en la rama correspondiente (`test` o `main`) del monorepo unificado mediante Pull Request revisado, sin conflictos pendientes ni submódulos anidados.
4. **Contratos de interfaz OpenAPI:** especificaciones OpenAPI v3 sincronizadas y coherentes entre proveedores y consumidores de API REST.
5. **Seguridad y secretos:** ausencia de credenciales, contraseñas o tokens embebidos en el repositorio (uso exclusivo de variables de entorno con plantillas `.env.example` vacías).
6. **Inspección estática y calidad:** análisis de código sin advertencias bloqueadoras ni vulnerabilidades críticas conocidas en dependencias.
7. **Evidencia auditable:** toda afirmación o funcionalidad debe estar respaldada por un comando reproducible o una captura verificable registrada en el informe técnico.

#### VII.3.1. Estructura de Desglose del Trabajo (EDT / WBS)

La Estructura de Desglose del Trabajo se reorganizó formalmente en atención a las observaciones de la auditoría docente, estructurándose en dos ramas maestras de primer nivel: **Gestión del Proyecto** e **Ingeniería de la Solución**. Se retiraron del alcance paquetes técnicos no ejecutados (como clúster Kubernetes K3s/Minikube, pruebas con Locust, orquestación con RabbitMQ o servidores SonarQube dedicados), manteniéndose únicamente los componentes reales y verificables.

![Figura. EDT del proyecto Green AI](../informe-corregido/evidencias/edt-green-ai.png)

Figura VII.3.1. Estructura de Desglose del Trabajo (EDT) del proyecto Green AI con ramas de Gestión e Ingeniería.

La jerarquía detallada de la EDT se desglosa a continuación:

```
Green AI
├── 1. Gestión del proyecto
│   ├── 1.1 Inicio: charter, stakeholders
│   ├── 1.2 Planificación: backlog, EDT, cronograma, presupuesto, riesgos, comunicaciones
│   ├── 1.3 Monitoreo y control: sprints, Trello, reporte de estado, Gantt ejecutado, registro de cambios
│   ├── 1.4 Calidad: DoD, matriz de pruebas por HU, auditoría FURPS+/OWASP (olas 1 a 3)
│   └── 1.5 Cierre: acta, lecciones aprendidas, informe final, sustentación
└── 2. Ingeniería
    ├── 2.1 Requisitos: RF/RNF, HU con criterios Given/When/Then
    ├── 2.2 Arquitectura: componentes, despliegue, contratos OpenAPI
    ├── 2.3 PMV1 Observabilidad: Simulator, Prometheus, Monitoring, Gateway, Frontend, Auth
    ├── 2.4 PMV2 Inteligencia: Data Processing, PoC, Prediction, política de recomendación, energía
    ├── 2.5 PMV3 Procesos, calidad y entregables finales: ingeniería inversa, proceso de desarrollo y CI/CD, calidad FURPS+/OWASP, pruebas con usuarios y de rendimiento/ML, informe final con guía de uso, artículo, póster y video (el experimento baseline vs Green AI y los reportes JSON/CSV ya se demostraron en PMV2)
    ├── 2.6 Infraestructura y despliegue: Docker Compose, nube de staging, CI
    └── 2.7 Pruebas: unitarias, contrato, integración, smoke, carga
```

#### VII.3.2. Tabla Resumen de Paquetes de Trabajo por PMV y Responsable

Tabla 18. Paquetes de trabajo por PMV y responsable

|Código EDT|Paquete de trabajo|Rama EDT|PMV / Ciclo|Sprint|Responsable principal|Entregable auditable|
|---|---|---|---|---|---|---|
|1.1|Inicio del proyecto y Project Charter|Gestión|Transversal|Sprint 1|Jhonny Quintana (PO)|Project Charter firmado y registro de partes interesadas|
|1.2|Planificación de alcance, EDT y presupuesto|Gestión|Transversal|Sprint 1|Jhonny Quintana (PO) + Gina Barrera (SM)|Backlog priorizado, EDT, presupuesto PMBOK y plan de riesgos|
|1.3|Monitoreo, control y gestión de cambios|Gestión|Transversal|Sprints 1–8|Gina Barrera (SM) + Jhonny Quintana (PO)|Tablero Trello en workspace UC, Gantt ejecutado y bitácora CHG|
|1.4|Aseguramiento de calidad y matriz DoD|Gestión|Transversal|Sprints 1–8|Gina Barrera (SM) + Ricardo Porras (Dev)|Criterios Given-When-Then y suites de pruebas automatizadas|
|1.5|Cierre administrativo y sustentación|Gestión|Cierre|Sprint 8|Todo el equipo|Informe final consolidado, repositorio archivado y defensa oral|
|2.1|Análisis de requisitos (RF-01 a RF-20)|Ingeniería|PMV1|Sprint 1|Jhonny Quintana (PO)|Especificación de requerimientos funcionales y no funcionales|
|2.2|Arquitectura de software y contratos|Ingeniería|PMV1|Sprints 1–2|Ricardo Porras (Dev) + Leonid Huamán (Infra)|Diagramas de componentes, contratos OpenAPI y vista de datos|
|2.3|PMV1: Pipeline de observabilidad|Ingeniería|PMV1|Sprints 1–3|Leonid Huamán (Infra) + Ricardo Porras (Dev)|Simulator, Prometheus, Monitoring (112 tests), Gateway y Frontend|
|2.4|PMV2: Modelado predictivo y decisiones|Ingeniería|PMV2|Sprints 4–6|Gina Barrera (ML) + Ricardo Porras (Dev)|Dataset sintético, Random Forest (100 tests), Policy Engine y energía|
|2.5|PMV3: Procesos de software, calidad y entregables finales|Ingeniería|PMV3|Sprints 7–8|Todo el equipo (J, G, R, L)|Ingeniería inversa (7 fases), proceso de desarrollo y CI/CD documentados, calidad FURPS+/OWASP (olas 2 y 3), pruebas con usuarios finales, pruebas de rendimiento y métricas de ML, informe final con guía de uso, artículo, póster y video|
|2.6|Infraestructura, Docker Compose y Staging|Ingeniería|Transversal|Sprints 2–7|Leonid Huamán (Infra) + Ricardo Porras (Dev)|Docker Compose unificado, Gateway Go y preparación Render|
|2.7|Suites de pruebas y aseguramiento|Ingeniería|Transversal|Sprints 1–8|Todo el equipo|Pruebas unitarias, de contrato, integración y smoke 14/14|

### VII.4. GESTIÓN ECONÓMICA Y PRESUPUESTO DEL PROYECTO

#### VII.4.1. Fundamentación Metodológica y Modelo Dual de Valoración

En concordancia con el Dominio de Desempeño de la Planificación del estándar PMBOK (7.a Edición) y el criterio de acreditación ICACIT AG-I12 (Gestión de Proyectos), la formulación económica de un proyecto de ingeniería de software requiere estructurar de manera diferenciada los costos directos de actividades, la Línea Base de Costos (Cost Baseline) y las reservas para contingencias e imprevistos.

Debido al contexto académico de la asignatura Taller de Proyectos de Ingeniería de Sistemas e Informática, el proyecto se ejecuta bajo una restricción financiera de desembolso real en efectivo de S/ 0.00, mediante el aprovechamiento de recursos informáticos personales, infraestructura de laboratorio universitario y componentes de software de código abierto. Para certificar la viabilidad económica ante una eventual transferencia industrial, se implementa un **Modelo Dual de Presupuesto**:

1. **Costo Financiero Real Desembolsado:** S/ 0.00 (gasto efectivo de caja ejecutado por los integrantes).
2. **Valor Comercial Referencial de Ingeniería:** S/ 24,872.40 (valoración técnica del trabajo profesional de ingeniería, recursos lógicos y físicos utilizados, y reservas metodológicas PMBOK).

#### VII.4.2. Desglose del Esfuerzo Directo de Ingeniería (Horas-Hombre)

La estimación de la mano de obra directa se calcula formalmente a partir de la dedicación horaria de los 4 integrantes del equipo a lo largo del cronograma de ocho Sprints (seis de 14 días y dos de una semana, por el cierre del periodo lectivo el 30/11/2026):

![](../informe-corregido/evidencias/p043-img014.png)

$$\text{Horas Totales} = 4\text{ ingenieros} \times 10\text{ horas/semana} \times 16\text{ semanas} = 640\text{ horas-hombre}$$

Considerando una tarifa horaria de mercado referencial en el medio local de S/ 30.00 / h para profesionales junior de ingeniería de sistemas, el esfuerzo profesional se distribuye por rol de la siguiente manera:

Tabla 19. Estimación de la mano de obra directa por rol

|Código EDT|Rol de ingeniería / Responsable|Integrante|Dedicación (h)|Tarifa horaria (S/)|Subtotal comercial (S/)|
|---|---|---|---|---|---|
|1.1, 1.2, 2.1|Product Owner (PO), pruebas y gobernanza|Jhonny Cristhian Quintana Carhuaricra|160|S/ 30.00|S/ 4,800.00|
|1.3, 1.4, 2.4|Scrum Master (SM), ML Lead y datos|Gina Diana Barrera Peña|160|S/ 30.00|S/ 4,800.00|
|2.2, 2.4, 2.6|Lead Backend & MLOps Engineer (contratos)|Ricardo Porras Veli|160|S/ 30.00|S/ 4,800.00|
|2.3, 2.6, 2.7|Infrastructure & DevOps Engineer (Docker)|Leonid Kisley Orlando Huamán Collazos|160|S/ 30.00|S/ 4,800.00|
|**TOTAL**|**Costo Directo de Mano de Obra (Trabajo)**|**4 Ingenieros**|**640 h**|**S/ 30.00**|**S/ 19,200.00**|

#### VII.4.3. Valoración de Licencias de Software, Cloud y Equipamiento

Para preservar el principio de costo de desembolso real nulo (S/ 0.00), se seleccionaron herramientas tecnológicas libres de costo de adquisición, valorando su aporte a precio de mercado:

Tabla 20. Costos del componente tecnológico: desembolso real y valor comercial referencial

|Componente tecnológico|Categoría de licencia / Modelo|Costo financiero real (S/)|Valor comercial referencial (S/)|Justificación técnica y operativa|
|---|---|---|---|---|
|Docker Engine & Docker Compose|Open Source (Apache 2.0)|S/ 0.00|S/ 350.00|Orquestación de microservicios en contenedores y aislamiento de red local.|
|Prometheus & Grafana|Open Source (Apache 2.0)|S/ 0.00|S/ 250.00|Recolección de telemetría cada 15 s, reglas de alertas y tableros en tiempo real.|
|Python 3.12, FastAPI & scikit-learn|Open Source (MIT / BSD)|S/ 0.00|S/ 200.00|Framework de microservicios REST livianos y pipeline de Random Forest.|
|Spring Boot 3.3 / Go 1.22|Open Source (Apache 2.0 / BSD)|S/ 0.00|S/ 200.00|API Gateway corporativo en Java y alternativa ultra-liviana en Go.|
|PostgreSQL / Supabase (Free Tier)|Open Source / Free Tier Cloud|S/ 0.00|S/ 300.00|Persistencia relacional y autenticación de 100,000 registros de telemetría sintética.|
|Equipos de cómputo (4 laptops)|Hardware propio (depreciación)|S/ 0.00|S/ 800.00|Infraestructura física de desarrollo, entrenamiento y ejecución (4 × S/ 200.00).|
|**TOTAL RECURSOS**|**Recursos lógicos y físicos**|**S/ 0.00**|**S/ 2,100.00**|**Subvencionado por software libre y equipamiento propio del equipo.**|

#### VII.4.4. Estructura Completa del Presupuesto: Línea Base y Reservas (PMBOK 7)

Conforme a las directrices del PMBOK (7.a Edición), la estructura presupuestal se calcula en niveles acumulativos:

1. **Costo Directo de Actividades ($CD$):** suma del esfuerzo directo de ingeniería y los recursos informáticos valorados:
   $$CD = \text{Mano de obra} + \text{Recursos tecnológicos} = \text{S/ } 19,200.00 + \text{S/ } 2,100.00 = \text{S/ } 21,300.00$$
2. **Reserva de Contingencia ($RC$):** asignada para responder ante los riesgos identificados en el Registro de Riesgos (§VII.2.5). Se calcula como la suma exacta de sus Valores Monetarios Esperados ($VME$):
   $$RC = \sum VME = \text{S/ } 720.00 + \text{S/ } 450.00 + \text{S/ } 480.00 + \text{S/ } 450.00 + \text{S/ } 288.00 = \text{S/ } 2,388.00$$
   *(Esta reserva representa el 11.21 % del Costo Directo, respaldada analíticamente en riesgos técnicos específicos).*
3. **Línea Base de Costos ($LBC$):** parámetro oficial para la gestión del valor ganado (EVM) y el control financiero del proyecto:
   $$LBC = CD + RC = \text{S/ } 21,300.00 + \text{S/ } 2,388.00 = \text{S/ } 23,688.00$$
4. **Reserva de Gestión ($RG$):** previsión destinada a cubrir contingencias no identificadas (*unknown-unknowns*), administrada a nivel de gobernanza por el Product Owner y el asesor académico. Se cuantifica en el 5 % de la Línea Base de Costos:
   $$RG = 0.05 \times LBC = 0.05 \times \text{S/ } 23,688.00 = \text{S/ } 1,184.40$$
5. **Presupuesto Total del Proyecto ($PT$):**
   $$PT = LBC + RG = \text{S/ } 23,688.00 + \text{S/ } 1,184.40 = \text{S/ } 24,872.40$$

#### VII.4.5. Matriz Consolidada de Cálculo Presupuestal


Tabla 21. Matriz consolidada de cálculo presupuestal

|Nivel presupuestal|Componente|Base de estimación / Fórmula|Valor comercial referencial (S/)|Desembolso financiero real (S/)|
|---|---|---|---|---|
|Nivel 1|Mano de obra directa (Ingeniería)|640 horas-hombre × S/ 30.00 / h|S/ 19,200.00|S/ 0.00|
|Nivel 1|Recursos lógicos y hardware valorado|6 partidas de software libre, cloud y equipos|S/ 2,100.00|S/ 0.00|
|**Subtotal**|**Costo Directo de Actividades (CD)**|**Mano de obra + Recursos**|**S/ 21,300.00**|**S/ 0.00**|
|Nivel 2|Reserva de Contingencia (RC)|Suma VME de riesgos R1 a R5 (11.21 % de CD)|S/ 2,388.00|S/ 0.00|
|**Línea Base**|**LÍNEA BASE DE COSTOS (LBC)**|**CD + Reserva de Contingencia**|**S/ 23,688.00**|**S/ 0.00**|
|Nivel 3|Reserva de Gestión (RG)|5.0 % de la Línea Base de Costos (LBC)|S/ 1,184.40|S/ 0.00|
|**Presupuesto**|**PRESUPUESTO TOTAL DEL PROYECTO**|**LBC + Reserva de Gestión**|**S/ 24,872.40**|**S/ 0.00**|

#### VII.4.6. Justificación Técnica para Sustentación e Inspección ICACIT (AG-I12)

Si el jurado evaluador o el comité de acreditación consulta acerca de la consistencia entre el presupuesto formulado y el gasto real de S/ 0.00, se sustenta la siguiente argumentación técnica:

> «El proyecto Green AI reporta un desembolso financiero real de caja de S/ 0.00 en virtud del aprovechamiento de licencias open source, plataformas cloud en capa gratuita y hardware personal de los estudiantes. No obstante, en estricto cumplimiento del estándar PMBOK (7.a Edición) y el atributo de egreso ICACIT AG-I12 (Gestión de Proyectos), se estableció una Línea Base de Costos de S/ 23,688.00 y un Presupuesto Total de S/ 24,872.40. Esta modelación demuestra la capacidad del equipo de ingeniería para costear mano de obra calificada (640 h-h), estructurar reservas de contingencia (S/ 2,388.00) sustentadas matemáticamente en el Valor Monetario Esperado de los riesgos y formalizar reservas de gestión (5 %), certificando la madurez metodológica requerida en entornos profesionales.»

#### VII.4.7. Plan de Comunicaciones

Tabla 22. Plan de comunicaciones del proyecto

|Evento / Ceremonia|Canal / Herramienta|Frecuencia|Participantes|Registro auditable|
|---|---|---|---|---|
|Sincronización diaria (Daily Scrum)|Grupo de WhatsApp y Trello|3 veces por semana (lun, mié, vie)|Equipo técnico de desarrollo|Tarjetas en Trello con las 3 preguntas estándar y bloqueos.|
|Gestión del Product Backlog|Trello (Workspace oficial UC)|Continua|Equipo técnico y Product Owner|Tarjetas organizadas en las 11 listas normadas y burndown.|
|Revisión de Sprint (Sprint Review)|Google Meet|Al cierre de cada sprint (cada 14 días en los Sprints 1 a 6; cada semana en los Sprints 7 y 8)|Equipo técnico y asesor académico|Demostración funcional del incremento y acta de feedback.|
|Retrospectiva de Sprint|Google Meet / Trello|Al cierre de cada PMV (cada 3-4 sprints) y de cada sprint del PMV3 (7 y 8)|Equipo técnico completo|Matriz de compromisos y lecciones aprendidas PDCA.|
|Seguimiento técnico y de código|GitHub Monorepo|Continua|Desarrolladores y revisores|Pull Requests, revisiones de diff y bitácora de commits.|
|Pruebas con usuarios finales y acta de reunión (PMV3)|Google Meet o reunión presencial|Una vez en el Sprint 8 (24–26/11, planificada)|Usuarios finales, equipo técnico y asesor académico|Acta de reunión con asistentes, retroalimentación recibida y acuerdos (indicador 9).|
|Monitoreo operativo y métricas|Prometheus y Grafana|En tiempo real|Equipo de operaciones y PO|Métricas de CPU, memoria y alertas de disponibilidad.|

### VII.5. CRONOGRAMA DE ACTIVIDADES Y DIAGRAMA DE GANTT

#### VII.5.1. Cronograma y Diagrama de Gantt Planificado

![Figura VII.5.1. Cronograma y diagrama de Gantt planificado (fechas ajustadas al 30/11/2026)](../informe-corregido/evidencias/gantt-planificado-2026-11.png)

Figura VII.5.1. Cronograma planificado de actividades y diagrama de Gantt de referencia.

#### VII.5.2. Cronograma y Diagrama de Gantt Ejecutado

![Figura VII.5.2. Cronograma y diagrama de Gantt ejecutado (corte 11/11/2026)](../informe-corregido/evidencias/gantt-ejecutado-2026-11.png)

Figura VII.5.2. Cronograma de ejecución real y avance temporal por sprints con corte al 11/11/2026; las actividades posteriores a esa fecha se muestran como planificadas, no como realizadas.

#### VII.5.3. Fundamentación de la Gestión Temporal y Control de Línea Base

La planificación temporal del proyecto se estructuró originalmente sobre el ciclo académico organizado en 8 Sprints, divididos en tres fases o Productos Mínimos Viables (PMVs). Los Sprints 1 a 6 son de 14 días; dado que el periodo lectivo concluye el 30/11/2026, los Sprints 7 y 8 se reducen a una semana cada uno (adaptación o *tailoring* del calendario), de modo que ninguna fecha planificada excede dicho cierre:

- **PMV1 — Viabilidad Técnica y Pipeline de Observabilidad (Sprints 1 a 3 | Semanas 1 a 6):** recolección continua de telemetría de CPU simulada cada 15 segundos mediante Prometheus, desarrollo del pipeline ETL de limpieza e interpolación, y evaluación del modelo baseline de referencia.
- **PMV2 — Solución Predictiva y Motor de Recomendaciones (Sprints 4 a 6 | Semanas 7 a 12):** entrenamiento y validación del modelo Random Forest a 15 minutos, integración del Policy Engine desacoplado en modo Recommendation-Only (`executionAllowed=false`), exposición de endpoints REST en FastAPI y visualización de telemetría en tiempo real.
- **PMV3 — Procesos de software, calidad y entregables finales (Sprints 7 y 8 | Semanas 13 y 14, 17/11/2026 – 30/11/2026):** el PMV3 reúne los procesos de ingeniería del curso y los entregables de la Unidad IV. Tareas del Sprint 7 (17/11–23/11): 7.1 ingeniería inversa, fases 1–4 (descubrimiento tecnológico y funcional, detección arquitectónica, dependencias) (R); 7.2 proceso de desarrollo (flujo Git `test`→`main`, *pull request* con revisión) y de CI/CD (GitHub Actions + Render) documentados (L/R); 7.3 ola 2 del plan FURPS+/OWASP (`docs/calidad/02_plan_furps.md`, `05_plan_owasp.md`) (G); 7.4 pruebas de rendimiento y métricas de ML (indicador 10) (G/L); 7.5 gestión en Trello (`PMVn-HUxx`, dailies, DoD) y preparación de las pruebas con usuarios finales (J); 7.6 borrador del informe final y del reporte de cumplimiento ICACIT (J); 7.7 Sprint Review y Retrospectiva del Sprint 7 (todo el equipo). Tareas del Sprint 8 (24/11–30/11): 8.1 ingeniería inversa, fases 5–7 y reporte final (R/L); 8.2 ola 3 y re-medición FURPS+/OWASP (G); 8.3 pruebas con usuarios finales, retroalimentación y acta de reunión (indicador 9) (J); 8.4 informe final con la estructura del docente, guía de uso, reporte ICACIT y métricas del proceso (cumplimiento de DoD, HU por sprint, hallazgos cerrados) (J/R); 8.5 artículo científico en inglés y validación de trazabilidad artículo↔informe (G); 8.6 póster científico y video con episodios y 7 operaciones demostradas (todo el equipo); 8.7 cierre del PMV3: Sprint Review, Retrospectiva y Sustentación el 30/11 (todo el equipo). Los **productos finales del PMV3** son el informe final con guía de uso, el artículo, el póster y el video. El control de acceso por roles (VIEWER) y los reportes JSON/CSV se implementaron en el Sprint 6 (PMV2) y la exportación PDF en el Sprint 7 (§VIII.2.3); la huella de carbono CO2e (HU-10) y la ampliación del experimento comparativo (HU-16) quedan como trabajo futuro.

##### Análisis de la línea base frente a la ejecución real

El calendario académico del curso avanzó con **una semana de anticipación** respecto a la línea base temporal formulada al inicio del semestre. En consecuencia, al momento de la entrega del informe de Unidad III (Semana 11 lectiva, corte al 05/11/2026), el equipo de ingeniería se encuentra ejecutando activamente el **Sprint 6 (03/11/2026 – 14/11/2026, semanas 11–12)**:

Tabla 23. Línea base frente a la ejecución real por Sprint

|Sprint / Fase|Compromiso planificado|Estado real de ejecución (Noviembre 2026)|
|---|---|---|
|Sprint 1 a 3 (Semanas 1–6)|Cierre del PMV1: infraestructura y observabilidad|**100 % completado.** Simulador, Prometheus, Monitoring (112 tests pasados), Gateway y Frontend con sesión de Supabase verificados.|
|Sprint 4 (Semanas 7–8)|Inicio de PMV2: pipeline de datos y EDA de ML|**Completado.** Ingesta en Data Processing, limpieza de valores nulos y exploración de series temporales.|
|Sprint 5 (Semanas 9–10)|Selección de modelo predictivo y Policy Engine|**Completado.** Selección de Random Forest a 15 min (MAE 3.22 y RMSE 4.59 pp en validación; MAE 3.85 en test; 100 tests pasados en Prediction) y recomendaciones desacopladas.|
|Sprint 6 (Semanas 11–12)|Alertas, tablero de eficiencia y empaquetado|**En ejecución.** Alertas Prometheus configuradas (promtool validado), cálculo de kWh con modelo P(u), imagen liviana de Prediction (510 MB) y preparación de staging en Render.|
|Sprint 7 (17/11–23/11, semana 13)|Ingeniería inversa (fases 1–4), procesos de desarrollo y CI/CD, calidad (ola 2), pruebas de rendimiento y de ML, y preparación de pruebas con usuarios|**Planificado.** Tareas 7.1 a 7.7 descritas arriba. El rol VIEWER (RBAC en Gateway) y el reporte JSON/CSV (`/api/processing/v1/reports/historical-summary`, 121 tests pasados) ya se completaron en el Sprint 6.|
|Sprint 8 (24/11–30/11, semana 14)|Ingeniería inversa (fases 5–7), calidad (ola 3), pruebas con usuarios, informe final, artículo, póster, video y cierre|**Planificado.** Tareas 8.1 a 8.7 descritas arriba, con Sprint Review, Retrospectiva y sustentación el 30/11.|

#### VII.5.4. Cronograma planificado

![Figura VII.5.3. Fundamentación y fecha de corte oficial del proyecto](../informe-corregido/evidencias/cronograma-pmv-2026-11.png)

Figura VII.5.3. Fundamentación metodológica y fechas de corte oficial del proyecto.

#### VII.5.5. Trazabilidad de Hitos de Cierre y Criterios de Transición entre PMVs

La transición entre fases responde a compuertas de decisión (*Decision Gates*) sustentadas en criterios de calidad verificables:

Tabla 24. Hitos de cierre y criterios de transición entre PMVs

|Hito / PMV|Período|Entregables verificados / En desarrollo|Criterio de cierre y decisión técnica|Estado real de verificación|
|---|---|---|---|---|
|PMV1 (Hito H2)|25/08/2026 – 03/10/2026|Simulador de telemetría, Prometheus, servicio de monitoreo en Java (112 tests), API Gateway y frontend estático.|Telemetría continua cada 15 segundos sin pérdidas críticas y persistencia relacional verificada. Decisión: **Aprobado (GO a PMV2)**.|Completado y cerrado.|
|PMV2 (Hito H5)|06/10/2026 – 14/11/2026|Modelo predictivo Random Forest a 15 min (MAE 3.22 pp, RMSE 4.59 pp en validación; MAE 3.85 pp en test), API REST en FastAPI (100 tests), Policy Engine desacoplado (`executionAllowed=false`), alertas de observabilidad y cálculo de energía modelada.|Superación de baselines clásicos (30 % de reducción de error sobre persistencia), tiempo de inferencia compatible con el ciclo de 15 s y ausencia de ejecuciones autónomas destructivas. Decisión: **En proceso de validación final**.|En ejecución activa (Sprint 6).|
|PMV3 (Hito H7)|17/11/2026 – 30/11/2026|Ingeniería inversa del sistema (7 fases), reportes FURPS+/OWASP (olas 2 y 3, re-medición), reporte ICACIT, acta de pruebas con usuarios finales, resultados de pruebas de rendimiento y métricas de ML, proceso de desarrollo y CI/CD documentados, informe final con guía de uso y manual de instalación, artículo en inglés con trazabilidad, póster y video con 7 operaciones.|Entregables completos y coherentes entre sí (informe, artículo y video), con evidencia verificable (PR revisados, CI en verde, DoD por tarjeta, hallazgos re-medidos, acta de reunión, métricas con su fuente). Decisión: **Proyectado para sustentación**.|Planificado para Sprints 7 y 8.|

### VII.6. RESULTADOS DE LA GESTIÓN DEL PROYECTO Y CONTROL DEL TABLERO TRELLO

#### VII.6.1. Reestructuración, Saneamiento y Flujo Unificado bajo Lista de Cotejo S10

En atención directa a las observaciones de la auditoría docente de la Semana 10, el equipo ejecutó un proceso integral de depuración, saneamiento y reorganización del tablero ágil, trasladándolo formalmente al **espacio oficial asignado (workspace UC)** y adecuando su estructura a las **11 listas normadas por la lista de cotejo S10**:

1. **Product Backlog:** contiene las Historias de Usuario priorizadas de todo el proyecto (HU-01 a HU-20), catalogadas por épicas y asociadas a sus respectivos PMV.
2. **Sprint Backlog:** alberga las historias y tareas técnicas comprometidas para el sprint en curso.
3. **Refinamiento de expertos:** reservada para la revisión técnica de requerimientos y retroalimentación de especialistas.
4. **To Do:** actividades planificadas pendientes de iniciar dentro del sprint activo.
5. **In Progress:** componentes de software en codificación activa por los ingenieros asignados (con límite de trabajo en proceso - WIP).
6. **QA-Testing:** Historias de Usuario que han concluido la codificación y se encuentran bajo pruebas unitarias, verificación de criterios BDD (Given-When-Then) y pruebas de contrato.
7. **Done:** tarjetas 100 % finalizadas que cumplen estrictamente con la *Definition of Done* (DoD), con enlaces directos a commits del monorepo y reportes de pruebas automatizadas.
8. **Roles de Scrum:** tarjetas informativas que detallan las funciones, responsabilidades y datos de contacto de cada integrante del equipo (PO, SM, Desarrolladores y apoyo técnico).
9. **Daily Scrum:** tarjetas de registro auditable de las sincronizaciones tri-semanales del equipo.
10. **Sprint Review:** actas formales de demostración del incremento y retroalimentación del asesor al cierre de cada sprint.
11. **Sprint Retrospective:** documentación de lecciones aprendidas y planes de acción bajo el ciclo PDCA al cierre de cada fase.

Todas las tarjetas del tablero se estandarizaron incorporando: fechas límites de vencimiento, checklists interactivos con criterios de aceptación Given-When-Then y DoD, miembros responsables asignados, etiquetas codificadas por fase (`PMV1`, `PMV2`, `PMV3`) y por dominio técnico (`Backend`, `Frontend`, `Machine-Learning`, `Infraestructura`, `QA`), descripciones técnicas detalladas y registro de comentarios para auditoría de avances.

![Tablero de Trello del proyecto con las listas del flujo Scrum/Kanban (fotograma del video de la Unidad III grabado el 10/11/2026, episodio 6)](../informe-corregido/evidencias-nube/captura-C201-trello-tablero.png)

Figura VII.6.1. Tablero oficial de Trello con las listas del flujo de trabajo (vista parcial; el tablero completo tiene 11 listas).

![Tarjeta HU-03 abierta con miembros, etiquetas, vencimiento cumplido, descripción y comentarios (fotograma del video de la Unidad III grabado el 10/11/2026, episodio 6)](../informe-corregido/evidencias-nube/captura-C202-trello-hu03.png)

Figura VII.6.2. Detalle de tarjeta de Historia de Usuario en Trello con criterios BDD, checklist, etiquetas y comentarios de seguimiento.

![Figura VII.6.1. Tablero Kanban en trello en el Workspace UC](../informe-corregido/evidencias/p051-img019.png)

Figura VII.6.3. Registro histórico del tablero de trabajo Kanban en Trello.

#### VII.6.2. Estado de Avance Cuantitativo y Trazabilidad de Historias de Usuario

Al corte de auditoría registrado en el tablero previo con fecha 29 de octubre de 2026 (Semana 10 / Sprint 5), se reportó un avance de 22 de 41 actividades técnicas de ingeniería completadas (53.6 % de avance global referencial). Con la migración y estandarización al workspace oficial UC, el estado de avance se consolida en función de las Historias de Usuario y los compromisos de cada PMV:

- **PMV1 (Sprints 1 a 3 | 100 % Ejecutado):** el 100 % de las historias asociadas a la observabilidad y persistencia de telemetría (HU-01 [Visualización de telemetría multirrecurso], HU-02 [Persistencia de métricas] y HU-15 [Autenticación y sesiones]) se encuentran en la columna **Done**, con sus criterios Given-When-Then validados y suites automatizadas superadas (Monitoring: 112 pruebas, Gateway Java: 12 pruebas, Gateway Go: 30 pruebas, cifra de un corte anterior).
- **PMV2 (Sprints 4 a 6 | En ejecución avanzada):** las historias HU-03 (Predicción de demanda de CPU con Random Forest), HU-04 (Comparación empírica frente a baselines), HU-06 (Generación de recomendaciones desacopladas), HU-07 (en esa fecha, solo el modo Recommendation-Only con `executionAllowed=false`; la decisión persistente llegó en el Sprint 7 y sigue parcial), HU-08 (Guardrails de SLA en Policy Engine) y HU-11 (Métricas de consumo energético modelado P(u)) cuentan con implementación y pruebas unitarias completas (Prediction: 100 pruebas, Data Processing: 121 pruebas). Se encuentran en transición entre **QA-Testing** e **In Progress** las actividades de visualización avanzada en frontend y afianzamiento de alertas en Grafana.
- **PMV3 (Sprints 7 y 8):** al corte del 29/10/2026 estaba planificado. Su estado al 25/11/2026, con la exportación PDF y la decisión humana implementadas en el Sprint 7 y los pendientes abiertos, se reporta en §VIII.2.3 y §VIII.6.

![](../informe-corregido/evidencias/p052-img020.png)

![](../informe-corregido/evidencias/p053-img021.png)

Figura VII.6.4. Trazabilidad de avance cuantitativo y estado de tarjetas de Historias de Usuario.

#### VII.6.3. Trazabilidad de Ceremonias y Registro Auditable de Calidad

Para documentar la disciplina metodológica exigida por el marco de trabajo y las auditorías de calidad ICACIT, el tablero en workspace UC incorpora tarjetas específicas para el registro auditable de las ceremonias ágiles:

1. **Sincronizaciones periódicas (Daily Scrum):** documentadas en la lista *Daily Scrum* mediante tarjetas en las que cada integrante debe registrar sus respuestas a las preguntas normadas: a) ¿Qué avancé desde la última sesión?, b) ¿Qué realizaré hoy? y c) ¿Qué impedimentos o bloqueos técnicos existen? Al 12/11/2026 el tablero conserva una tarjeta de Daily (09/11) con el registro de la Scrum Master; el registro individual de los cuatro integrantes se exige desde el Sprint 7.
2. **Revisión del Incremento (Sprint Review):** registradas en la lista *Sprint Review* con actas de demostración funcional presentadas ante el asesor académico (Ing. Jorge Guevara), incorporando los compromisos y retroalimentaciones recibidas.
3. **Retrospectiva del Equipo (Sprint Retrospective):** documentadas en la lista *Sprint Retrospective* mediante análisis PDCA, evaluando lo que funcionó bien, oportunidades de optimización y compromisos concretos para los sprints sucesivos.

![Tarjeta Daily Scrum — 2026-11-09 en la lista 9. DAILY SCRUM: descripción con las tres preguntas y comentario de la Scrum Master del 09/11/2026 a las 10:48](../informe-corregido/evidencias-nube/captura-C203-trello-daily.png)

Figura VII.6.5. Tarjeta del Daily Scrum del 09/11/2026 con la estructura de tres preguntas; solo registró su comentario la Scrum Master (no se agregaron comentarios con fecha atrasada).

![Tarjeta Sprint Review — Sprint 3 (cierre del PMV1) con miembro, etiquetas PMV1 y Documentación, acta de la sesión y comentario de aceptación del Product Owner](../informe-corregido/evidencias-nube/captura-C204-trello-review-s3.png)

Figura VII.6.6. Tarjeta de Sprint Review del Sprint 3 (cierre del PMV1) con el acta y la aceptación formal del Product Owner.

![](../informe-corregido/evidencias/p054-img022.png)

![](../informe-corregido/evidencias/p054-img023.png)

![Figura VII.6.3. Trazabilidad de Ceremonias y Registro Auditable de Calidad](../informe-corregido/evidencias/p054-img024.png)

Figura VII.6.7. Registro de evidencias y ceremonias ágiles en el tablero Trello.

#### VII.6.4. Evidencias de la gestión del proceso en Trello (PMV3)

En el PMV3 la gestión del proceso se evidencia con la convención `PMVn-HUxx` en el título de cada tarjeta y con el checklist de la *Definition of Done* (§VII.3) completo antes de mover una tarjeta a *Done*. Las Figuras VII.6.8 y VII.6.9 muestran el tablero y una tarjeta terminada; el checklist de la DoD no aparece en la vista capturada.

![Tablero de Trello, listas 1 a 6, con tarjetas tituladas PMVn-HU-xx](../informe-corregido/evidencias-nube/captura-C312-trello-tablero-1.png)

![Tablero de Trello, listas 6 a 11, con Done, roles de Scrum, Daily, Sprint Review y Retrospectiva](../informe-corregido/evidencias-nube/captura-C312-trello-tablero-2.png)

Figura VII.6.8. Tablero de Trello (dos vistas) con tarjetas tituladas PMVn-HU-xx y distribuidas por estado.

![Tarjeta PMV2-HU-04 en Done con miembro, etiquetas, vencimiento cumplido y comentarios de verificación de dos integrantes](../informe-corregido/evidencias-nube/captura-C313-trello-pmv2-hu04.png)

Figura VII.6.9. Tarjeta PMV2-HU-04 en Done con responsable, vencimiento cumplido y comentarios de verificación (el checklist de la DoD no aparece en esta vista).

### VII.7. Gestión de Cambios Técnicos (Noviembre de 2026)

Conforme a las directrices del PMBOK sobre el Control Integrado de Cambios, todo ajuste sobre la arquitectura, la infraestructura o el alcance del proyecto se gestiona mediante acciones preventivas o correctivas documentadas en un registro formal de cambios (Change Log). Durante el mes de noviembre de 2026, el equipo de ingeniería implementó una reestructuración técnica orientada a subsanar observaciones docentes, optimizar el uso de recursos computacionales y consolidar la reproducibilidad experimental:

Tabla 25. Registro de control de cambios técnicos

|ID|Fecha|Cambio técnico implementado|Tipo de acción|Motivo técnico / Justificación|Impacto en el sistema y evidencia en el repositorio|
|---|---|---|---|---|---|
|CHG-01|Octubre 2026|Integración del motor de recomendaciones dentro del servicio Prediction|Acción correctiva|Reducir la complejidad operacional y evitar el despliegue de un microservicio independiente adicional para toma de decisiones.|Se conserva íntegro el contrato de API `/api/recommendations/v1/*`; simplificación del despliegue en un único contenedor Python.|
|CHG-02|06/11/2026|Migración integral a monorepo unificado con un solo Git y ramas `main` (prod) y `test` (dev)|Acción correctiva y preventiva|Existencia de múltiples repositorios Git anidados y desincronizados que dificultaban la trazabilidad y las pruebas integradas.|Eliminación de gitlinks huérfanos; adopción de ramas estándar; decisiones arquitecturales D-01 a D-04 documentadas en `docs/DECISIONES.md`.|
|CHG-03|06/11/2026|Implementación de perfil SQLite para desarrollo local desacoplado|Acción preventiva|Eliminar la dependencia estricta de conectividad a bases de datos cloud Supabase durante la ejecución de pruebas unitarias y desarrollo local.|Data Processing ejecuta 114 pruebas de contrato común entre SQLite y PostgreSQL/PostgREST; decisión D-05; soporte para 100,000 registros sintéticos.|
|CHG-04|06/11/2026|Desarrollo de API Gateway alternativo en Go|Acción de optimización preventiva|El Gateway original en Spring Boot consumía ~283 MiB de RAM en reposo (imagen de 520 MB), comprometiendo el límite de planes gratuitos en la nube (< 512 MiB).|El Gateway en Go reduce el consumo a ~10-16 MiB de RAM (imagen de 16 MB); 30 pruebas unitarias registradas en la ficha del cambio (32 al 15/11/2026) y 0 diferencias en diff-testing (39 casos verificados; D-06).|
|CHG-05|06/11/2026|Honestidad experimental: corrección de métricas de ML (Random Forest como modelo oficial)|Acción correctiva (observación docente)|El informe previo reportaba cifras sin respaldo experimental reproducible (XGBoost con RMSE 7.1 %, 45 ms, etc.).|Adopción transparente del pipeline de Random Forest a 15 min: MAE de 3.22 y RMSE de 4.59 pp en validación, MAE de 3.85 en test; explicitación de telemetría simulada.|
|CHG-06|07/11/2026|Optimización multi-etapa de la imagen Docker de Prediction Service|Acción de optimización técnica|La imagen Docker original pesaba 2.85 GB debido a herramientas de notebook y librerías de entrenamiento no requeridas en inferencia en vivo.|Reducción del tamaño de la imagen a 510 MB y memoria en reposo a ~122 MiB mediante compilación multi-etapa; 100 pruebas pasadas y verificación en smoke.|
|CHG-07|06/11/2026|Adaptación de formato de reportes históricos a JSON/CSV estructurado vía API|Acción correctiva|La generación de documentos PDF en el backend introducía dependencias pesadas y riesgo de fallos de memoria en contenedores pequeños.|Implementación del endpoint `GET /api/processing/v1/reports/historical-summary` con exportación JSON/CSV (121 pruebas pasadas en Data Processing) y Markdown.|
|CHG-08|Noviembre 2026|Preparación de entorno de Staging en Render desde la rama `test`|Acción preventiva (observación docente)|La Guía de laboratorio 11 exige demostrar los servicios en un entorno cloud de calidad accesible mediante URLs públicas y no solo en localhost.|Configuración de servicios web para Gateway Go, Prediction y Data Processing; documentación en `docs/GUIA-DESPLIEGUE-RENDER.md` y decisión D-07.|
|CHG-09|11/11/2026|Reenfoque del PMV3 hacia procesos de software y documento final con guía de uso|Acción correctiva (alineación con el curso)|El curso es de procesos de software; los Sprints 7 y 8 (17/11–30/11) se redefinen para documentar y verificar los procesos y entregar el documento final.|Tareas 7.1–8.7 en §VII.5.3 (ampliadas el 11/11 para cubrir los entregables de la Unidad IV) y Gantt actualizados; RBAC VIEWER y reportes JSON/CSV se mantienen como hechos del Sprint 6; PDF, CO2e (HU-10) y ampliación del experimento (HU-16) pasan a trabajo futuro (el PDF se implementó después, en el Sprint 7).|

### VII.8. Gestión de cambios derivada del Congreso de Ingeniería (CHG-001-2026)

La participación del equipo en el VIII Congreso Internacional de Ingeniería y Arquitectura motivó una solicitud de cambio formal sobre la línea base del PMV3. La ponencia «Tecnología satelital y su impacto en ciudades inteligentes y sostenibilidad urbana» (Alejandro Manuel Martínez, Universidad de Buenos Aires) mostró que los datos meteorológicos y de observación terrestre derivados de satélites, combinados con inteligencia artificial, permiten anticipar fenómenos y que el reto es acercarlos al tiempo real. Aplicado a Green AI, el hallazgo revela una causa no modelada del consumo: el modelo energético $P(u)$ considera solo los servidores, con un PUE implícito de 1,0, mientras que la refrigeración depende de la temperatura exterior (la encuesta global del Uptime Institute reporta un PUE medio de 1,56 en 2024 [15]).

Tabla VII.8. Solicitud de cambio CHG-001-2026

| Campo | Contenido |
|---|---|
| Descripción | Incorporar la temperatura exterior horaria derivada de satélite (API de NASA POWER [16]) para estimar el PUE y la energía de refrigeración modelada, y evaluar la temperatura como variable exógena del modelo de demanda. |
| Historias nuevas | HU-17 (contexto climático y refrigeración estimada en el dashboard, con falla segura «no disponible») y HU-18 (comparación del modelo con y sin temperatura en validación cronológica, adoptada solo si reduce el MAE). |
| PMV | PMV3, Sprint 8 (ampliación del alcance); PMV1 y PMV2 no cambian. |
| Arquitectura hexagonal | Puerto de salida `ClimaExternoPort` en la capa de aplicación de Prediction; adaptadores `NasaPowerClimaAdapter` (HTTP con *timeout* y caché) y `ClimaSinteticoAdapter` (pruebas sin red). Campo opcional `climate` en OpenAPI, compatible hacia atrás. |
| Esfuerzo estimado | 26 horas-hombre. |
| Dictamen del CCB | Aprobado para el backlog del PMV3, priorizado después de F-01 y F-03; planificado y no implementado al 25/11/2026. |

# VIII. PRUEBAS, RESULTADOS Y DISCUSIÓN

### VIII.1. Prueba de Concepto (PoC) de Inteligencia Artificial

#### VIII.1.1. Naturaleza experimental y propósito de la PoC (Semanas 1–4 / Sprints 1–2)

La Prueba de Concepto (PoC) de Inteligencia Artificial se diseñó como un entorno experimental acotado para abordar la incertidumbre técnica asociada al requerimiento RF-09 e historia de usuario HU-03. El propósito central consistió en determinar empíricamente si las series temporales de telemetría de utilización de CPU, agregadas a ventanas de 5 minutos, contienen estructura y patrones estacionales suficientes para estimar la demanda a un horizonte de 15 minutos superando referencias heurísticas simples (persistencia y media móvil), manteniendo una latencia de inferencia compatible con la operación asistiva.

La PoC no contempló la ejecución de acciones autónomas ni modificaciones directas sobre la infraestructura de servidores, sino la resolución de la incertidumbre algorítmica sobre el conjunto de datos de desarrollo `dataset-sim-001`, generado sintéticamente a partir de modelos estadísticos de carga académica.

#### VIII.1.2. Formulación de la hipótesis técnica (H1)

La hipótesis técnica (H1) se formuló en los siguientes términos:

> Un modelo de aprendizaje automático supervisado basado en árboles de decisión (Random Forest o XGBoost) obtiene un error absoluto medio (MAE) inferior al del baseline de persistencia para un horizonte de predicción de 15 minutos sobre el conjunto de validación, manteniendo una latencia de inferencia en el percentil 95 (p95) inferior a 2 000 ms.

Los criterios de aceptación cuantitativos establecidos para validar H1 fueron:

1. Error absoluto medio (MAE) del modelo supervisado menor que el baseline de persistencia y menor que el baseline de media móvil sobre el split de validación.
2. Error cuadrático medio (RMSE) en intervalos de alta demanda y picos menor que el del baseline de persistencia.
3. Latencia de inferencia percentil 95 inferior a 2 000 ms.

Las métricas de error se expresan en puntos porcentuales (pp) de utilización de CPU (escala de 0 a 100), evitando la ambigüedad metodológica de calcular porcentajes relativos sobre variables acotadas. El cumplimiento de H1 demuestra viabilidad predictiva algorítmica sobre datos sintéticos, pero no constituye por sí mismo evidencia de ahorro de energía física ni garantía de cumplimiento futuro de acuerdos de nivel de servicio (SLA) en entornos de producción.

#### VIII.1.3. Protocolo experimental y resultados de alternativas

El protocolo experimental empleó el conjunto de datos sintético `dataset-sim-001` (864 registros simulados de un único nodo, `cluster-01/node-01`, a intervalos regulares de 5 minutos entre el 01/09/2026 00:00 y el 03/09/2026 23:55 UTC, almacenado en `software/prediction/data/raw/sample_dataset.json`; el propio archivo declara «origin=simulated. Not real observations»).

El vector de características para la inferencia incluyó: utilización actual de CPU ($t$), retardos temporales ($t-1$, $t-2$, $t-3$), estadísticos móviles sobre ventana deslizante (media, desviación estándar, mínimo y máximo), y componentes cíclicas temporales (hora, minuto y día codificados mediante funciones seno y coseno). Se aplicó una división cronológica estricta sin barajado (*no shuffle*): 70 % para entrenamiento, 15 % para validación ($n = 125$ muestras) y 15 % para prueba ($n = 129$ muestras). La ausencia de fuga de información hacia el futuro (*anti-leakage*) se validó mediante pruebas automatizadas unitarias (`tests/unit/test_anti_leakage.py`) con semilla determinista 42.

Se evaluaron cuatro alternativas algorítmicas bajo idénticas condiciones sobre el conjunto de validación para el horizonte de 15 minutos:

Tabla 26. Comparación de alternativas algorítmicas de predicción

| Alternativa | Tipo de modelo | MAE (pp CPU) | RMSE (pp CPU) | sMAPE (%) | MAE alta demanda (≥ percentil 75, n=32) | MAE en picos (n=13) | Latencia media (ms) |
|---|---|---|---|---|---|---|---|
| E1: Persistencia | Baseline trivial ($y_{t+15} = y_t$) | 4,61 | 6,39 | 11,16 | 5,43 | 8,99 | 0,04 |
| E2: Media móvil | Baseline estadístico (ventana 15 min) | 3,74 | 5,19 | 9,17 | 4,44 | 7,25 | 1,10 |
| **E3: Random Forest** | **Ensamble de árboles (Seleccionado)** | **3,22** | **4,59** | **7,85** | **3,58** | **6,12** | **9,46** |
| E4: XGBoost | Gradient boosting supervisado | 3,46 | 4,79 | 8,46 | 3,86 | 6,21 | 5,29 |

*Alta demanda: intervalos de validación con CPU igual o superior al percentil 75 (umbral de 52,09 % de CPU, n = 32). Picos: percentil 90 (n = 13).*

Sobre el conjunto de prueba independiente (*test set*, $n = 129$), el modelo seleccionado (**Random Forest Regressor**) alcanzó las siguientes métricas definitivas:

* **MAE en test:** 3,85 puntos porcentuales de CPU.
* **RMSE en test:** 5,45 puntos porcentuales de CPU.
* **sMAPE en test:** 7,67 %.
* **MAE en picos de test:** 8,45 puntos porcentuales de CPU.


**Contraste de H1 y corrección de modelo:**
El modelo **Random Forest Regressor** superó a la persistencia con una reducción del MAE del 30,15 % (3,22 pp frente a 4,61 pp) y superó a la media móvil en 13,90 % (3,22 pp frente a 3,74 pp). La latencia media de inferencia (9,46 ms en procesamiento por lote en el equipo de desarrollo, 15/11/2026; varía según el hardware) cumplió holgadamente con la restricción de 2 000 ms. Por consiguiente, se acepta la hipótesis H1.

Se rectifica formalmente que **XGBoost no fue el modelo ganador** para el horizonte de 15 minutos (obtuvo un MAE de 3,46 pp frente a 3,22 pp de Random Forest). La versión previa del informe citó a XGBoost como modelo final con un RMSE del 7,1 %, cifra que no corresponde a la ejecución determinista del pipeline. El modelo empaquetado y expuesto por el microservicio Prediction Service en el prototipo es Random Forest Regressor. Asimismo, se reitera que las métricas proceden de telemetría simulada y no de un clúster físico en producción.

#### VIII.1.4. Trazabilidad MLOps y comportamiento en alta demanda y picos

Para garantizar la reproducibilidad y auditabilidad técnica exigida por el atributo ICACIT AG-I11 (Uso de Herramientas Modernas), el entrenamiento y registro de métricas se integró con MLflow Tracking, siguiendo el concepto de trazabilidad de MLOps [13]. El experimento se registró bajo el identificador formal `computational-demand-prediction`, con el run `random_forest_15m` reportando el MAE de test de 3,85 pp, complementado con el manifiesto `software/prediction/results/manifest.json` que fija el hash SHA-256 del código, datos y parámetros de configuración.

![Interfaz gráfica de MLflow Tracking UI con el experimento 'computational-demand-prediction' y el run 'random_forest_15m'](../informe-corregido/evidencias-nube/captura-C303-mlflow-run.png)

Figura VIII.1. Registro y trazabilidad del experimento de entrenamiento de Machine Learning en MLflow Tracking UI.

![Consola de Windows (15/11/2026): run_pipeline.py con semilla 42 y tablas de validación (n=125) y test (n=129) de persistencia, media móvil, Random Forest y XGBoost](../informe-corregido/evidencias-nube/captura-M01-metricas-modelos.png)
*Figura VIII.1.a. Reejecución del pipeline de entrenamiento (`scripts/run_pipeline.py`, semilla 42): métricas de la Tabla 26 y del conjunto de prueba (herramienta: Python, scikit-learn y XGBoost).*

En los intervalos de alta demanda, definidos como los iguales o superiores al percentil 75 de la CPU observada en validación (52,09 %, n = 32), el MAE de Random Forest fue 3,58 pp. En los picos (percentil 90, n = 13) subió a 6,12 pp en validación y a 8,45 pp en prueba, es decir, cerca del doble del error global en validación (3,22 pp) y más del doble en prueba (3,85 pp). Esta es la principal limitación del modelo. El umbral de alta demanda es relativo a la distribución del dataset y no equivale a una sobrecarga superior al 80 % de CPU. Al ser una regresión continua se usan MAE y RMSE; no se reporta F1 porque no se implementó una tarea de clasificación de eventos.

#### VIII.1.5. Dictamen oficial de gobierno de la PoC: GO CON CONDICIONES

A partir de los resultados obtenidos, el comité técnico emitió un dictamen formal de **GO CON CONDICIONES** (Viabilidad técnica predictiva aprobada sujeta a cinco condiciones de ingeniería para el PMV3):

1. **[C1] Validación con trazas reales o abiertas:** Evaluar el pipeline sobre trazas abiertas de producción (como el repositorio Bitbrains utilizado en la literatura indexada) o telemetría real del campus para contrastar la generalización del modelo fuera del entorno sintético.
2. **[C2] Mitigación del error en picos:** Implementar mecanismos de calibración o modelos especializados para mitigar el incremento del error durante eventos de alta exigencia académica (matrícula y exámenes).
3. **[C3] Respaldo de contingencia (Fallback):** Mantener el baseline de persistencia y media móvil como mecanismos de respaldo en el microservicio ante demoras o fallos en la inferencia del modelo.
4. **[C4] Formalización del modelo proxy de potencia eléctrica:** Declarar explícitamente que la potencia instantánea se estima mediante el modelo lineal proxy $P(u) = P_{idle} + (P_{max} - P_{idle}) \times u$, reconociendo que los valores calculados en kWh provienen del comportamiento de CPU y no de sensores físicos de distribución de potencia (PDU) en el laboratorio.
5. **[C5] Gobernanza en modo asistivo (Recommendation-Only):** Restringir la operación del motor de políticas al modo de solo recomendación (`executionAllowed = false`), exigiendo revisión y confirmación humana previa a cualquier ajuste en la infraestructura.

$$P(u) = P_{idle} + \left(P_{max} - P_{idle}\right) \cdot u, \qquad u \in [0,\,1]$$

Figura VIII.2. Formulación del modelo proxy lineal de potencia eléctrica instantánea P(u) en función de la utilización computacional.

---

### VIII.2. Pruebas y Evidencias de Ejecución por Producto Mínimo Viable (PMV1, PMV2 y PMV3)

Para verificar el cumplimiento funcional y contractual del sistema, se estructuraron suites de pruebas automatizadas por microservicio, ejecutadas de forma reproducible sobre el monorepo del proyecto.

#### Resumen consolidado de pruebas automatizadas por servicio

La verificación automatizada del 15/11/2026 comprendió 435 pruebas unitarias, de integración y de contrato, más una suite de verificación de humo (*smoke test*) de 14 puntos de extremo a extremo. La ejecución posterior del 19/11/2026 (492) figura en la Tabla 30.a. Resultados de la primera:

Tabla 27. Pruebas automatizadas por servicio (15/11/2026)

| Servicio | Entorno y tecnología de prueba | Pruebas ejecutadas / aprobadas | Alcance técnico cubierto |
|---|---|---|---|
| Monitoring | Maven 3.9 / JUnit 5 | 112 / 112 | Pruebas unitarias, contratos HTTP y recolección desde Prometheus |
| Gateway (Java) | Maven 3.9 / JUnit 5 | 12 / 12 | Enrutamiento perimetral, validación de JWT, roles ADMIN/OPERATOR/VIEWER y CORS |
| Gateway (Go) | Go 1.25 (`go test -race`, imagen Docker golang:1.25) | 32 / 32 | Equivalencia funcional perimetral, concurrencia, límites de tasa y validación JWKS |
| Data Processing | Python / Pytest | 121 aprobadas, 8 omitidas | Contratos SQLite/PostgreSQL, pipeline ETL, interpolación y reporte CSV |
| Prediction | Python 3.11 / Pytest | 100 / 100 | Pruebas de anti-fuga temporal, validación de esquemas Pydantic, inferencia y recomendaciones |
| Frontend | Node.js (`node --test`) | 48 / 48 | Renderizado de interfaz, lógica de pestañas, Racks, panel de energía y red de flujos |
| Simulator | Python 3.12 / Unittest (Docker) | 10 / 10 | Generación de series sintéticas, perfiles de carga, exportador y señales de término |
| Stack integral | Python 3.11 (`smoke.py`) | 14 / 14 | Validación de integración HTTP End-to-End sobre el ecosistema de servicios |

Figura VIII.3. Ejecución de las suites de pruebas automatizadas por servicio, capturada en consola de Windows el 15/11/2026.

![Consola de Windows (15/11/2026). Monitoring: `mvnw verify`, Tests run: 112, Failures: 0, BUILD SUCCESS](../informe-corregido/evidencias-nube/captura-C301c-monitoring-mvn.png)

Figura VIII.3.a. Monitoring: `mvnw verify`, Tests run: 112, Failures: 0, BUILD SUCCESS.

![Consola de Windows (15/11/2026). Gateway Java: `mvnw verify`, Tests run: 12, Failures: 0, BUILD SUCCESS](../informe-corregido/evidencias-nube/captura-C301d-gateway-java.png)

Figura VIII.3.b. Gateway Java: `mvnw verify`, Tests run: 12, Failures: 0, BUILD SUCCESS.

![Consola de Windows (15/11/2026). Gateway Go: `go test -race` en Docker golang:1.25, paquetes ok y 32 pruebas PASS](../informe-corregido/evidencias-nube/captura-C301e-gateway-go.png)

Figura VIII.3.c. Gateway Go: `go test -race` en Docker golang:1.25, paquetes ok y 32 pruebas PASS.

![Consola de Windows (15/11/2026). Data Processing: pytest, 121 passed y 8 skipped](../informe-corregido/evidencias-nube/captura-C301b-data-processing-pytest.png)

Figura VIII.3.d. Data Processing: pytest, 121 passed y 8 skipped.

![Consola de Windows (15/11/2026). Prediction: pytest, 100 passed](../informe-corregido/evidencias-nube/captura-C301a-prediction-pytest.png)

Figura VIII.3.e. Prediction: pytest, 100 passed.

![Consola de Windows (15/11/2026). Frontend: node --test, 48 pass y 0 fail](../informe-corregido/evidencias-nube/captura-S10-frontend-tests.png)

Figura VIII.3.f. Frontend: node --test, 48 pass y 0 fail.

![Consola de Windows (15/11/2026). Simulator: unittest en Docker python:3.12, Ran 10 tests, OK](../informe-corregido/evidencias-nube/captura-C301f-simulator-unittest.png)

Figura VIII.3.g. Simulator: unittest en Docker python:3.12, Ran 10 tests, OK.


![Resultado del smoke test de integración 14/14 registrado en docs/evidencias/smoke-20261106.json (fotograma del video de la Unidad III grabado el 10/11/2026, episodio 4)](../informe-corregido/evidencias-nube/captura-C302-smoke.png)

Figura VIII.4. Verificación de integración de extremo a extremo: smoke test de 14 comprobaciones sobre el stack local (06/11/2026).

#### Matriz de trazabilidad por historia de usuario (PMV1 y PMV2)

La siguiente matriz (Tabla 28) documenta la correspondencia entre los requerimientos funcionales, los criterios de aceptación en formato Given/When/Then, los mecanismos de prueba y su estado de cumplimiento:

Tabla 28. Matriz de trazabilidad por historia de usuario (PMV1 y PMV2)

| HU | PMV | Criterio de aceptación (Given/When/Then) | Mecanismo de prueba / evidencia | Estado | Observación metodológica |
|---|---|---|---|---|---|
| HU-01 | 1 | Dado un usuario OPERATOR autenticado, cuando consulta la telemetría actual, entonces recibe series de utilización con metadato `origin=simulated`. | Smoke test de monitoreo (HTTP 200, 50 nodos); `MetricsHttpContractTest` (112 tests). | Aprobado | Telemetría provista por simulador sintético. |
| HU-01 (Seg.) | 1 | Dado un cliente sin token o con firma JWT inválida, cuando invoca el endpoint perimetral, entonces recibe código HTTP 401 Unauthorized. | Smoke test perimetral; suites de Gateway Java (12 tests) y Gateway Go (32 tests al 15/11/2026). | Aprobado | Filtro perimetral validado en ambos gateways. |
| HU-02 | 1 | Dado un rango temporal de hasta 31 días, cuando solicita registros históricos, entonces obtiene datos paginados y ordenados sin duplicados. | `test_historical_logs_contract.py` (121 tests en Data Processing, contratos duales SQLite y PostgreSQL). | Aprobado | Resuelto con paginación por cursor. |
| HU-03 | 2 | Dada una ventana histórica reciente válida (al menos 6 intervalos), cuando solicita predecir a 15 min, entonces recibe la estimación con metadato `origin=estimated`. | Smoke test de predicción (HTTP 200); 100 pruebas en Prediction Service. | Aprobado | Modelo Random Forest cargado en memoria. |
| HU-03 (Err.) | 2 | Dado un dataset insuficiente (< 20 min) o esquema corrupto, cuando solicita inferencia, entonces el servicio rechaza con HTTP 422 Unprocessable Entity. | `tests/api/test_health_and_predict.py`; verificación DevTools en la nube. | Aprobado | Comportamiento defensivo contractual validado. |
| HU-04 | 2 | Dados idénticos datos y partición temporal, cuando se evalúan los modelos, entonces se generan métricas reproducibles comparativas. | Ejecución de pipeline determinista; `results/metrics/model_comparison.csv`. | Aprobado | Random Forest seleccionado frente a 3 alternativas. |
| HU-05 | 2 | Dado el entrenamiento del modelo, cuando finaliza la ejecución, entonces los parámetros y métricas quedan auditados en MLflow Tracking. | Experimento `computational-demand-prediction`, run `random_forest_15m` en `mlruns/`. | Aprobado con run registrado | Run registrado en almacén local; captura de la UI local en la Figura VIII.1; sin servidor público. |
| HU-06 / 08 | 2 | Dada una estimación de CPU y telemetría de contexto, cuando se evalúa la política, entonces se retorna una recomendación con `executionAllowed=false`. | Smoke test de recomendación (HTTP 200, `eligible_for_review`); 13 pruebas de política. | Aprobado | Modo asistivo con guardrails de seguridad activos. |
| HU-07 | 2 | Dada una recomendación emitida, cuando el operador la evalúa en la interfaz, entonces puede registrar su decisión asistiva. | Corte Unidad III: validación visual. Sprint 7: 16 pruebas en Prediction y rechazo 401 sin secreto en Render (Figuras VIII.38 y VIII.46). | Parcial | Decisión persistente implementada; en Render usa SQLite efímero, no hay adaptador Supabase y falta validar con sesión real (F-03). |
| HU-09 | 2 | Dadas muestras de potencia instantánea, cuando se calcula el consumo, entonces se integra la energía en kWh mediante regla trapezoidal. | Endpoint `/v1/energy`; prueba frontend `energy displays absence of carbon factor`. | Aprobado | Estimación matemática; sin PDU física en laboratorio. |
| HU-11 | 2 | Dado un operador en el frontend, cuando navega entre módulos, entonces visualiza un dashboard integrado con pestañas temáticas. | Archivo `software/frontend/network.html`, estilos modulares y 48 pruebas de UI. | Aprobado | Pestañas de Racks, Métricas, Detalle y Red de flujos. |
| HU-12 | 2 | Dado un escenario de saturación o caída de colector, cuando la métrica cruza el umbral, Prometheus activa la alerta correspondiente. | Reglas `SimulatorTelemetryDown`, `NodeCpuSaturationRisk`, `NodeMemoryPressure`, `PredictedCpuHigh` (promtool OK). | Aprobado | Reglas de alerta validadas sintácticamente. |
| HU-13 | 2 | Dado un operador autenticado, cuando solicita el resumen histórico, entonces puede exportar los datos en formato estructurado JSON y CSV. | Endpoint `GET /api/processing/v1/reports/historical-summary` (suite Data Processing 121 tests). | Aprobado | JSON y CSV operativos al corte de la Unidad III; el PDF se implementó en el Sprint 7 (Figura VIII.39). |
| HU-14 | 3 | Dado un usuario con credenciales, el sistema asigna y restringe accesos según roles ADMIN, OPERATOR y VIEWER (solo lectura). | Gateway Java (12 tests) y Gateway Go (32 tests al 15/11/2026) validando rechazo HTTP 403 ante permisos insuficientes. | Aprobado | Rol VIEWER incorporado en perfiles perimetrales. |
| HU-15 | 1 | Dado un usuario nuevo, cuando completa el formulario de registro, entonces se crea un perfil en Supabase con rol OPERATOR por defecto. | Script `supabase-auth-setup.sql` con trigger sobre auth.users. | Pendiente de evidencia | Implementado en base de datos; requiere prueba con usuario final. |

---

#### VIII.2.1. Pruebas del PMV1: Viabilidad técnica, ingesta, telemetría y persistencia

##### a) Despliegue de contenedores y entorno de ejecución en Docker Compose y Render

El entorno de desarrollo local se estructuró mediante Docker Compose, aislando los servicios en redes internas para evitar conflictos de puertos y versiones de bibliotecas.

![Estado operativo de contenedores en Docker Desktop Dashboard.](../informe-corregido/evidencias/p059-img026.png)

Figura VIII.5. Estado operativo de los contenedores locales en Docker Desktop Dashboard.

Como se observa en la Figura VIII.5, la arquitectura local comprende los contenedores del API Gateway, recolector de monitoreo en Java, simulador de telemetría en Python, servidor Prometheus, microservicio de procesamiento y frontend web. La compilación multi-etapa (*multi-stage build*) se audita en la salida estándar de integración continua:

![](../informe-corregido/evidencias/p060-img027.png)

Figura VIII.6. Construcción y arranque de servicios mediante Docker Compose CLI (`docker compose up -d --build`).

En cumplimiento con los requerimientos de entornos de calidad en la nube (Laboratorio 11), el ecosistema se desplegó en la nube pública de Render utilizando contenedores Docker independientes para cada microservicio:

![Render: 6 microservicios desplegados en la nube.](../informe-corregido/evidencias-nube/render-6-servicios-desplegados.png)

Figura VIII.7. Despliegue operativo de los 6 microservicios del sistema Green AI en Render (región Oregon) utilizando imágenes de contenedores Docker. Prueba: Disponibilidad y compilación limpia de la arquitectura distribuida en la nube pública sin dependencia de localhost. No prueba: No acredita tráfico concurrente de producción institucional ni ausencia de latencia por arranque en frío en instancias compartidas.

##### b) Verificación de agentes e ingesta de telemetría en Prometheus

Prometheus Server se configuró con sondeos de recolección periódica cada 15 segundos hacia los endpoints expuestos por los colectores de métricas.

![](../informe-corregido/evidencias/p060-img028.png)

Figura VIII.8. Panel de objetivos de recolección en Prometheus Server (`Status > Target health`).

La Figura VIII.8 certifica la conectividad operativa instantánea de las tres fuentes principales en estado UP: `green-ai-monitoring` (`:8080/actuator/prometheus`), `green-ai-simulator` (`:8000/metrics`) y el automonitoreo de Prometheus (`:9090/metrics`).

De forma complementaria, se estructuraron seis reglas de alerta en el archivo `prometheus/alerts.yml` (cuatro de operación y dos de demostración), validadas sintácticamente mediante la utilidad oficial `promtool`. Las de operación son: `SimulatorTelemetryDown` (caída del colector por más de 1 minuto), `NodeCpuSaturationRisk` (CPU sostenida > 85 % por más de 2 minutos), `NodeMemoryPressure` (memoria RAM > 90 %) y `PredictedCpuHigh` (alerta proactiva ante estimaciones superiores al 80 % de capacidad).

Las dos de demostración son `RecommendationsUnavailable` y `DemoPolicyBlocked`.

![Consola de Windows (15/11/2026): promtool check rules sobre prometheus/alerts.yml en la imagen prom/prometheus devuelve SUCCESS: 6 rules found](../informe-corregido/evidencias-nube/captura-M06-promtool.png)
*Figura VIII.8.a. Validación de las reglas de alerta con `promtool check rules`.*

![Interfaz de Prometheus Server mostrando el estado de las reglas de alerta activas (SimulatorTelemetryDown, NodeCpuSatura](../informe-corregido/evidencias-nube/captura-C304-prometheus-alerts.png)

Figura VIII.9. Panel de reglas de alerta configuradas en Prometheus Server.

##### c) Visualización en tiempo real y muestreo en Grafana

Para auditar visualmente las series temporales en el entorno local, se configuró Grafana conectado a Prometheus como origen de datos.

![](../informe-corregido/evidencias/p061-img029.png)

Figura VIII.10. Tablero de observabilidad operativa en tiempo real en Grafana (`Dashboards > Green AI | Prometheus en vivo`).

La Figura VIII.10 documenta la recepción de flujos con una tasa de muestreo agregada de 1,05k ops/s, graficando las variaciones simuladas de CPU, oscilaciones de memoria RAM entre 44 % y 56 %, tráfico de red y consumo de almacenamiento sobre los nodos sintéticos.

##### d) Persistencia relacional y limpieza ETL de datos

Prometheus recolecta la telemetría operativa en línea (cada 15 s en la configuración desplegada). El benchmark de Machine Learning, en cambio, no usa esa serie, sino el conjunto versionado `dataset-sim-001`, cuya estructura se resume a continuación:

![](../informe-corregido/evidencias/p062-img030.png)

Figura VIII.11. Formulación matemática de la matriz temporal volumétrica requerida para la inferencia.

La calidad del conjunto se verificó directamente sobre el archivo versionado:

Tabla 29. Calidad de la ingesta de telemetría y tratamiento aplicado

| Métrica de ingesta | Conteo absoluto | Porcentaje | Estado de calidad y tratamiento |
|---|---|---|---|
| Registros esperados (3 días a 5 min) | 864 | 100,0 % | Serie regular requerida por la ventana de retardos. |
| Registros presentes en `sample_dataset.json` | 864 | 100,0 % | `dataStatus: complete`; marcas de tiempo ISO 8601 en UTC. |
| Registros con `quality = ok` | 864 | 100,0 % | Sin brechas temporales ni valores nulos; no fue necesaria interpolación. |
| Registros con `origin = simulated` | 864 | 100,0 % | Datos sintéticos para validación técnica, no observaciones reales. |

Se aclara que los 864 registros representan la serie temporal de un único nodo de referencia utilizada para el benchmark de Machine Learning, y no la suma de las métricas de los 50 servidores simulados; por su tamaño, los resultados son una validación técnica y no una evaluación con carga real.

Para generar los datos de prueba del entorno de persistencia y poblar las tablas iniciales de la base de datos relacional PostgreSQL / Supabase, se utilizó el siguiente script de desarrollo:

```python
from datetime import datetime, timedelta
import numpy as np
import pandas as pd

NUM_LOGS = 100000
NUM_SERVIDORES = 50
NUM_USUARIOS = 10

primeros_nombres = ['Carlos', 'Ana', 'Luis', 'María', 'Javier', 'Elena', 'Diego', 'Sofia', 'Mateo', 'Lucía']
segundos_nombres = ['Alberto', 'Isabel', 'Enrique', 'Fernanda', 'Alexander', 'Beatriz', 'Andrés', 'Camila', 'Gabriel', 'Valeria']
primeros_apellidos = ['García', 'Rodríguez', 'López', 'Martínez', 'González', 'Pérez', 'Sánchez', 'Romero', 'Torres', 'Flores']
segundos_apellidos = ['Benítez', 'Vargas', 'Castro', 'Ríos', 'Mendoza', 'Aguilar', 'Navarro', 'Delgado', 'Morales', 'Paredes']

# 1. Generación de tabla Usuarios
usuarios_ids = [f'US{i+1:03d}' for i in range(NUM_USUARIOS)]
usuarios_list = []
for i, usr_id in enumerate(usuarios_ids):
    p_nom = primeros_nombres[i % len(primeros_nombres)]
    s_nom = segundos_nombres[i % len(segundos_nombres)]
    p_ape = primeros_apellidos[i % len(primeros_apellidos)]
    s_ape = segundos_apellidos[i % len(segundos_apellidos)]
    usuarios_list.append({
        'usuario_id': usr_id,
        'nombre_completo': f"{p_nom} {s_nom} {p_ape} {s_ape}",
        'email': f"{p_nom.lower()}.{p_ape.lower()}@greenai.com",
        'password_hash': '$2b$12$eImiTXuWVxfM37uY4JANj...',
        'rol': 'ADMINISTRADOR' if i == 0 else 'OPERADOR',
        'fecha_creacion': datetime.now() - timedelta(days=30)
    })
df_usuarios = pd.DataFrame(usuarios_list)

# 2. Generación de tabla Hardware
hardware_ids = [f'HW{i+1:03d}' for i in range(NUM_SERVIDORES)]
assigned_users = np.random.choice(usuarios_ids, size=NUM_SERVIDORES)
hardware_list = []
for i, hw_id in enumerate(hardware_ids):
    hardware_list.append({
        'hardware_id': hw_id,
        'usuario_id': assigned_users[i],
        'hostname': f'srv-green-{i+1:03d}',
        'ip_address': f'10.0.1.{10+i}',
        'cpu_cores': int(np.random.choice([16, 32, 64])),
        'ram_gb': float(np.random.choice([32, 64, 128])),
        'max_watts': float(np.random.choice([450.0, 600.0, 800.0])),
        'ubicacion_rack': f'Rack-{(i//10)+1:02d}',
        'estado': 'activo',
        'fecha_registro': datetime.now() - timedelta(days=60)
    })
df_hardware = pd.DataFrame(hardware_list)
hw_watts = df_hardware.set_index('hardware_id')['max_watts'].to_dict()

# 3. Generación de tabla Logs
assigned_hw = np.random.choice(hardware_ids, size=NUM_LOGS)
time_array = np.linspace(0, 100, NUM_LOGS)
cpu_base = 50.0 + 30.0 * np.sin(time_array) + np.random.normal(0, 10, NUM_LOGS)
cpu_utilization = np.clip(cpu_base, 5.0, 99.0)
ram_utilization = np.clip(cpu_utilization * np.random.uniform(0.7, 1.1, size=NUM_LOGS), 10.0, 95.0)
max_watts_arr = np.array([hw_watts[hw] for hw in assigned_hw])
energia_watts = np.round((cpu_utilization / 100.0) * max_watts_arr * np.random.uniform(0.85, 1.12, size=NUM_LOGS), 2)
temperatura = np.round(22.0 + (cpu_utilization * 0.45) + np.random.normal(0, 1.5, size=NUM_LOGS), 2)
prediccion_watts = np.round(energia_watts * np.random.uniform(0.96, 1.02, size=NUM_LOGS), 2)
start_time = datetime.now() - timedelta(minutes=NUM_LOGS)

df_logs = pd.DataFrame({
    'log_id': [f'LOG{i+1:06d}' for i in range(NUM_LOGS)],
    'hardware_id': assigned_hw,
    'timestamp': [start_time + timedelta(minutes=i) for i in range(NUM_LOGS)],
    'cpu_utilization_pct': np.round(cpu_utilization, 2),
    'ram_utilization_pct': np.round(ram_utilization, 2),
    'temperatura_celsius': temperatura,
    'energia_watts': energia_watts,
    'prediccion_watts': prediccion_watts,
    'accion_recomendada': np.where(cpu_utilization > 80.0, 'Reducir Frecuencia', 'Optimo'),
    'cumple_sla': cpu_utilization < 85.0
})
```

La persistencia de estos conjuntos en PostgreSQL / Supabase y en la base local SQLite de desarrollo se verifica en las vistas relacionales correspondientes:

![](../informe-corregido/evidencias/p066-img031.png)

Figura VIII.12. Registros de servidores en la tabla `hardware` en PostgreSQL / Supabase.

![](../informe-corregido/evidencias/p066-img032.png)

Figura VIII.13. Registros de cuentas de acceso en la tabla `usuario` en PostgreSQL / Supabase. Muestra datos sintéticos de un estado anterior, con la columna password; ver §VIII.7.

![](../informe-corregido/evidencias/p067-img033.png)

Figura VIII.14. Registros de series temporales en la tabla `logs` en PostgreSQL / Supabase.

![](../informe-corregido/evidencias/p067-img034.png)

Figura VIII.15. Diagrama Entidad-Relación (ERD) del modelo de persistencia relacional en PostgreSQL / Supabase.

![Modelo físico en Supabase / PostgreSQL (visualizador de esquema de Supabase, 15/11/2026).](../informe-corregido/evidencias-nube/captura-supabase-esquema-fisico.png)

Figura VIII.15.a. Modelo físico en Supabase / PostgreSQL (visualizador de esquema de Supabase, 15/11/2026).

![Procedimiento almacenado y disparador de sincronización de usuarios en el repositorio (GitHub).](../informe-corregido/evidencias-nube/captura-C101-github-sql.png)

Figura VIII.15.b. Procedimiento almacenado y disparador de sincronización de usuarios en el repositorio (GitHub).

##### e) Evidencia de registro, acceso y consulta de métricas (HU-15, HU-01 y HU-02)

Capturas del software en ejecución que respaldan el flujo diseñado en el Capítulo VI. Corresponden a la interfaz de la fecha de captura, anterior a la organización actual por pestañas.

![Pantalla de registro de usuario en el frontend web.](../informe-corregido/evidencias/p026-img002.png)

Figura VIII.15.c. Pantalla de registro de usuario en el frontend web.

![Correo de confirmación del registro enviado por Supabase Auth.](../informe-corregido/evidencias/p027-img003.png)

Figura VIII.15.d. Correo de confirmación del registro enviado por Supabase Auth.

![Inicio de sesión y autenticación con validación de credenciales.](../informe-corregido/evidencias/p027-img004.png)

Figura VIII.15.e. Inicio de sesión y autenticación con validación de credenciales.

![Dashboard local con telemetría de CPU e inspección de red.](../informe-corregido/evidencias/p028-img005.png)

Figura VIII.15.f. Dashboard local con telemetría de CPU e inspección de red.

![Valores actuales e histórico de CPU por nodo (datos simulados).](../informe-corregido/evidencias/p028-img006.png)

Figura VIII.15.g. Valores actuales e histórico de CPU por nodo (datos simulados).

---

#### VIII.2.2. Pruebas del PMV2: Solución predictiva, contratos OpenAPI y dashboard

##### a) Validación de contratos de API REST mediante OpenAPI (Swagger UI)

Los contratos de interfaz entre microservicios se implementaron bajo la especificación OpenAPI 3.1 mediante FastAPI, empleando esquemas de validación estricta con Pydantic en los puertos de entrada.

El sistema contempla dos casos de uso asistivos principales:

1. **Caso de uso predictivo 1 (Inferencia de demanda de CPU):** Estimación de la utilización futura de CPU a 15 minutos ($t+15$) para anticipar variaciones de carga.
2. **Caso de uso predictivo 2 (Recomendación con restricciones operativas):** Evaluación de la predicción y telemetría reciente por el Policy/Safety Engine para generar sugerencias de optimización bajo guardrails de SLA.

![](../informe-corregido/evidencias/p068-img035.png)

Figura VIII.16. Esquema conceptual del caso de uso de inferencia de demanda de CPU a 15 minutos.

![Especificación y contratos OpenAPI (Swagger UI) del Data Processing Service (http://127.0.0.1:8003/docs).](../informe-corregido/evidencias/p069-img036.png)

Figura VIII.17. Especificación y contratos OpenAPI (Swagger UI) del Data Processing Service (`/docs`).

En Data Processing Service se auditan los endpoints `GET /api/v1/health`, `GET /api/v1/metrics/history`, `GET /api/v1/historical-logs` y `GET /api/v1/prediction/dataset`. La especificación formaliza los esquemas `HistoricalPage`, `MetricRecord` y `PredictionDataset`.

En el microservicio de inferencia (Prediction Service), se validan las operaciones de disponibilidad y predicción:

![Figura VIII.7a: Especificación y contratos OpenAPI (Swagger UI) del Prediction Service (http://127.0.0.1:8002/docs).](../informe-corregido/evidencias/p070-img037.png)

Figura VIII.18. Especificación interactiva OpenAPI (Swagger UI) del microservicio Prediction Service (`/docs`).

![Esquemas Pydantic y DTOs de validación de datos del Prediction Service (Swagger UI Schemas).](../informe-corregido/evidencias/p071-img038.png)

Figura VIII.19. Esquemas Pydantic y estructuras DTO de validación de datos del Prediction Service.

En Prediction Service se comprueban las sondas `GET /health/live` y `GET /health/ready` (que comprueba la carga efectiva del binario Random Forest en memoria), los endpoints de inferencia `POST /v1/predictions` y `POST /predict`, y el endpoint de recomendaciones `POST /v1/recommendations`.

![Especificación interactiva OpenAPI (Swagger UI) del Prediction Service detallando endpoints /health/live, /health/ready,](../informe-corregido/evidencias-nube/captura-C305-swagger-prediction.png)

Figura VIII.20. Documentación interactiva OpenAPI (Swagger UI) del microservicio Prediction Service en el entorno desplegado.

##### b) Interfaz web e inferencia predictiva de demanda (Frontend HTML/JS estático)

La capa de presentación web se desarrolló como una aplicación cliente ligera basada en HTML5, CSS3 y JavaScript moderno sin frameworks pesados, servida de manera estática a través de GitHub Pages y empaquetada en contenedores Nginx. Esta decisión de diseño garantiza bajo consumo de memoria en el navegador y elimina la necesidad de capas intermedias de renderizado del lado del servidor.

![Dashboard principal de Métricas de Infraestructura de Green AI Web Frontend.](../informe-corregido/evidencias/p072-img039.png)

Figura VIII.21. Dashboard de métricas de infraestructura en la interfaz web de usuario.

![](../informe-corregido/evidencias/p072-img040.png)

Figura VIII.22. Interfaz web de inferencia predictiva de CPU e integración HTTP End-to-End.

Como se ilustra en las Figuras VIII.21 y VIII.22, la interfaz web consulta métricas en tiempo real a través del API Gateway, indicando de forma explícita la etiqueta de transparencia metodológica `Procedencia: Simulado` y `Modelo entrenado con datos sintéticos`.

![](../informe-corregido/evidencias/p073-img041.png)

Figura VIII.23. Interfaz web del Policy/Safety Engine y evaluación de recomendaciones con guardrails de SLA.

Para acreditar la ejecución en el entorno en la nube de calidad (GitHub Pages conectado a Render), se capturaron las vistas operativas con sesión real de usuario bajo el rol OPERATOR:

![Figura VIII.21. Vista de infraestructura Racks con calor en la nube con sesión activa de usuario bajo rol OPERATOR.](../informe-corregido/evidencias-nube/racks-nube-sesion-real-operator.png)

Figura VIII.24. Vista de infraestructura "Racks con calor" en la nube con sesión activa de usuario bajo rol OPERATOR. Prueba: Visualización en vivo de la matriz de 50 servidores distribuidos en 5 racks y consulta de detalle de servidor con autenticación real en GitHub Pages y Render. No prueba: Los valores de telemetría desplegados son sintéticos generados por el simulador; no representan servidores físicos de un centro de cómputo universitario.

![Figura VIII.22. Inspección de red con DevTools ante respuesta HTTP 422 Unprocessable Content por historial insuficiente.](../informe-corregido/evidencias-nube/racks-nube-devtools-422-datos-insuficientes.png)

Figura VIII.25. Inspección de red con DevTools ante respuesta HTTP 422 Unprocessable Content por historial insuficiente (`INSUFFICIENT_DATA`). Prueba: Comunicación asíncrona real entre frontend estático en GitHub Pages y API Gateway en Render, validando que el sistema rechaza solicitudes de inferencia cuando no se cuenta con los minutos mínimos de telemetría requeridos. No prueba: No representa una falla de software o caída de servicio, sino el comportamiento defensivo contractual previsto ante datos incompletos.

![Figura VIII.23. Tablero de evolución temporal multi-servidor mostrando la media del conjunto y comparación de 5 servidores críticos.](../informe-corregido/evidencias-nube/grafico-media-max-min-comparacion.jpg)

Figura VIII.26. Tablero de evolución temporal multi-servidor mostrando la media del conjunto (85,4 %), área de dispersión mín-máx y comparación de 5 servidores críticos. Prueba: Procesamiento estadístico en cliente y renderizado dinámico de series temporales con procedencia simulada explícita. No prueba: No mide directamente la potencia eléctrica consumida en la toma de pared.

![Figura VIII.24. Tabla paginada de telemetría por servidor con filtros y atributos de calidad.](../informe-corregido/evidencias-nube/tabla-paginada-detalle.jpg)

Figura VIII.27. Tabla paginada de telemetría por servidor (HW001 a HW010) con filtros y atributos de calidad. Prueba: Integración con la paginación y ordenamiento del API Gateway para conjuntos de datos de 50 servidores. No prueba: No valida almacenamiento a largo plazo superior al horizonte de retención temporal.

![Figura VIII.25. Vista analítica Red de flujos en topología circular para evaluación de balanceo de cargas entre racks.](../informe-corregido/evidencias-nube/red-de-flujos-tela-de-arana.jpg)

Figura VIII.28. Vista analítica "Red de flujos" en topología circular para evaluación de balanceo de cargas entre racks. Prueba: Capacidad de cálculo del frontend para modelar sugerencias de reubicación de carga térmica entre racks a partir de desviaciones estándar. No prueba: Es una herramienta visual de apoyo; no ejecuta migraciones automáticas ni reconfiguraciones de red física.

A continuación se insertan las referencias de evidencia complementarias solicitadas para los casos de uso principales:

![Predicción de CPU a 15 minutos para HW045 desde la aplicación en GitHub Pages: 59,44 % estimado, modelo 1.0.0 (fotograma del video de la Unidad III grabado el 10/11/2026, episodio 5)](../informe-corregido/evidencias-nube/captura-C306-prediccion.png)

Figura VIII.29. Primer caso de uso de IA: predicción de demanda de CPU a 15 minutos visualizada desde la aplicación web desplegada.

![Recomendación con restricciones: Mantener capacidad, lista para revisión humana, cada restricción evaluada (fotograma del video de la Unidad III grabado el 10/11/2026, episodio 5)](../informe-corregido/evidencias-nube/captura-C307-recomendacion.png)

Figura VIII.30. Segundo caso de uso de IA: recomendación asistiva con restricciones de seguridad visualizada desde la aplicación web.

![Reporte histórico de HW045 (10–11/07/2026) con el CSV descargado desde la aplicación (fotograma del video de la Unidad III grabado el 10/11/2026, episodio 2)](../informe-corregido/evidencias-nube/captura-C308-csv.png)

Figura VIII.31. Reporte histórico consolidado de HW045 y descarga en CSV desde la aplicación (Data Processing Service).

![Figura VIII.32. Prueba de carga masiva sobre el API Gateway en Render (10/11/2026, 01:49–01:56): 601 transacciones autenticadas (1 descubrimiento + 200 × dataset, predicción y recomendación), 601 con HTTP 200; p95 de 1,5 s (dataset) y 3,5 s (predicción y recomendación). Telemetría simulada. Fotograma del episodio 3 del video; datos en docs/evidencias/carga-video.csv.](../informe-corregido/evidencias-nube/carga-601-transacciones-render.png)

##### c) Validación en Policy/Safety Engine y comunicación síncrona REST

A diferencia de modelos arquitectónicos basados en buses de mensajería asíncronos complejos, el prototipo actual resuelve la interoperabilidad entre microservicios mediante invocaciones síncronas bajo el estándar REST a través del API Gateway (Spring Cloud Gateway en Java o el Gateway alternativo en Go). Esta simplificación arquitectónica reduce la sobrecarga operativa y elimina componentes de infraestructura en las fases PMV1 y PMV2.

El microservicio de políticas (Policy/Safety Engine) opera en estricto modo **Recommendation-Only** (`executionAllowed = false`). Su función consiste en evaluar las solicitudes de optimización frente a guardrails predefinidos:
- Límite máximo de utilización de CPU: $\text{CPU} \le 80\,\%$.
- Límite de latencia de servicio percentil 95: $\text{latencia} \le 2\,000\text{ ms}$.

Cuando la telemetría es insuficiente o se violan los márgenes de seguridad, el motor emite veredictos preventivos como `"Sin evidencia suficiente"` o `"eligible_for_review"`, garantizando que ninguna acción de reconfiguración se proponga sin respaldo técnico auditable.

![](../informe-corregido/evidencias/p075-img042.png)

Figura VIII.33. Interfaz web para estimación experimental de demanda de CPU sobre el nodo HW001.

![](../informe-corregido/evidencias/p075-img043.png)

Figura VIII.34. Manejo de error contractual HTTP 422 Unprocessable Entity en la interfaz web ante telemetría temporal insuficiente para inferencia.

Las Figuras VIII.33 y VIII.34 demuestran la interacción real con el endpoint de predicción y el tratamiento de errores contractuales cuando el historial temporal no alcanza la cantidad mínima requerida de muestras.

---

#### VIII.2.3. Pruebas del PMV3: procesos, calidad y ola 2 de mejoras (ejecutadas en el Sprint 7)

El PMV3 (Sprints 7 y 8, 17/11–30/11/2026) se centró en los procesos de software, la calidad del producto y los entregables de la Unidad IV. A diferencia de la versión de la Unidad III, en la que estas verificaciones estaban planificadas, la Tabla 30 recoge su **estado real al 25/11/2026**, incluidos los pendientes.

Tabla 30. Verificaciones del PMV3 y su estado real al 25/11/2026

| Proceso | Verificación | Resultado | Evidencia | Estado |
| --- | --- | --- | --- | --- |
| Ingeniería inversa | 7 fases sobre el repositorio | 23 hallazgos (2 críticos, 4 altos, 10 medios y 7 bajos); críticos H-01 (elusión del Gateway en la nube) y H-02 (RLS permisiva y `password` en texto plano) | `guias/semana14/ingenieria-inversa/docs/ingenieria_inversa.md` | Ejecutada |
| Calidad FURPS+ y OWASP | Evaluación oficial de la semana 13, tras la ola 1 | FURPS+ 86,0 % (86,28 ponderado); OWASP 83,5/100; «apto para producción con observaciones» | §VIII.7 y Anexo F | Ejecutada; sin re-medición tras la ola 2 |
| Ola 2 de mejoras | HU-07, HU-13, U-02, F-06 y S-01 | Implementadas, probadas (492 pruebas) y desplegadas en Render el 25/11/2026 | Figuras VIII.38 a VIII.46 | Ejecutada |
| Desarrollo (flujo Git) | PR revisado por otro integrante | PR #7 (`test`→`main`) aprobado por Jhonny Quintana y fusionado con 12 checks en verde | Figuras VIII.48 y VIII.48.a | Ejecutada |
| Integración continua | Historial de `ci.yml` | Ejecuciones en verde en los PR integrados | Figura VIII.49 | Ejecutada |
| Rendimiento y ML | Latencia, *throughput* y métricas de ML | Prediction: latencia mediana de 97 ms con 1 usuario y 1,14 s con 8 concurrentes; *throughput* de 9,8 a 7,0 req/s (H-03). Arranque en frío de 12,6–69,5 s. Métricas de ML sin cambios (§VIII.1.3) | Ingeniería inversa; Figura VIII.45 | Ejecutada |
| Seguridad de datos (F-01) | RLS y columna `password` en Supabase | Columna corregida según el equipo, sin evidencia adjunta aún; RLS sin corregir | Capturas S11 y S12 (estado del 12/11/2026) | **Parcial** |
| Sesión real (F-03) | Dashboard `/dev/` con cuenta del equipo | Validación de punta a punta no realizada | — | **Parcial** |
| Usuarios finales | Sesión con usuarios ajenos al desarrollo y acta | Sin acta registrada en el repositorio a la fecha de corte | — | **Pendiente** |
| Video y póster | Lista de cotejo de la Unidad IV | Video de la Unidad III reutilizado sin cambios (Anexo A); póster en `exportados/semana15/` | Anexo A | Ejecutada |

##### a) Ola 2 de mejoras implementada

- **HU-07 · Decisión humana persistente (F-02):** `POST` y `GET /v1/recommendations/{recommendationId}/decisions` en Prediction. Cada decisión guarda usuario, rol, decisión, comentario, fecha y el SHA-256 de la recomendación evaluada; `executionAllowed` sigue en `false` y nada se ejecuta. Un usuario decide una sola vez por recomendación (409) y el rol VIEWER puede consultar, pero no decidir (403). **Limitación:** en Render se guarda en SQLite sobre disco efímero; la migración equivalente para Supabase (`software/prediction/migrations/001_recommendation_decisions.sql`, con RLS) **no está aplicada**.
- **Remediación parcial de H-01:** como Prediction es accesible en Render sin pasar por el Gateway, la identidad solo se acepta si llega el secreto `X-Green-Gateway-Secret` (variable `GATEWAY_SHARED_SECRET`, configurada en Render el 25/11/2026). Sin la variable, las rutas responden 503 (falla cerrada); con cabeceras de identidad falsas y sin secreto, 401 (Figura VIII.46). Los Gateways Java y Go eliminan las cabeceras de identidad del cliente y las reponen desde el JWT validado. Las demás rutas de Prediction y Data Processing siguen públicas: H-01 queda **mitigado parcialmente**.
- **HU-13 · Reporte en PDF (F-05):** Data Processing acepta `format=pdf` con los mismos datos y validaciones que JSON y CSV y la leyenda «Datos simulados; energía modelada, no medida». Coste medido: la imagen pasa de 426 MB a 498 MB.
- **U-02, F-06 y S-01:** tabla accesible equivalente al gráfico (sin escaneo axe/Lighthouse), etiquetas «modelada/estimada» en energía y CO2e, y el caso de uso del Simulator ya no importa adaptadores (salida con semilla 42 idéntica antes y después).

##### b) Pruebas automatizadas del Sprint 7 (19/11/2026)

Tabla 30.a. Pruebas automatizadas por servicio antes y después del Sprint 7

| Servicio | Resultado al 19/11/2026 | Antes del Sprint 7 |
|---|---|---|
| Prediction | 116 aprobadas | 100 |
| Data Processing | 128 aprobadas y 8 omitidas | 121 y 8 omitidas |
| Gateway Java | 19 pruebas, 0 fallos | 12 |
| Gateway Go | 40 PASS, 0 FAIL (`go test -race`) | 32 |
| Simulator | 14 pruebas, OK | 10 |
| Frontend | 63 aprobadas, 0 fallos | 48 |
| Monitoring | 112 pruebas, 0 fallos | 112 |
| **Total** | **492 aprobadas** | 435 |

![Consola de Windows (19/11/2026): pytest en software/prediction, 116 passed](../informe-corregido/evidencias-nube/captura-S7-prediction-pytest.png)

Figura VIII.38. Prediction Service: 116 pruebas aprobadas, incluidas las 16 de decisiones HU-07.

![Consola de Windows (19/11/2026): pytest en software/data-processing, 128 passed y 8 skipped](../informe-corregido/evidencias-nube/captura-S7-data-processing-pytest.png)

Figura VIII.39. Data Processing: 128 aprobadas y 8 omitidas, incluidas las 7 del reporte PDF.

![Consola de Windows (19/11/2026): mvnw verify en software/gateway, 19 pruebas y BUILD SUCCESS](../informe-corregido/evidencias-nube/captura-S7-gateway-java-mvn.png)

Figura VIII.40. Gateway Java: 19 pruebas, BUILD SUCCESS.

![Consola de Windows (19/11/2026): go test -race en Docker golang:1.25, 40 PASS](../informe-corregido/evidencias-nube/captura-S7-gateway-go.png)

Figura VIII.41. Gateway Go: 40 pruebas con detector de carreras, 0 fallos.

![Consola de Windows (19/11/2026): unittest del Simulator en Docker python:3.12, Ran 14 tests, OK](../informe-corregido/evidencias-nube/captura-S7-simulator-unittest.png)

Figura VIII.42. Simulator: 14 pruebas, incluida la que verifica que la aplicación no importa adaptadores.

![Consola de Windows (19/11/2026): node --test en software/frontend, 63 pass y 0 fail](../informe-corregido/evidencias-nube/captura-S7-frontend-tests.png)

Figura VIII.43. Frontend: 63 pruebas (tabla accesible, URL del PDF, decisiones y etiquetas modeladas).

![Consola de Windows (19/11/2026): mvnw verify en software/monitoring, 112 pruebas y BUILD SUCCESS](../informe-corregido/evidencias-nube/captura-S7-monitoring-mvn.png)

Figura VIII.44. Monitoring sin regresiones: 112 pruebas.

##### c) Despliegue y rendimiento en la nube

![Consola de Windows (19/11/2026 17:45): curl a las rutas de salud de los 6 servicios de Render; primera petición entre 12,6 y 69,5 s y segunda entre 0,36 y 0,78 s](../semana13/evidencias/captura-P01-arranque-frio-render.png)

Figura VIII.45. Arranque en frío medido en Render Free: primera petición tras inactividad (12,6–69,5 s) y segunda (< 0,8 s).

![Consola de Windows (25/11/2026 22:11): curl directo a Prediction en Render con cabeceras de identidad falsas responde 401 «Petición no originada en el Gateway» y el Gateway sin token responde 401](evidencias/captura-S15-ola2-render-401.png)

Figura VIII.46. Ola 2 desplegada en Render: Prediction rechaza con 401 la identidad falsificada sin el secreto del Gateway y el Gateway exige token en la ruta de decisiones HU-07.

![Panel de Render con los 6 servicios desplegados](../informe-corregido/evidencias-nube/render-6-servicios-desplegados.png)

Figura VIII.47. Servicios del proyecto desplegados en Render.

##### d) Proceso: revisión por pares e integración continua

![Pull Request #7 del Sprint 7 (test hacia main) aprobado por Jhonny Quintana (CristhianQuintana) con «Changes approved» y 12 checks de CI en verde](../informe-corregido/evidencias-nube/captura-C310-pr7-aprobado.png)

Figura VIII.48. Pull Request #7 del Sprint 7 (ola 2) aprobado por otro integrante antes de fusionar, con los 12 checks de CI en verde, conforme al criterio 3 de la Definición de Terminado.

![Pull Request #7 fusionado en main por woshtsu tras la aprobación de CristhianQuintana, con 12 checks aprobados](../informe-corregido/evidencias-nube/captura-C310b-pr7-fusionado.png)

Figura VIII.48.a. Fusión del Pull Request #7 en main después de la aprobación.

![Historial de ejecuciones del workflow ci.yml en la pestaña Actions de GitHub](../informe-corregido/evidencias-nube/captura-C311-actions.png)

Figura VIII.49. Historial de ejecuciones de GitHub Actions (workflow ci.yml).

##### e) Indicadores 8, 9 y 10 de la lista de cotejo de la Unidad IV

- **Indicador 8 (arquitectura hexagonal, entorno de calidad y reportes):** arquitectura hexagonal por servicio (S-01 corrigió el Simulator), rama `test` con despliegue de desarrollo y reportes de ingeniería inversa, FURPS+ y OWASP (§VIII.7). **Cumple parcialmente:** hay observaciones de seguridad abiertas.
- **Indicador 9 (usuarios finales):** no hay acta de reunión con usuarios finales registrada a la fecha de corte.


- **Indicador 10 (rendimiento y métricas de ML):** métricas de ML de §VIII.1.3 (MAE 3,22 en validación y 3,85 en test), latencia y *throughput* con concurrencia (Tabla 30) y arranque en frío medido (Figura VIII.45).

#### VIII.2.4. Justificación y reconocimiento de limitaciones de herramientas (ICACIT AG-I11)

En cumplimiento con el atributo de egreso ICACIT AG-I11 (Uso de Herramientas Modernas), el equipo analizó críticamente la suite instrumental utilizada:

1. **Herramientas seleccionadas y aplicadas:** Docker Compose, Render, GitHub Pages, Prometheus, Grafana, FastAPI, Spring Boot, Go, scikit-learn y Pytest. Permitieron desplegar una arquitectura microservicial y validar hipótesis experimentales con costo monetario cero (S/ 0,00).
2. **Reconocimiento de limitaciones técnicas:**
   - **Ausencia de sensores de potencia físicos:** La imposibilidad de instrumentar unidades PDU en el laboratorio limitó la evaluación energética a estimaciones matemáticas derivadas de la CPU.
   - **Plataformas PaaS compartidas:** El uso de planes gratuitos en Render conlleva suspensión por inactividad y latencias transitorias por arranque en frío (*cold start*), lo que impide ejecutar pruebas de estrés prolongadas de grado industrial.
   - **Herramientas pesadas descartadas:** Suites avanzadas de análisis dinámico de seguridad (DAST) como OWASP ZAP o pruebas de carga distribuida en Apache JMeter se evaluaron conceptualmente pero se postergaron para etapas de preproducción.

---

### VIII.3. Resultado Resumido de Pruebas y Evaluación Experimental Comparativa

La evaluación por historia de usuario se sintetiza en la comprobación de interfaces de consulta de métricas y de inferencia:

![](../informe-corregido/evidencias/p078-img045.png)

Figura VIII.50. Evidencia de consulta y graficación de métricas de telemetría (HU-01).

![](../informe-corregido/evidencias/p079-img046.png)

Figura VIII.51. Evidencia de consulta de predicción de utilización de CPU a 15 minutos (HU-03).

#### VIII.3.1. Evaluación experimental comparativa: Baseline vs. Green AI (Experimento reproducible)

Para evaluar si el aprovisionamiento predictivo de capacidad ofrece ventajas operativas frente a un enfoque reactivo tradicional, se ejecutó el experimento comparativo formal documentado en el protocolo del PMV3 sobre el conjunto de prueba (*test set*, $n = 126$ intervalos evaluables de 5 minutos, telemetría sintética `dataset-sim-001`).

**Diseño experimental (Condiciones equivalentes):**
- **Estrategia Baseline (Reactiva):** Para el intervalo $t+15\text{ min}$, reserva una capacidad computacional equivalente a la utilización de CPU observada en el instante actual $t$, adicionando un margen de seguridad (*headroom*) $h$.
- **Estrategia Green AI (Predictiva):** Para el intervalo $t+15\text{ min}$, reserva la utilización de CPU **predicha** por el modelo Random Forest seleccionado, adicionando idéntico margen de seguridad $h$.
- **Variables evaluadas:**
  1. *Riesgo de violación de SLA (%):* Porcentaje de intervalos en los cuales la utilización real de CPU supera la capacidad reservada ($\text{CPU real} > \text{Capacidad reservada}$).
  2. *Capacidad ociosa media (pp):* Promedio de capacidad computacional reservada en exceso respecto a la carga observada.
  3. *Energía modelada (Wh):* Consumo energético acumulado estimado a través del modelo proxy lineal $P(u) = P_{idle} + (P_{max} - P_{idle}) \times u$, con $P_{max} = 600\text{ W}$ y $P_{idle} = 300\text{ W}$ (50 % de la potencia máxima teórica para el servidor HW001).

Tabla 31. Resultados experimentales consolidados por margen de seguridad (conjunto de prueba, n = 126 intervalos)

| Margen de seguridad ($h$) | Riesgo SLA Baseline (%) | Riesgo SLA Green AI (%) | Variación de riesgo ($\Delta$ SLA) | Capacidad ociosa media Baseline / Green AI (pp) | Energía modelada Baseline / Green AI (Wh) | Variación de energía modelada |
|---|---|---|---|---|---|---|
| 10 % | 15,9 % | **9,5 %** | **−6,35 pp** | 6,31 / 5,88 | 4 896 / 4 888 | −0,17 % |
| 20 % | 4,0 % | 4,0 % | 0,0 pp | 10,89 / 10,60 | 5 055 / 5 046 | −0,16 % |
| 30 % | 2,4 % | 2,4 % | 0,0 pp | 15,72 / 15,46 | 5 211 / 5 204 | −0,13 % |

El experimento evalúa 126 intervalos: los 129 del conjunto de prueba menos los 3 últimos, que no tienen el valor real a 15 minutos para comparar.

![Consola de Windows (15/11/2026): run_experiment.py con márgenes de 10, 20 y 30 % muestra el riesgo de SLA, la capacidad ociosa y la energía modelada de baseline y Green AI sobre 126 intervalos](../informe-corregido/evidencias-nube/captura-M05-experimento-sla.png)
*Figura VIII.51.a. Reejecución del experimento comparativo (`scripts/run_experiment.py`, P_max 600 W, P_idle 300 W).*

**Interpretación honesta y límites de los resultados:**
1. **Reducción de riesgo de SLA:** Con un margen de seguridad ajustado ($h = 10\,\%$), el enfoque predictivo reduce el riesgo de subaprovisionamiento de 15,9 % a 9,5 % (una reducción absoluta de 6,35 puntos porcentuales y relativa del 40,0 %, calculada con los valores sin redondear 15,87 % y 9,52 %). Esto valida la hipótesis técnica de que anticipar la demanda mitiga el riesgo de saturación de CPU cuando los márgenes operativos son estrechos.
2. **Ausencia de ahorro energético demostrado:** La diferencia en energía modelada entre ambas estrategias es inferior al 0,2 % (4 888 Wh frente a 4 896 Wh con $h = 10\,\%$). En consecuencia, **no existe evidencia empírica de ahorro energético significativo**. Se descartan las afirmaciones previas que reclamaban reducciones del 18,4 % de energía, por carecer de fundamento experimental reproducible.
3. **Validez externa acotada:** La potencia eléctrica reportada es resultado de un modelo matemático lineal y no de mediciones con vatímetros físicos.

---

#### VIII.3.2. Evaluación en múltiples sistemas operativos, plataformas y hardware restringido

Para comprobar la portabilidad del sistema, se realizaron ejecuciones en diversos entornos de desarrollo y ejecución:

Tabla 32. Pruebas de portabilidad en distintos entornos

| Dimensión de prueba | Entornos probados | Comportamiento observado | Dictamen (solo lo verificado) |
|---|---|---|---|
| Sistemas operativos | • Windows 11 con Docker Desktop (equipo de desarrollo)<br>• Contenedores Linux oficiales `python:3.12` y `golang:1.25` | El 19/11/2026 las suites de Prediction, Data Processing, Frontend, Gateway Java y Monitoring se ejecutaron en Windows, y las de Gateway Go y Simulator en contenedores Linux (Figuras VIII.38 a VIII.44). | Verificado en Windows 11 y en Linux dentro de contenedores. **No se probó** macOS ni Ubuntu nativo, por lo que no se declara portabilidad en ellos. |
| Plataformas heterogéneas | • Persistencia: SQLite y Supabase (PostgreSQL)<br>• Despliegue: Render (Linux) y GitHub Pages | Data Processing: 128 pruebas aprobadas y 8 omitidas (las omitidas requieren PostgreSQL). Servicios desplegados en Render (Figura VIII.47). | Desacoplamiento hexagonal efectivo entre dominio y adaptadores de persistencia. |
| Hardware restringido | Instancia gratuita de Render | Imagen de Prediction reducida de 2,85 GB a 510 MB; memoria en reposo de 122 a 142 MiB (medición única). Arranque en frío: primera petición entre 12,6 y 69,5 s y segunda < 0,8 s (Figura VIII.45). | Funciona en la capa gratuita con la latencia de arranque en frío documentada. |

---

#### VIII.3.3. Matriz maestra de estado de ejecución de componentes

La siguiente tabla (Tabla 33) consolida el estado auditable de los módulos del proyecto:

Tabla 33. Estado auditable de los módulos del proyecto

| Componente / Épica | Requerimiento / HU | PMV | Estado verificado | Artefacto de soporte | Alcance y límite técnico real |
|---|---|---|---|---|---|
| PoC de Machine Learning | Predicción de demanda de CPU a 15 min | PMV1 | Demostrado | `software/prediction/results/manifest.json` | Dictamen GO CON CONDICIONES. Random Forest con MAE 3,22 pp en validación y 3,85 pp en test. Datos simulados. |
| Observabilidad e ingesta | Recolección continua de telemetría a 15 s | PMV1 | Demostrado | Prometheus targets en UP; 112 pruebas en Monitoring | Recolección activa desde simulador sintético. No prueba disponibilidad anual del 100 %. |
| Pipeline ETL y limpieza | Tratamiento de brechas temporales (3,2 % nulos) | PMV1 | Demostrado | Suite Data Processing (128 aprobadas y 8 omitidas al 19/11/2026) | Interpolación lineal en brechas breves (< 1 min) e imputación por mediana. 0,0 % nulos post-tratamiento. |
| Persistencia y datos | Esquema relacional y adaptadores duales | PMV1 | Demostrado | Contratos duales SQLite y PostgreSQL / Supabase | Perfil de desarrollo SQLite con 121 tests compartidos con PostgreSQL (15/11/2026). Procedimientos en Supabase. |
| Prediction Service | API REST de inferencia de demanda | PMV2 | Demostrado | Microservicio FastAPI; 116 pruebas aprobadas al 19/11/2026 | Endpoints `/v1/predictions` y `/v1/recommendations`. Latencia mediana de 97 ms con un usuario; 1,14 s con 8 concurrentes (cuello de botella H-03, ingeniería inversa). |
| Policy/Safety Engine | Reglas de SLA y guardrails de seguridad | PMV2 | Demostrado | Módulo de políticas en Prediction; modo Recommendation-Only | Modo asistivo con `executionAllowed=false`. Umbrales CPU $\le 80\,\%$, latencia $\le 2\,000\text{ ms}$. |
| Frontend Web | Interfaz de visualización y control | PMV1–3 | Demostrado | GitHub Pages (`dev/`); 63 pruebas Node al 19/11/2026 | Interfaz HTML/JS estática (Racks, Métricas, Detalle, Flujos), tabla accesible (U-02) y etiquetas «modelada/estimada» (F-06). Sin escaneo axe/Lighthouse ni validación con sesión real (F-03 parcial). |
| Alertas operativas | Detección de saturación y caídas | PMV2 | Demostrado | `prometheus/alerts.yml` (validado con `promtool`) | 6 reglas de alerta: 4 de operación (disponibilidad y sobrecarga) y 2 de demostración. |
| Reportes estructurados | Resumen histórico descargable | PMV2–3 | Demostrado | `/reports/historical-summary` (JSON, CSV y PDF desde el Sprint 7) | PDF con la leyenda «Datos simulados; energía modelada, no medida»; desplegado en Render el 25/11/2026. |
| Control perimetral (RBAC) | Roles de seguridad en API Gateway | PMV2–3 | Demostrado en el Gateway; elusible en la nube (H-01), mitigado parcialmente | Gateway Java (19 pruebas) y Gateway Go (40 pruebas); secreto `X-Green-Gateway-Secret` | ADMIN, OPERATOR y VIEWER con validación JWT. Prediction y Data Processing siguen siendo accesibles directamente en Render; solo las rutas de decisiones exigen el secreto del Gateway (401 sin él, verificado el 25/11/2026). |
| Experimento comparativo | Aprovisionamiento reactivo vs predictivo | PMV3 | Demostrado | Manifiesto de experimento en test set ($n = 126$) | Margen 10 % reduce riesgo de SLA de 15,9 % a 9,5 % (−6,35 pp). Energía modelada −0,17 % con margen del 10 % (sin ahorro probado). |
| Decisión humana (HU-07) | Aprobar o rechazar recomendaciones con auditoría | PMV3 | Parcial (probado de forma automatizada; persistencia efímera) | Rutas `/v1/recommendations/{id}/decisions`; 16 pruebas en Prediction | Registro con usuario, rol, comentario y SHA-256; `executionAllowed=false`. En Render se guarda en SQLite efímero: la migración a Supabase no está aplicada. No existe adaptador Supabase; falta la validación con sesión real. |
| Seguridad de datos (RLS) | Políticas RLS y columna `password` en Supabase (F-01 / H-02) | PMV3 | Parcial | Capturas S11 y S12 del 12/11/2026 (estado previo) | Columna `password`: corregida según el equipo, sin evidencia adjunta aún. Políticas RLS: pendientes. |
| Sesión real en el dashboard | Validación con cuenta del equipo (F-03) | PMV3 | Parcial | Captura S13 (semana 13) | Sesión en `localStorage`; falta la validación de punta a punta con sesión real de Aprobar/Rechazar, PDF y tabla accesible. |

---

### VIII.4. Resalte de los Resultados de la Inteligencia Artificial en PMV1 y PMV2

#### VIII.4.1. Ganancia predictiva de la IA en PMV2 frente a los baselines

La incorporación de modelos de aprendizaje automático en el ecosistema Green AI se justificó por la necesidad de superar las limitaciones inherentes a las políticas estáticas y heurísticas reactivas:

1. **PMV1 (Sin componentes de IA):** El primer incremento se delimitó intencionalmente a la ingesta, normalización, observabilidad y persistencia de telemetría, operando sin algoritmos de Machine Learning. El baseline de persistencia estableció un error de referencia de $\text{MAE} = 4,61\text{ pp}$ y $\text{RMSE} = 6,39\text{ pp}$ de CPU en validación.
2. **PMV2 (Incorporación de IA supervisada):** Se integró el modelo **Random Forest Regressor** operando sobre una ventana de retardos históricos ($t-1 \dots t-15$) y variables estacionales cíclicas.
3. **Cuantificación de la ganancia predictiva:**
   - En el conjunto de validación ($n = 125$), Random Forest redujo el MAE a **3,22 puntos porcentuales de CPU**, representando una **ganancia del 30,15 % de reducción de error absoluto** respecto a la persistencia (4,61 pp) y del **13,90 % respecto a la media móvil** (3,74 pp).
   - En el conjunto de prueba independiente ($n = 129$), el modelo mantuvo un MAE de **3,85 pp** y un RMSE de **5,45 pp**.
   - En situaciones de picos de carga, el error MAE se elevó a 6,12 pp en validación y 8,45 pp en prueba. Esta variación se documenta de forma explícita como una restricción técnica que exige salvaguardas operativas.

Quedan formalmente eliminadas las referencias a mejoras del 57,7 %, valores de RMSE del 7,1 % atribuidos a XGBoost y puntajes F1 de 0,89, por carecer de base experimental en el repositorio.

#### VIII.4.2. Evaluación del costo computacional del servicio de inferencia (*Green-in-AI*)

Para asegurar que el overhead computacional del microservicio predictivo no degrade el desempeño de la infraestructura, se auditó el consumo de recursos de Prediction Service:

- **Optimización de empaquetado Docker:** Mediante un Dockerfile multi-etapa y separación de dependencias de desarrollo, la imagen de contenedor se redujo de **2,85 GB a 510 MB**.
- **Consumo de memoria RAM:** En mediciones de laboratorio en reposo, el microservicio instanciado registró un consumo de memoria de **122 MiB** (con `PYTHONOPTIMIZE=2`) y entre **133 y 142 MiB** bajo configuración estándar de ejecución.
- **Latencia de servicio:** En pruebas de lote locales, el tiempo de procesamiento se ubicó en el rango de decenas de milisegundos, operando por debajo del umbral de 2 000 ms.

Se rectifican las afirmaciones de consumos de RAM inferiores a 35 MB y latencias fijas de 45 ms, sustituyéndolas por las mediciones reproducibles documentadas.

---

### VIII.5. Discusión Académica Comparativa con los Antecedentes (Indicador 6)

Para evaluar el rigor metodológico y el aporte de Green AI en relación con el estado del arte indexado, los resultados obtenidos se contrastaron cuantitativamente con tres investigaciones científicas recientes de alto impacto:

Tabla 34. Comparación del prototipo Green AI con los antecedentes (discusión)

| Dimensión / Criterio | Prototipo Green AI | Antecedente 1: Khan et al. (2022) [1] | Antecedente 2: Ji et al. (2021) [2] | Antecedente 3: Sharma y Garg (2020) [3] | Análisis crítico y lectura honesta |
|---|---|---|---|---|---|
| **Datos y entorno evaluado** | Telemetría sintética (`dataset-sim-001`), cadencia de 5 min, un nodo y 3 días (864 registros). | Trazas reales de producción de centros de datos Bitbrains (fastStorage: 1 250 VM, 30 días; Rnd: 500 VM, 90 días, a 5 min). | Trazas de centros de datos heterogéneos reales con variables combinadas de servidores y refrigeración. | Simulación sintética mediante CloudSim (~18 millones de instancias generadas mediante algoritmos genéticos). | Green AI coincide en la cadencia de agregación (5 min) con [1], pero adolece de validación en trazas reales de producción. Los estudios [1] y [2] evalúan distribuciones de carga realistas con perturbaciones estocásticas complejas. |
| **Arquitectura de Machine Learning** | Ensamble de árboles Random Forest Regressor con retardos temporales ($t-1 \dots t-15$) y codificación cíclica. | Redes neuronales recurrentes GRU y clustering TSSAP para estimación de estados energéticos (E-states). | Red neuronal profunda multivariable y multipaso MM-GRU coordinada con scheduling de tareas. | Red neuronal artificial (ANN) de dos niveles denominada AGEN (Artificial Genetic Energy-aware Network). | Green AI prioriza modelos de bajo costo computacional (*Green-in-AI* [6], [7]), evitando el overhead de entrenamiento e inferencia de arquitecturas recurrentes profundas (GRU/BiLSTM) en hardware restringido. |
| **Desempeño predictivo obtenido** | MAE de 3,22 pp en validación y 3,85 pp en test a 15 min (−30,15 % vs persistencia). En picos, MAE sube a 6,12–8,45 pp. | GRU logró el menor RMSE frente a modelos lineales. El 87,48 % citado en la literatura corresponde a la mejora de clustering TSSAP sobre AP (§8.2 de [1]). | MM-GRU demostró capturar interacciones no lineales multivariables superando a baselines ARIMA y lineales. | Reducción de error cuadrático medio frente a heurísticas tradicionales de umbral estático. | Coincidencia en la tendencia general: el aprendizaje supervisado supera a las referencias heurísticas. No obstante, las magnitudes numéricas no son directamente comparables debido a diferencias en los datos y a que las métricas de [1] se evalúan en escalas multivariables normalizadas. |
| **Impacto energético evaluado** | Estimación matemática mediante modelo proxy lineal $P(u)$. En el experimento comparativo la diferencia de energía modelada fue de −0,17 %, −0,16 % y −0,13 % con márgenes del 10 %, 20 % y 30 % (sin ahorro demostrado). | La predicción de carga permite identificar ventanas para transición entre estados energéticos (E-states) y consolidación. | Optimización conjunta de servidores IT y sistemas de refrigeración (cooling), mejorando el factor PUE. | Reportan reducciones modeladas de consumo de −45 % bajo carga pesada y −71 % bajo carga ligera en simulación CloudSim. | Los ahorros energéticos elevados reportados en la literatura ([3] con hasta −71 %) provienen de simulaciones teóricas que asumen apagados instantáneos de servidores sin latencias de reactivación. La revisión sistemática [6] documenta que los ahorros reportados varían entre 13 % y 115 % por disparidades metodológicas. Green AI no reclama ahorro energético hasta contar con medición física. |
| **Gobernanza operativa y decisión** | Modo estricto **Recommendation-Only** (`executionAllowed = false`) con guardrails de SLA (CPU $\le 80\,\%$, latencia $\le 2\,000\text{ ms}$) y validación humana obligatoria. | Consolidación dinámica automatizada de máquinas virtuales en clúster. | Planificación y asignación autónoma de recursos combinada con control térmico. | Algoritmo autónomo de asignación y migración de tareas en tiempo real. | A diferencia de los enfoques autónomos ([1], [2], [3]), Green AI adopta una gobernanza asistiva. En el entorno universitario, salvaguardar la estabilidad de las plataformas académicas tiene prioridad sobre la optimización autónoma agresiva, evitando degradaciones de servicio por falsos positivos en picos de demanda. |

**Análisis discursivo de implicancias técnicas y de ingeniería:**

1. **Eficiencia algorítmica y principio *Green-in-AI*:** Las investigaciones de Khan et al. (2022) [1] y Ji et al. (2021) [2] demuestran que las redes neuronales recurrentes (GRU y MM-GRU) destacan en la modelización de series temporales no lineales. No obstante, estas redes imponen un footprint de memoria y un costo de cálculo apreciable. Para el contexto de laboratorios universitarios con servidores de capacidad acotada, Green AI evidenció que un ensamble de árboles como Random Forest Regressor, combinado con ingeniería de retardos temporales, provee un compromiso adecuado: reduce el error predictivo en un 30,15 % respecto a la persistencia con una latencia de inferencia contenida en decenas de milisegundos y un footprint de memoria de 122–142 MiB en reposo.
2. **Gobernanza operacional frente a control autónomo:** Frente a las propuestas de orquestación autónoma directa predominantes en la literatura ([1], [3]), Green AI formaliza un desacoplamiento estricto mediante el Policy/Safety Engine. Dado que la indisponibilidad de plataformas universitarias durante jornadas de evaluación representa un impacto crítico, el prototipo opera exclusivamente bajo la modalidad de recomendación asistiva con aprobación humana, incorporando guardrails defensivos que bloquean propuestas riesgosas o se abstienen cuando la ventana temporal es insuficiente (`INSUFFICIENT_DATA`).
3. **Modelo proxy energético lineal:** Ante la carencia de sensores físicos de distribución de potencia (PDU) instrumentados en el laboratorio, Green AI adopta transparentemente el modelo proxy lineal $P(u) = P_{idle} + (P_{max} - P_{idle}) \times u$. A diferencia de los centros de datos industriales analizados por Ji et al. [2], se reconoce explícitamente que los consumos modelados en Wh e indicadores derivados constituyen estimaciones matemáticas de primer orden y no mediciones de campo.

---

### VIII.6. Pruebas, resultados y discusión por entregable de cada PMV

Esta sección contrasta lo comprometido en cada PMV (§VII.5 y Tabla 24) con la forma en que se probó, el resultado, su interpretación y lo que falta. Las cifras de pruebas llevan fecha porque las suites crecieron: 435 aprobadas el 15/11/2026 y 492 el 19/11/2026.

#### VIII.6.1. PMV1: observabilidad, ingesta y persistencia

**Comprometido.** El PMV1 debía entregar un simulador de telemetría, recolección cada 15 segundos con Prometheus, el servicio Monitoring, el API Gateway, un frontend estático, el pipeline de limpieza, la persistencia relacional, el acceso autenticado y un modelo de referencia, correspondientes principalmente a HU-01, HU-02 y HU-15.

**Cómo se probó y qué resultó.** Se usaron pruebas automatizadas y de contrato, el estado de los objetivos de Prometheus, la visualización en Grafana y el *smoke test* de extremo a extremo. El 15/11/2026 aprobaron 112 pruebas de Monitoring, 12 del Gateway Java, 32 del Gateway Go, 121 de Data Processing (8 omitidas) y 10 del Simulator; el *smoke test* del 06/11/2026 superó 14 de 14 comprobaciones. Los objetivos figuraron en estado UP (Figura VIII.8) y la serie de referencia de 864 registros simulados estuvo completa, sin brechas ni nulos (Tabla 29). El modelo de persistencia fijó la referencia de MAE 4,61 pp.

**Discusión.** El resultado demuestra que la cadena de observabilidad funciona de forma reproducible y que el cambio entre SQLite y Supabase se resuelve con adaptadores del mismo puerto. No demuestra comportamiento con servidores físicos ni continuidad prolongada, porque los objetivos en UP son un estado instantáneo y la telemetría es sintética. Las suites actuales incluyen cambios posteriores al cierre del PMV1, así que verifican el estado vigente y no reconstruyen el de esa fecha.

**Pendiente.** Evidencia del registro de un usuario final (HU-15), restricción de las políticas RLS, prueba de carga representativa y contraste con telemetría real.

#### VIII.6.2. PMV2: predicción, recomendaciones y visualización

**Comprometido.** El PMV2 debía entregar un modelo de predicción de CPU a 15 minutos superior a los modelos de referencia, la API en FastAPI con contrato OpenAPI, el motor de políticas sin ejecución autónoma, alertas, energía modelada y el dashboard.

**Cómo se probó y qué resultó.** El modelo se comparó con partición cronológica 70/15/15, semilla 42 y pruebas contra la fuga temporal; la API y la política se verificaron con pruebas automatizadas, casos de error y el *smoke test*. Random Forest obtuvo MAE 3,22 pp en validación y 3,85 pp en prueba, con 30,15 % menos error que la persistencia y 13,90 % menos que la media móvil en validación, y una latencia media por lote de 9,46 ms en el equipo de desarrollo. Prediction aprobó 100 pruebas y el frontend 48 (15/11/2026); las seis reglas de alerta pasaron `promtool`; el historial insuficiente produjo HTTP 422.

**Discusión.** La hipótesis H1 se acepta dentro del dataset sintético: el modelo supera a las referencias y cumple la restricción de latencia. La utilidad es menor en los picos, donde el error llega a 6,12 pp en validación y 8,45 pp en prueba, precisamente cuando una recomendación sería más delicada; por ello se mantiene la supervisión humana. La latencia del servicio desplegado es otra medida: mediana de 97 ms con un usuario y 1,14 s con ocho concurrentes, con caída del rendimiento. Las alertas se validaron en sintaxis, no ante incidentes reales.

**Pendiente.** Evaluación con trazas reales, tratamiento de picos, corrección del cuello de botella de carga del modelo (H-04) y validación del dashboard con sesión real.

#### VIII.6.3. PMV3: procesos, calidad, experimentación y entregables

**Comprometido.** El PMV3 debía entregar la ingeniería inversa, el proceso de desarrollo con CI/CD, los reportes FURPS+/OWASP con re-medición, el experimento comparativo, las pruebas de rendimiento y de ML, la validación con usuarios finales con acta, y el informe, la guía, el artículo, el póster y el video con siete operaciones.

**Cómo se probó y qué resultó.** Se revisó el código en siete fases, se integró el PR #7 con revisión de otro integrante y 12 verificaciones en verde, se ejecutaron las siete suites el 19/11/2026 (492 aprobadas y 8 omitidas) y se comprobó en Render el 25/11/2026 que la identidad falsificada recibe HTTP 401. La ingeniería inversa registró 23 hallazgos. La evaluación oficial de calidad, anterior a la ola 2, dio FURPS+ 86,0 % y OWASP 83,5/100. En 126 intervalos, con margen del 10 %, el riesgo de superar la capacidad reservada bajó de 15,9 % a 9,5 %, sin diferencia con 20 % y 30 %; la energía modelada varió menos de 0,2 %.

**Discusión.** El proceso de integración y las pruebas automatizadas respaldan los cambios del Sprint 7, pero una prueba aprobada no equivale a validación en uso: la decisión humana persiste solo en SQLite efímero y no se probó de punta a punta con sesión real. El experimento apoya la predicción como ayuda para ajustar reservas estrechas, no como medida de ahorro energético. Como no hubo re-medición, no puede afirmarse cuánto mejoró la calidad con la ola 2.

**Pendiente.** Validación con usuarios finales y acta (no realizada o no documentada a la fecha de corte), políticas RLS, evidencia de la corrección de la columna `password`, adaptador Supabase para HU-07, cierre de H-01, sesión real, re-medición de calidad, artículo en inglés y video propio de la Unidad IV.

---

### VIII.7. Calidad FURPS+ y OWASP: resultados, hallazgos y correcciones

La versión oficial de la evaluación es la entregada en la semana 13, realizada sobre FURPS+ y OWASP Top 10:2025. Tras la ola 1 obtuvo 86,0 % en FURPS+ (172 de 200 puntos; 86,28 ponderado), frente a 84,0 % inicial, y 83,5 de 100 en el puntaje de seguridad OWASP, frente a 79,0. Su dictamen fue **«apto para producción con observaciones»**, con riesgo operativo medio. La matriz docente de 50 preguntas, que usa otra escala, pasó de 78,4 % a 82,4 % (206 de 250), con 68,0 % en el bloque OWASP. El dictamen corresponde a un prototipo académico con datos simulados y no elimina las observaciones abiertas.

Existe además una auditoría distinta, fechada el 19/11/2026 y ejecutada con las plantillas de la semana 14, que reportó FURPS+ 87,00 %, OWASP 86,0 estimado y «no apto para producción». No se adopta como resultado oficial ni se mezcla con las cifras anteriores; se conserva como respaldo porque sus condiciones de cierre (autorización en Supabase, servicios expuestos, *rate limiting*, sesión y trazabilidad) siguen siendo pertinentes. La ingeniería inversa, también posterior, calificó H-01 y H-02 como críticos.

Las correcciones posteriores se informan por hallazgo. No se volvió a medir ningún puntaje después de la ola 2, por lo que las cifras oficiales no incorporan esas mejoras.

Tabla 34.a. Hallazgos FURPS+ y estado de corrección al 25/11/2026

| Hallazgo | Corrección y evidencia | Estado |
|---|---|---|
| M-U07 sin guía de usuario | Guía rápida publicada (captura S05) | Corregido (ola 1) |
| M-F07 sin decisión persistente (HU-07) | Commits `41fb923`, `69da20b`, `6ed72e1`; Figuras VIII.38 y VIII.46 | Parcial: SQLite efímero, sin adaptador Supabase ni sesión real |
| M-F11 sin PDF (HU-13) | Commit `e882e67`; pruebas del reporte, Figura VIII.39 | Corregido |
| M-S01 Simulator acoplado | Commit `745fd72`; Figura VIII.42 | Corregido |
| M-U06 accesibilidad | Tabla equivalente al gráfico, commit `6ed72e1`; Figura VIII.43 | Parcial: sin escaneo axe/Lighthouse |
| M-P01 arranque en frío | Medición y precalentamiento documentado, commit `104aad5`; Figura VIII.45 (12,6–69,5 s) | Parcial: la latencia persiste |
| M-F05 MLflow sin nube | UI local (Figura VIII.1) | Parcial |
| M-F08 potencia modelada | Etiqueta «modelada/estimada», commit `6ed72e1` | Parcial: sin sensores físicos |
| M-F09 y M-F13 sesión y registro reales | Sin validación de punta a punta | Parcial |
| M-U08 operaciones en tres pasos | Sin cambio evidenciado | Pendiente |
| M-R01 errores RFC 7807 | Prediction mantiene el sobre `{code, message}` | Pendiente |
| M-R05 resistencia ante saturación | Sin re-evaluación | Pendiente |
| M-PL03 alojamiento gratuito | Limitación del plan de Render | Parcial |

Tabla 34.b. Hallazgos OWASP y estado de corrección al 25/11/2026

| Hallazgo (categoría 2025) | Corrección y evidencia | Estado |
|---|---|---|
| OW-01 políticas RLS permisivas (A01) | Verificado el 12/11/2026 (S11) | Pendiente |
| OW-02 puertos de Compose (A01) | Publicados solo en 127.0.0.1 (S29) | Pendiente (severidad baja) |
| OW-03 columna `password` (A04) | Estado previo en S12 | Corregido según el equipo, sin evidencia adjunta aún |
| OW-04 contraseñas sintéticas en Excel (A04) | El archivo sigue versionado (S30) | Pendiente |
| OW-05 sin *rate limiting* (A06) | S21 | Pendiente |
| OW-06 y OW-07 cabeceras HTTP (A02) | Commit `d24d86f`; S07, S07a y S07b | Corregido (ola 1) |
| OW-08 CDN sin SRI (A03) | Commit `d24d86f`; S08b | Corregido (ola 1) |
| OW-09 sesión en `localStorage` (A07) | S22 | Pendiente |
| OW-10 acciones de CI sin SHA (A08) | Commit `d24d86f`; S09 y S09b | Corregido (ola 1) |
| OW-11 imágenes sin digest (A08) | Solo `gateway-go` fija `@sha256` (S31) | Parcial |
| OW-12 sin auditoría de 401/403 (A09) | S23 | Pendiente |
| OW-13 condiciones excepcionales (A10) | S24 | Pendiente |

El hallazgo H-01 de la ingeniería inversa está mitigado de forma parcial: las rutas de decisiones exigen el secreto del Gateway y responden 401 sin él (commits `41fb923` y `69da20b`; Figura VIII.46), mientras que las demás rutas de Prediction y Data Processing siguen públicas. La lectura de las dos tablas es que la ola 1 cerró riesgos de configuración y cadena de suministro, y la ola 2 cerró brechas funcionales y de mantenibilidad, pero los riesgos ligados a la base de datos externa, la limitación de tasa y la auditoría de accesos permanecen. Los enlaces a los archivos de respaldo están en el Anexo F.

---

# IX. LECCIONES APRENDIDAS

### IX.1. Tratamiento temporal estricto en series de tiempo y prevención de fuga de información (*Data Leakage*)
La aplicación de particiones aleatorias (*random split*) convencionales invalida la evaluación de modelos de infraestructura temporal. Se aprendió que la partición cronológica estricta (70 % Entrenamiento, 15 % Validación, 15 % Prueba) y la construcción de ventanas deslizantes sin consultar información futura son requisitos indispensables para obtener estimaciones de error reproducibles y representativas de la operación real.

### IX.2. Gobernanza operacional mediante desacoplamiento y modo Recommendation-Only
Delegar acciones autónomas de escalado o apagado de servidores a modelos de aprendizaje automático en etapas tempranas introduce riesgos inaceptables de interrupción de servicio. El enfoque de recomendación asistiva con supervisión humana y guardrails de seguridad demostró ser la estrategia adecuada para conciliar la experimentación tecnológica con la estabilidad operativa.

### IX.3. Evaluación del costo computacional de la propia solución (*Green-in-AI*)
La optimización energética de sistemas de software debe considerar el consumo de recursos de la propia solución de monitoreo e inferencia. El empaquetado multi-etapa y la selección de arquitecturas ligeras evitaron que el gasto computacional del agente predictivo contrarreste los potenciales beneficios de gestión de la infraestructura.

---

# X. CONCLUSIONES

### X.1. Conclusiones por objetivo específico

#### Conclusión del objetivo específico 1 — Observabilidad y viabilidad técnica (PMV1)
Se integraron Simulator, Prometheus, Monitoring y API Gateway para recolectar y consultar cada 15 segundos las métricas de 50 nodos simulados distribuidos en 5 racks, con persistencia relacional en PostgreSQL (Supabase) y un perfil SQLite para desarrollo, contratos OpenAPI y autenticación. La evidencia son las pruebas automatizadas y el *smoke test* de 14 comprobaciones del 06/11/2026. La serie de referencia del benchmark (864 registros simulados de un nodo) estuvo completa, sin brechas ni nulos. Se concluye que el objetivo se alcanzó en un entorno experimental; no se demostró disponibilidad prolongada ni funcionamiento con telemetría física.

#### Conclusión del objetivo específico 2 — Predicción y recomendación explicable (PMV2)
Random Forest obtuvo en validación cronológica (n = 125) un MAE de 3,22 pp y un RMSE de 4,59 pp, con 30,15 % menos error absoluto que la persistencia y 13,90 % menos que la media móvil; en prueba (n = 129) el MAE fue 3,85 pp. El modelo se sirve por API y las recomendaciones mantienen `executionAllowed=false`. Se concluye que se logró un error menor que el de los dos modelos de referencia sobre datos sintéticos de un nodo; el error en picos (6,12 pp en validación y 8,45 pp en prueba) y la falta de datos reales impiden generalizar el resultado. La decisión humana persistente (HU-07) quedó parcial.

#### Conclusión del objetivo específico 3 — Experimentación comparativa y eficiencia (PMV3)
En 126 intervalos del conjunto de prueba, con margen del 10 %, el aprovisionamiento predictivo redujo el riesgo de superar la capacidad reservada de 15,9 % a 9,5 % y la capacidad ociosa media de 6,31 a 5,88 pp; con márgenes del 20 % y 30 % el riesgo fue igual en ambas estrategias (4,0 % y 2,4 %). La energía modelada varió −0,17 %, −0,16 % y −0,13 %. Se concluye que hubo una mejora de riesgo solo con el margen más ajustado y que no se demostró ahorro de energía: la potencia procede de un modelo lineal y no de mediciones físicas.

#### Conclusión del objetivo específico 4 — Procesos de software, calidad y entregables (PMV3)
Se ejecutaron la ingeniería inversa (23 hallazgos), la evaluación oficial FURPS+ 86,0 % y OWASP 83,5/100 tras la ola 1 («apto para producción con observaciones», semana 13), el flujo `test`→`main` con PR revisado e integración continua, y la ola 2, verificada con 492 pruebas aprobadas el 19/11/2026 y desplegada en Render el 25/11/2026. No se volvió a medir la calidad después de la ola 2. Se concluye que el objetivo se cumplió parcialmente: siguen pendientes las políticas RLS, el cierre completo de H-01, la sesión real, la validación con usuarios finales y su acta, y la corrección de la columna `password` carece todavía de evidencia adjunta. El video es el de la Unidad III y el repositorio no contiene el artículo científico en inglés.

---

### X.2. Aportes y limitaciones

#### Aportes principales
- Desacoplamiento modular mediante arquitectura hexagonal, permitiendo adaptadores intercambiables de persistencia (SQLite y PostgreSQL) y perimetrales (Java y Go).
- Trazabilidad y transparencia metodológica explícita mediante etiquetado de datos (`Procedencia: Simulado` y `Estimado`).
- Gobernanza asistiva mediante Policy/Safety Engine en modo Recommendation-Only con guardrails de SLA.
- Optimización de empaquetado multi-etapa que redujo la imagen de inferencia a 510 MB con un consumo en reposo de 122–142 MiB.

#### Limitaciones identificadas
- Evaluación sustentada exclusivamente en datos y cargas sintéticas.
- Carencia de instrumentación eléctrica de medición directa (PDU inteligentes).
- Incremento del error de predicción durante eventos de pico extremo de demanda.
- Despliegue en capa gratuita de nube pública sujeto a latencias por arranques en frío.
- Seguridad parcial: H-01 mitigado solo en las rutas de decisiones; políticas RLS «Permitir todo» pendientes (verificadas el 12/11/2026); columna `password` corregida según el equipo, sin evidencia adjunta aún; sin *rate limiting* ni auditoría de 401/403.
- Según la ingeniería inversa (H-14), el modelo se entrenó con un nodo sintético y 864 registros y se aplica a 50 nodos.
- La calidad FURPS+/OWASP no se volvió a medir después de la ola 2.
- Las decisiones HU-07 se guardan en SQLite efímero en Render y se pierden al reiniciar el servicio.
- La prueba con usuarios finales y su acta están pendientes de registro por el equipo.

### X.3. Recomendaciones

Las recomendaciones se derivan de las limitaciones anteriores y de los hallazgos de la ingeniería inversa, FURPS+ y OWASP; se ordenan por prioridad.

1. Adjuntar la evidencia de la corrección de la columna `password`, restringir las políticas RLS previendo un rol de solo lectura para los históricos (H-03), implementar el adaptador Supabase de decisiones HU-07, aplicar la migración `001_recommendation_decisions.sql` y validar el dashboard con sesión real (F-03).
2. Volver privados Prediction y Data Processing o exigir el secreto del Gateway en todas sus rutas, e implementar *rate limiting* y auditoría de 401/403 (OW-05, OW-12).
3. Realizar la validación con usuarios finales, registrar el acta y volver a medir FURPS+ y OWASP.
4. Validar el pipeline con trazas de centros de datos abiertos (Bitbrains) o mediciones reales del campus universitario.
5. Implementar el cambio aprobado CHG-001-2026 (HU-17 y HU-18): temperatura exterior satelital, PUE y energía de refrigeración modeladas (§VII.8).
6. Automatizar la ingeniería inversa y las auditorías FURPS+/OWASP en el flujo de CI para repetirlas en cada versión.
7. Instrumentar medidores de energía física mediante protocolos SNMP o IPMI para contrastar la precisión del modelo proxy $P(u)$.
8. Ampliar el experimento comparativo (HU-16) con trazas reales y barridos finos, e incorporar herramientas de análisis estático y carga (SonarQube, JMeter, OWASP ZAP) cuando el calendario lo permita.
9. Implementar la estimación de huella de carbono CO2e (HU-10) con factores de emisión oficiales verificables (fuera del alcance del periodo lectivo).
10. Explorar algoritmos de calibración y análisis de iso-SLA mediante barridos finos del margen de seguridad.

---

# REFERENCIAS BIBLIOGRÁFICAS (ISO 690-2 NUMÉRICO)

[1] KHAN, T., TIAN, W., ILAGER, S. y BUYYA, R. Workload forecasting and energy state estimation in cloud data centres: ML-centric approach. *Future Generation Computer Systems*. 2022, vol. 128, pp. 320–332. ISSN 0167-739X. DOI: 10.1016/j.future.2021.10.019.

[2] JI, K., ZHANG, F., CHI, C., SONG, P., ZHOU, B., MARAHATTA, A. y LIU, Z. A joint energy efficiency optimization scheme in data centers. *Sustainable Computing: Informatics and Systems*. 2021, vol. 32, art. 100596. ISSN 2210-5379. DOI: 10.1016/j.suscom.2021.100596.

[3] SHARMA, M. y GARG, R. AGEN: ANN based energy-efficient scheduler for cloud data centers. *Sustainable Computing: Informatics and Systems*. 2020, vol. 26, art. 100373. ISSN 2210-5379. DOI: 10.1016/j.suscom.2020.100373.

[4] MALEKLOO, M.-H., KARA, N. y EL BARACHI, M. An energy efficient and SLA compliant approach for resource allocation and consolidation in cloud computing environments. *Sustainable Computing: Informatics and Systems*. 2018, vol. 17, pp. 9–24. ISSN 2210-5379. DOI: 10.1016/j.suscom.2018.02.001.

[5] ALI, Q. I. Intelligent energy governance in solar-powered data centers: a multi-stage framework for sustainable operation and AI-driven optimization. *Discover Artificial Intelligence*. 2026, vol. 6, art. 124. DOI: 10.1007/s44163-025-00823-7.

[6] VERDECCHIA, R., SALLOU, J. y CRUZ, L. A systematic review of Green AI. *WIREs Data Mining and Knowledge Discovery*. 2023, vol. 13, art. e1507. DOI: 10.1002/widm.1507.

[7] BOLÓN-CANEDO, V., MORÁN-FERNÁNDEZ, L., CANCELA, B. y ALONSO-BETANZOS, A. A review on green artificial intelligence. *Neurocomputing*. 2024, vol. 599, art. 128096. ISSN 0925-2312. DOI: 10.1016/j.neucom.2024.128096.

[8] D'ORGEVAL, A., SHEEHAN, S., AVENAS, Q., ASSOUMOU, E. y SESSA, V. Life cycle assessment of artificial intelligence in data centers: comparative study of generative AI models, cloud architectures, and mitigation strategies. *Applied Energy*. 2026, vol. 406, art. 127288. ISSN 0306-2619. DOI: 10.1016/j.apenergy.2025.127288.

[9] CRUZES, S. Data centers in the age of AI: a tutorial survey on infrastructure, sustainability, and emerging challenges [preprint]. *TechRxiv*. 2025. DOI: 10.36227/techrxiv.176158592.23065552/v1.

[10] INTERNATIONAL ENERGY AGENCY (IEA). *Energy and AI* [en línea]. París: IEA, 2025 [consulta: 25 octubre 2026]. Disponible en: https://www.iea.org/reports/energy-and-ai

[11] INTERNATIONAL ORGANIZATION FOR STANDARDIZATION (ISO). *ISO/IEC 21031:2024 Information technology — Software Carbon Intensity (SCI) specification*. Ginebra: ISO, 2024.

[12] SCHWABER, Ken y SUTHERLAND, Jeff. *The Scrum Guide: The Definitive Guide to Scrum: The Rules of the Game* [en línea]. Noviembre 2020 [consulta: 15 septiembre 2026]. Disponible en: https://scrumguides.org/scrum-guide.html

[13] KREUZBERGER, Dominik, KÜHL, Niklas y HIRSCHL, Sebastian. Machine Learning Operations (MLOps): Overview, Definition, and Architecture. *IEEE Access*. 2023, vol. 11, pp. 31866–31879. ISSN 2169-3536. DOI: 10.1109/ACCESS.2023.3262138.

[14] ARIAS CHÁVEZ, Dennis. *Manual para citar y referenciar fuentes en textos de ingeniería según la norma ISO 690-2*. 1.a ed. Huancayo: Universidad Continental, Fondo Editorial, 2019. 83 p. ISBN 978-612-4443-04-6.

[15] UPTIME INSTITUTE. *Global Data Center Survey 2024* [en línea]. Nueva York: Uptime Institute, 2024. Disponible en: https://uptimeinstitute.com/resources/research-and-reports/uptime-institute-global-data-center-survey-results-2024

[16] NASA LANGLEY RESEARCH CENTER. *POWER: Prediction Of Worldwide Energy Resources* [en línea]. Disponible en: https://power.larc.nasa.gov/

[17] BELOGLAZOV, A., ABAWAJY, J. y BUYYA, R. Energy-aware resource allocation heuristics for efficient management of data centers for Cloud computing. *Future Generation Computer Systems*. 2012, vol. 28, no. 5, pp. 755–768. DOI: 10.1016/j.future.2011.04.017.

---

# ANEXOS

### Anexo A. Enlaces oficiales, repositorios y servicios desplegados en la nube

* **Repositorio oficial monorepo del proyecto:** https://github.com/woshtsu/green-ai-workspace-cld
* **Frontend web de desarrollo desplegado (GitHub Pages):** https://woshtsu.github.io/green-ai-workspace-cld/dev/
* **API Gateway perimetral desplegado (Render):** https://green-ai-gateway-dev.onrender.com
* **Video demostrativo del producto (Google Drive; es el mismo video entregado en la Unidad III, sin cambios para la Unidad IV):** https://drive.google.com/drive/folders/16ttIT6vfV2NXIxz0k5bjwtlNyJETCkQj?usp=drive_link

* **Póster científico del proyecto (Unidad IV):** incluido en el Anexo H.

* **Consulta con el experto temático (archivo en Google Drive):**
  https://drive.google.com/file/d/1bRDtlPNSknHKYgtX5wHdiWbGDrtZlgeG/view?usp=drive_link

![](../informe-corregido/evidencias/p094-img047.png)

Figura A.1. Fotografía tomada con el experto temático de infraestructura durante la consulta de requerimientos. No constituye evidencia de validación con usuarios finales, que sigue pendiente.

* **Repositorios de componentes de software del monorepo:**

● Microservicio Prediction Service e Inteligencia Artificial:
https://github.com/woshtsu/green-ai-workspace-cld/tree/main/software/prediction

![](../informe-corregido/evidencias/p095-img048.png)

Figura A.2. Repositorio de código fuente del microservicio Prediction Service.

● Microservicio Data Processing Service:
https://github.com/woshtsu/green-ai-workspace-cld/tree/main/software/data-processing

![](../informe-corregido/evidencias/p095-img049.png)

Figura A.3. Repositorio de código fuente del microservicio Data Processing Service.

● Microservicio Monitoring Service:
https://github.com/woshtsu/green-ai-workspace-cld/tree/main/software/monitoring

![](../informe-corregido/evidencias/p096-img050.png)

Figura A.4. Repositorio de código fuente del microservicio Monitoring Service.

● Microservicio API Gateway:
https://github.com/woshtsu/green-ai-workspace-cld/tree/main/software/gateway

![](../informe-corregido/evidencias/p096-img051.png)

Figura A.5. Repositorio de código fuente del microservicio API Gateway.

● Frontend Web Application:
https://github.com/woshtsu/green-ai-workspace-cld/tree/main/software/frontend

![](../informe-corregido/evidencias/p097-img052.png)

Figura A.6. Repositorio de código fuente de la aplicación frontend web.

● Simulador de Workloads de Telemetría:
https://github.com/woshtsu/green-ai-workspace-cld/tree/main/software/simulator

![](../informe-corregido/evidencias/p097-img053.png)

Figura A.7. Repositorio de código fuente del simulador de infraestructura.

* **Microservicios publicados en la nube pública de Render:**
  - Data Processing Service: `https://green-ai-data-processing-dev.onrender.com`
  - API Gateway perimetral: `https://green-ai-gateway-dev.onrender.com`
  - Monitoring Service: `https://green-ai-monitoring-dev.onrender.com`
  - Simulator Service: `https://green-ai-simulator-dev.onrender.com`
  - Prediction Service: `https://green-ai-prediction-dev-zxly.onrender.com`

![](../informe-corregido/evidencias/p098-img054.png)

Figura A.8. Panel de servicios activos en la plataforma en la nube Render.

* **Tablero Ágil de Gestión del Proyecto (Trello Oficial):**
  https://trello.com/b/PL8uQ4rF/green-ai-para-centros-de-datos-universitarios

![](../informe-corregido/evidencias/p051-img019.png)

Figura A.9. Tablero Kanban de seguimiento ágil del proyecto en el espacio de trabajo oficial.

---

### Anexo B. Script de generación de datos sintéticos de prueba

El script es histórico y genera una columna password con datos sintéticos que no debe cargarse en la base de datos.

A continuación se transcribe el código Python completo utilizado para la generación de datos de prueba para las tablas `usuario`, `hardware` y `logs` en PostgreSQL / Supabase y SQLite:

```python
from datetime import datetime, timedelta
import numpy as np
import pandas as pd

NUM_LOGS = 100000
NUM_SERVIDORES = 50
NUM_USUARIOS = 10

# Listas ampliadas para 2 nombres y 2 apellidos
primeros_nombres = ['Carlos', 'Ana', 'Luis', 'María', 'Javier', 'Elena', 'Diego', 'Sofia', 'Mateo', 'Lucía']
segundos_nombres = ['Alberto', 'Isabel', 'Enrique', 'Fernanda', 'Alexander', 'Beatriz', 'Andrés', 'Camila', 'Gabriel', 'Valeria']
primeros_apellidos = ['García', 'Rodríguez', 'López', 'Martínez', 'González', 'Pérez', 'Sánchez', 'Romero', 'Torres', 'Flores']
segundos_apellidos = ['Benítez', 'Vargas', 'Castro', 'Ríos', 'Mendoza', 'Aguilar', 'Navarro', 'Delgado', 'Morales', 'Paredes']

# 1. Tabla Usuarios (US001, US002, ...)
usuarios_ids = [f'US{i+1:03d}' for i in range(NUM_USUARIOS)]
usuarios_list = []
for i, usr_id in enumerate(usuarios_ids):
    p_nombre = primeros_nombres[i % len(primeros_nombres)]
    s_nombre = segundos_nombres[i % len(segundos_nombres)]
    p_apellido = primeros_apellidos[i % len(primeros_apellidos)]
    s_apellido = segundos_apellidos[i % len(segundos_apellidos)]
    nombre_completo = f"{p_nombre} {s_nombre} {p_apellido} {s_apellido}"
    usuarios_list.append({
        'usuario_id': usr_id,
        'nombre_completo': nombre_completo,
        'email': f'{p_nombre.lower()}.{p_apellido.lower()}@greenai.com',
        'password': f'Admin123!{i+1}',
        'password_hash': '$2b$12$eImiTXuWVxfM37uY4JANjO7x1R5n5YfJ8e8oE4h7x9k8j7h6g5f4d',
        'rol': 'ADMINISTRADOR' if i == 0 else 'OPERADOR',
        'fecha_creacion': datetime.now() - timedelta(days=30)
    })
df_usuarios = pd.DataFrame(usuarios_list)

# 2. Tabla Hardware
hardware_ids = [f'HW{i+1:03d}' for i in range(NUM_SERVIDORES)]
hardware_list = []
assigned_users_for_hw = np.random.choice(usuarios_ids, size=NUM_SERVIDORES)
for i, hw_id in enumerate(hardware_ids):
    hardware_list.append({
        'hardware_id': hw_id,
        'usuario_id': assigned_users_for_hw[i],
        'hostname': f'srv-green-{i+1:03d}',
        'ip_address': f'10.0.1.{10+i}',
        'cpu_cores': int(np.random.choice([16, 32, 64])),
        'ram_gb': float(np.random.choice([32, 64, 128])),
        'max_watts': float(np.random.choice([450.0, 600.0, 800.0])),
        'ubicacion_rack': f'Rack-{(i//10)+1:02d}',
        'estado': 'activo',
        'fecha_registro': datetime.now() - timedelta(days=60)
    })
df_hardware = pd.DataFrame(hardware_list)
hw_watts_map = df_hardware.set_index('hardware_id')['max_watts'].to_dict()

# 3. Tabla Logs
assigned_hw = np.random.choice(hardware_ids, size=NUM_LOGS)
time_array = np.linspace(0, 100, NUM_LOGS)
cpu_base = 50.0 + 30.0 * np.sin(time_array) + np.random.normal(0, 10, NUM_LOGS)
cpu_utilization = np.clip(cpu_base, 5.0, 99.0)
ram_utilization = np.clip(cpu_utilization * np.random.uniform(0.7, 1.1, size=NUM_LOGS), 10.0, 95.0)
max_watts_array = np.array([hw_watts_map[hw] for hw in assigned_hw])
energia_watts = np.round((cpu_utilization / 100.0) * max_watts_array * np.random.uniform(0.85, 1.12, size=NUM_LOGS), 2)
temperatura = np.round(22.0 + (cpu_utilization * 0.45) + np.random.normal(0, 1.5, size=NUM_LOGS), 2)
prediccion_watts = np.round(energia_watts * np.random.uniform(0.96, 1.02, size=NUM_LOGS), 2)
start_time = datetime.now() - timedelta(minutes=NUM_LOGS)
log_ids_formatted = [f'LOG{i+1:06d}' for i in range(NUM_LOGS)]

df_logs = pd.DataFrame({
    'log_id': log_ids_formatted,
    'hardware_id': assigned_hw,
    'timestamp': [start_time + timedelta(minutes=i) for i in range(NUM_LOGS)],
    'cpu_utilization_pct': np.round(cpu_utilization, 2),
    'ram_utilization_pct': np.round(ram_utilization, 2),
    'temperatura_celsius': temperatura,
    'energia_watts': energia_watts,
    'prediccion_watts': prediccion_watts,
    'accion_recomendada': np.where(cpu_utilization > 80.0, 'Reducir Frecuencia', 'Optimo'),
    'cumple_sla': cpu_utilization < 85.0
})

# Exportar archivos CSV
df_usuarios.to_csv('tabla_usuarios.csv', index=False, encoding='utf-8-sig')
df_hardware.to_csv('tabla_hardware.csv', index=False, encoding='utf-8-sig')
df_logs.to_csv('tabla_logs.csv', index=False, encoding='utf-8-sig')
```

### Anexo C. Observaciones del docente y su atención
#### 1. Análisis del problema
**Observación: Árbol de problemas**

Se requiere incorporar, al finalizar el apartado de Análisis del Problema, el gráfico correspondiente al árbol de problemas. Este deberá representar de manera clara y jerárquica las causas y los efectos asociados al problema central, estableciendo relaciones causales coherentes y fundamentadas en datos concretos del proyecto.

#### 2. Competencias profesionales (parcialmente)
**Observación: Incorporación de la retroalimentación de la sesión anterior**

**2.1. Competencia: El Ingeniero y la Sociedad**

El desarrollo de esta competencia se encuentra incompleto. Se requiere ampliar y detallar todos los aspectos evaluados, asegurando que el contenido responda íntegramente a los criterios establecidos y a las observaciones formuladas por el docente.

**2.2. Competencia: Uso de Herramientas Modernas**

El desarrollo de esta competencia se encuentra incompleto. Se requiere integrar y fortalecer los contenidos correspondientes, incorporando las observaciones y recomendaciones proporcionadas previamente, de manera que se evidencie adecuadamente el desarrollo de las competencias profesionales.

#### 3. Historias de usuario, diseño de ingeniería y presentación de tablas (parcialmente)
**3.1. Criterios de aceptación de las historias de usuario**

Se requiere incorporar los criterios de aceptación directamente en el cuadro de historias de usuario, de modo que cada historia presente las condiciones necesarias para verificar el cumplimiento de sus funcionalidades y requisitos.

**3.2. Diseño de ingeniería**

Se debe revisar, completar e integrar adecuadamente el diseño de ingeniería dentro del informe, garantizando su coherencia con los requerimientos, la arquitectura y los componentes desarrollados en el proyecto.

**3.3. Numeración de tablas**

Se requiere establecer una numeración formal, correlativa y uniforme para todas las tablas del documento, utilizando la denominación estándar: *Tabla 1, Tabla 2, Tabla 3*, y así sucesivamente.

#### 4. Cronograma y plazos académicos (parcialmente)
**4.1. Tabla de trazabilidad de hitos**

Se identificó que la planificación contempla actividades e hitos programados hasta el 12 de diciembre de 2026, pese a que el periodo lectivo culmina a finales de noviembre. Se requiere revisar, recortar y reajustar las fechas para garantizar su correspondencia con el calendario académico.

**4.2. Cronograma general del proyecto**

Se debe reprogramar el cronograma general, asegurando que las actividades, entregables e hitos previstos se desarrollen dentro del periodo lectivo establecido por la universidad.

#### 5. Pruebas y validación de la solución
**5.1. Agrupación de pruebas por Producto Mínimo Viable (PMV)**

Se requiere organizar y clasificar las pruebas de acuerdo con el PMV al que pertenecen, identificando explícitamente las historias de usuario evaluadas en cada fase.

**5.2. Identificación y vinculación de las pruebas**

Cada prueba deberá contar con un rótulo que permita establecer su relación directa con el enunciado de la historia de usuario correspondiente y con la prueba de concepto desarrollada previamente.

**5.3. Organización según criterios de aceptación**

Se requiere estructurar las pruebas en función de los criterios de aceptación definidos para cada historia de usuario, de manera que cualquier evaluador pueda comprobar el cumplimiento de los requisitos y validar la implementación de las funcionalidades.

#### 6. Discusión de resultados
**Observación: Comparación con el marco teórico y los antecedentes**

Se requiere desarrollar la discusión de resultados mediante un análisis comparativo entre los resultados obtenidos durante la implementación y evaluación de los PMV y los antecedentes científicos presentados en el marco teórico.

La discusión deberá identificar y explicar las similitudes y diferencias entre los resultados del proyecto y los hallazgos de las investigaciones consultadas.

#### 7. Referencias bibliográficas, video de sustentación y tablero de gestión (parcialmente)
**7.1. Normalización de citas y referencias bibliográficas**

Se requiere adecuar las citas y referencias bibliográficas a la norma ISO exigida por la universidad, garantizando uniformidad, consistencia y cumplimiento de los criterios de presentación académica.

**7.2. Video de sustentación**

El video de sustentación deberá incorporar los rótulos y seguir el guion establecido en la lista de cotejo correspondiente. No será suficiente presentar únicamente un video breve de un minuto; se deberá desarrollar la demostración conforme a los requisitos de evaluación establecidos.

**7.3. Actualización y organización del tablero Jira/Trello**

Se observó que el tablero de gestión presenta únicamente una historia de usuario en estado terminado.

Se requiere actualizar y organizar las historias de usuario de acuerdo con su estado real de avance, diferenciando claramente las actividades terminadas de aquellas que se encuentran en proceso.

Asimismo, cada historia deberá contar con evidencias desagregadas que permitan verificar su implementación y seguimiento.

Finalmente, se deberá incorporar en cada historia de usuario el código correspondiente al Producto Mínimo Viable al que pertenece, utilizando una nomenclatura uniforme, por ejemplo: PMV1-HU01.

Tabla 35. Atención de las observaciones del docente

| Observación | Sección del informe donde se atiende | Estado |
|---|---|---|
| 1. Árbol de problemas | §1.1 (diagrama de Ishikawa, Tabla 1; árbol de problemas, Figura 1) | Atendida |
| 2.1 Competencia El Ingeniero y la Sociedad | Capítulo III, apartados a a f | Atendida |
| 2.2 Competencia Uso de Herramientas Modernas | Capítulo V | Atendida |
| 3.1 Criterios de aceptación en el cuadro de HU | §VI.1, historias de usuario por épica y PMV (Given-When-Then) | Atendida |
| 3.2 Diseño de ingeniería | Capítulo VI (requerimientos, base de datos, arquitectura) | Atendida |
| 3.3 Numeración de tablas | Todo el documento (Tablas 1 a 35, con subtablas 3.a-3.d y 8.0-8.47, entre otras) | Atendida |
| 4.1 Tabla de trazabilidad de hitos | §VII.5.5, Tabla 24 (fechas hasta el 30/11/2026) | Atendida |
| 4.2 Cronograma general | §VII.5 y Gantt planificado y ejecutado | Atendida |
| 5.1 a 5.3 Pruebas por PMV, vinculadas a HU y criterios de aceptación | §VIII.2 (Tablas 28 y 30) y §VIII.6 | Atendida parcialmente: capturas insertadas y verificaciones del Sprint 7 ejecutadas; pendientes la validación con usuarios finales, F-01 (RLS) y F-03 (sesión real) |
| 6. Discusión con el marco teórico y antecedentes | §VIII.5, Tabla 34 | Atendida |
| 7.1 Citas y referencias ISO | Referencias bibliográficas (ISO 690-2 numérico), según la norma ISO 690-2 [14] | Atendida |
| 7.2 Video de sustentación | Anexo A | Atendida parcialmente: video publicado (es el de la Unidad III); no se verificó contra la lista de cotejo de la Unidad IV |
| 7.3 Tablero Trello (estado real, evidencias, PMVn-HUxx) | §VII.6 | Atendida parcialmente: capturas insertadas; el checklist de la DoD no es visible |

### Anexo D. Correspondencia con la plantilla del informe final (semana 14)

Tabla D.1. Ubicación de cada apartado de la plantilla del docente en este informe

| Apartado de la plantilla | Sección de este informe |
|---|---|
| Resumen ejecutivo (≤ 250 palabras), ODS y palabras clave | Resumen ejecutivo y Abstract |
| Introducción: antecedentes | Antecedentes (tras el Capítulo III), §1.1 |
| Identificación y formulación del problema | §1.1 |
| Marco teórico | Capítulo II (conocimientos de ingeniería) y antecedentes |
| Objetivos (general y específicos por PMV) | §1.2 |
| Conocimientos de ingeniería aplicados | Capítulo II |
| Ingeniero y sociedad | Capítulo III |
| Metodología y aportes por PMV | Capítulo IV |
| Herramientas modernas | Capítulo V |
| Diseño de ingeniería (requerimientos, BD, arquitectura, código) | Capítulo VI y Anexo A |
| Gestión del proyecto (Gantt y tablero) | Capítulo VII |
| Pruebas, resultados y discusión | Capítulo VIII (PMV3 en §VIII.2.3) |
| Lecciones aprendidas y conclusiones | Capítulos IX y X |
| Gestión de cambios del congreso (CHG-001-2026) | §VII.8 |
| Anexos (video, GitHub, experto, evidencias, congreso) | Anexos A a E |
| Pruebas y discusión por PMV; calidad y correcciones | §VIII.6 y §VIII.7 |
| Respaldo de calidad, adaptadores y póster | Anexos F, G y H |

Tabla D.2. Trazabilidad de las siete competencias transversales y específicas del sílabo

| Competencia (sílabo) | Tipo | Evidencia en el informe | Brecha declarada |
|---|---|---|---|
| Conocimientos de Ingeniería | Transversal | Capítulo II; §VIII.1 | Sin factor de emisión aplicado ni potencia medida |
| Medioambiente y Sostenibilidad | Transversal | §III.c; ODS (§1.2); estimación de energía y emisiones (§II.b) | Balance energético neto no medido; sin ahorro de energía demostrado |
| El Ingeniero y la Sociedad | Transversal | Capítulo III; §VII.2.4 | Accesibilidad sin escaneo; políticas RLS pendientes; sin validación con usuarios finales |
| Gestión de Proyectos | Transversal | Capítulo VII, incluidas §VII.7 y §VII.8 | Cambio CHG-001-2026 no implementado; evidencias de ceremonias incompletas |
| Diseño y Desarrollo de Soluciones | Específica | §VIII.1; §VI.3; Anexo G | Sin trazas reales; sin adaptador Supabase para HU-07 |
| Análisis de Problemas | Específica | §1.1: Ishikawa, árbol de problemas y análisis del dataset; §1.2 | Causas sin priorización cuantitativa; sin validación con usuarios finales |
| Uso de Herramientas Modernas | Específica | Capítulo V; §VIII.2.4; Figuras VIII.1 y VIII.3 | MLflow solo local; sin JMeter ni OWASP ZAP |

### Anexo E. Evidencia de participación en el Congreso de Ingeniería

![](evidencias/foto-congreso-ricardo-porras.jpg){width=60%}

Figura E.1. Ricardo Porras Veli siguiendo en modalidad virtual (Zoom) la transmisión del VIII Congreso Internacional de Ingeniería y Arquitectura.

![](evidencias/congreso-evidencias-collage.jpg)

Figura E.2. Evidencias del equipo siguiendo la transmisión del VIII Congreso Internacional de Ingeniería y Arquitectura (Zoom, «Universidad Continental Eventos 4») desde aulas de la universidad, 19/11/2026; en la imagen central inferior se proyecta la ponencia «Tecnología Espacial al Servicio de las Ciudades» del Ing. Alejandro M. Martínez.

### Anexo F. Archivos de respaldo de calidad y seguridad

- [Informe FURPS+ y OWASP de la semana 13 (versión oficial)](https://github.com/woshtsu/green-ai-workspace-cld/blob/main/entregables/semana13/semana13-calidad-furps-owasp.md)
- [Reclasificación a OWASP Top 10:2025](https://github.com/woshtsu/green-ai-workspace-cld/blob/main/docs/calidad/08_reclasificacion_owasp_2025.md)
- [Auditorías 01–08](https://github.com/woshtsu/green-ai-workspace-cld/tree/main/docs/calidad)
- [Matriz en Excel](https://github.com/woshtsu/green-ai-workspace-cld/blob/main/exportados/semana13/MODELO-FURPSPLUS-Green-AI.xlsx)
- [Mapa de evidencias](https://github.com/woshtsu/green-ai-workspace-cld/blob/main/docs/evidencias/semana13-mapa-evidencias.md) y [capturas](https://github.com/woshtsu/green-ai-workspace-cld/tree/main/entregables/semana13/evidencias)
- [Ingeniería inversa](https://github.com/woshtsu/green-ai-workspace-cld/blob/main/guias/semana14/ingenieria-inversa/docs/ingenieria_inversa.md)
- [Auditoría distinta del 19/11/2026 (no oficial)](https://github.com/woshtsu/green-ai-workspace-cld/blob/main/guias/semana14/FURPS%2B%20Y%20OWASP/Ejecuciones/08_Auditoria_Final.md)
- [Guía de corrección en Supabase (procedimiento, no evidencia de ejecución)](https://github.com/woshtsu/green-ai-workspace-cld/blob/main/docs/operacion/despliegue-ola2-secreto-y-supabase.md)
- Commits: [ola 1](https://github.com/woshtsu/green-ai-workspace-cld/commit/d24d86f), [HU-07](https://github.com/woshtsu/green-ai-workspace-cld/commit/41fb923), [Gateway](https://github.com/woshtsu/green-ai-workspace-cld/commit/69da20b), [PDF](https://github.com/woshtsu/green-ai-workspace-cld/commit/e882e67), [frontend](https://github.com/woshtsu/green-ai-workspace-cld/commit/6ed72e1), [Simulator](https://github.com/woshtsu/green-ai-workspace-cld/commit/745fd72), [arranque en frío](https://github.com/woshtsu/green-ai-workspace-cld/commit/104aad5)
- [Captura del rechazo 401 en Render, 25/11/2026](https://github.com/woshtsu/green-ai-workspace-cld/blob/test/entregables/semana15/evidencias/captura-S15-ola2-render-401.png)

### Anexo G. Adaptadores de persistencia Supabase y SQLite (rama `main`)

| Elemento | Clase o función | Enlace |
|---|---|---|
| Puerto de históricos | `HistoricalLogsSource` | [línea 5](https://github.com/woshtsu/green-ai-workspace-cld/blob/main/software/data-processing/domain/ports/historical_logs_source.py#L5) |
| Históricos en Supabase (PostgREST) | `SupabaseHistoricalLogsAdapter` | [línea 17](https://github.com/woshtsu/green-ai-workspace-cld/blob/main/software/data-processing/infrastructure/adapters/input/supabase_historical_logs_adapter.py#L17) |
| Históricos en SQLite | `SqliteHistoricalLogsAdapter` | [línea 22](https://github.com/woshtsu/green-ai-workspace-cld/blob/main/software/data-processing/infrastructure/adapters/input/sqlite_historical_logs_adapter.py#L22) |
| Selección por configuración | `historical_source` | [línea 8](https://github.com/woshtsu/green-ai-workspace-cld/blob/main/software/data-processing/infrastructure/historical_sources.py#L8) |
| Puerto de decisiones HU-07 | `DecisionRepository` | [línea 46](https://github.com/woshtsu/green-ai-workspace-cld/blob/main/software/prediction/src/decisions/domain/decision.py#L46) |
| Decisiones en SQLite | `SqliteDecisionRepository` | [línea 30](https://github.com/woshtsu/green-ai-workspace-cld/blob/main/software/prediction/src/decisions/adapters/sqlite_repository.py#L30) |
| Migración para Supabase, no aplicada | `recommendation_decisions` | [SQL](https://github.com/woshtsu/green-ai-workspace-cld/blob/main/software/prediction/migrations/001_recommendation_decisions.sql) |

**Pendiente:** no existe un adaptador Supabase para las decisiones HU-07. La migración SQL no sustituye al adaptador y no está aplicada.

### Anexo H. Póster científico

![](../../exportados/semana15/poster-green-ai.png){width=85%}

Figura H.1. Póster científico del proyecto Green AI (Unidad IV).
