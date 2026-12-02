# Reporte de cumplimiento ICACIT 2025 — Informe final de la Unidad IV (corte 30/11/2026)

| Campo | Detalle |
|---|---|
| Proyecto | Green AI: sistema de monitoreo y predicción de demanda computacional para apoyar la gestión eficiente de recursos en entornos universitarios |
| Docente | Jorge Alfredo Guevara Jiménez · Taller de Proyectos 1 · NRC 30170 |
| Documento evaluado | `entregables/semana15/informe-unidad-IV.md` (3537 líneas; última modificación: commit `9e2d172`, 26/11/2026) |
| Reporte anterior | `entregables/semana15/reporte-icacit.md` (26/11/2026) |
| Prompt aplicado | El del docente: reporte de cumplimiento de los atributos del graduado ICACIT 2025 (transversales: Conocimientos de Ingeniería, Medioambiente y Sostenibilidad, El Ingeniero y la Sociedad, Gestión de Proyectos; específicas: Diseño y Desarrollo de Soluciones, Análisis de Problemas, Uso de Herramientas Modernas), con hallazgos y mejoras por atributo y sección recomendada |
| Naturaleza | **Autoevaluación asistida por IA (Claude, de Anthropic). No es un dictamen oficial de ICACIT ni del docente** |

## 0. Método y límites

- Escala: *Satisfactorio* (evidencia suficiente y consistente), *Parcial* (incompleta, no verificable o contradicha en puntos centrales), *No cumple* (sin evidencia).
- Se leyó el Markdown completo, se contrastó con el repositorio (adaptadores Supabase y SQLite, configuración de Prediction, enlaces del Anexo G en `origin/main`) y se inspeccionó la barra de direcciones de 61 capturas de navegador. «L123» = línea del Markdown.
- No se reejecutaron pruebas ni se abrieron Render, Supabase, Trello ni el video. El Word y el PDF de `exportados/semana15/` son del 25/11 y anteriores a las correcciones.
- **Hecho clave:** el texto del informe no cambió desde el 26/11; por eso los dictámenes se mantienen. Lo nuevo es la verificación de los apuntes del docente (§3) y el póster con capturas de los tres PMV (Anexo H).

## 1. Matriz de cumplimiento

| # | Atributo | Tipo | 26/11 | **30/11** | Síntesis |
|---|---|---|---|---|---|
| 1 | Conocimientos de Ingeniería | Transversal | Parcial | **Parcial** | Base matemática y de software sólida; el dataset y las variables del modelo contradicen el repositorio |
| 2 | Análisis de Problemas | Específica | Parcial | **Parcial** | Análisis estructurado; sin evidencia primaria, sin PE4 y sin criterio de falsos positivos |
| 3 | Diseño y Desarrollo de Soluciones | Específica | Parcial | **Parcial** | Wireframes y prototipos por PMV completos; p95 de 3,5 s frente a RNF-02 (< 2 s), HU-07 parcial, sin usuarios finales |
| 4 | Uso de Herramientas Modernas | Específica | Satisfactorio | **Satisfactorio (en riesgo)** | 47 matrices ponderadas; faltan herramientas de apoyo y hay versiones contradictorias |
| 5 | El Ingeniero y la Sociedad | Transversal | Parcial | **Parcial** | Estado legal honesto; RLS abierta, `password` sin evidencia, sin ética de IA |
| 6 | Medioambiente y Sostenibilidad | Transversal | Parcial | **Parcial** | Honestidad ambiental; sin CO2e, balance neto ni tabla ODS → indicador |
| 7 | Gestión de Proyectos | Transversal | Parcial | **Parcial** | Gestión amplia; Gantt con corte 11/11 y sin % de avance por PMV |

## 2. Hallazgos y mejoras por atributo

«Agente» = se corrige en el texto sin datos nuevos; «Equipo» = requiere capturas, acta, datos reales o validación.

### 2.1 Conocimientos de Ingeniería — Parcial

| Hallazgo | Mejora | Prioridad | Sección | Quién |
|---|---|---|---|---|
| L2293, Tabla 29 (L2497–2506), L2489–2495 y Tabla 34 (L2990) declaran 80 640 muestras cada 15 s; `sample_dataset.json` tiene 864 registros cada 5 min de un nodo (01–03/09/2026) | Corregir con los datos del repositorio | Alta | §VIII.1.3, §VIII.2.1.d, Tabla 34 | Agente |
| Variables del modelo inconsistentes (L230–231, L2295, L2962, L2991); `config.yaml`: retardos 1–3 de CPU y ventanas de 15 y 30 min | Unificar | Alta | §II.a, §VIII.4.1 | Agente |
| P_idle 300 W y P_max 600 W sin fuente ni sensibilidad (L2894) | Rotular como supuestos y añadir sensibilidad | Media | §VIII.3.1, §II.b | Agente (fuente: Equipo) |
| Sin matriz conocimiento → decisión de diseño → evidencia | Añadirla | Media | Final del Cap. II | Agente |
| No se define cómo medir falsos positivos | Párrafo de método (§3, apunte 14) | Media | §II.a | Agente |

### 2.2 Análisis de Problemas — Parcial

| Hallazgo | Mejora | Prioridad | Sección | Quién |
|---|---|---|---|---|
| OE4 sin PE4 (L186–188); OE3 dice «consumo energético físico» (L200) aunque la energía es modelada | Añadir PE4, quitar «físico», responder PE3 en §X.1 | Alta | §1.1, §1.2, §X.1 | Agente |
| Causas sin priorizar ni enlazar con RF/HU | Tabla causa → prioridad (juicio del equipo) → RF/HU | Alta | §1.1 | Agente |
| Sin evidencia primaria del problema; la Figura A.1 no es validación | Observación o entrevista real con acta | Media | §1.1, Anexo A | Equipo |
| [4], [5], [8], [9] no citadas; [14] solo en el Anexo C | Citar o retirar; ordenar por aparición | Media | Antecedentes, §IV | Agente |

### 2.3 Diseño y Desarrollo de Soluciones — Parcial

| Hallazgo | Mejora | Prioridad | Sección | Quién |
|---|---|---|---|---|
| RNF-02 y HU-03 exigen p95 < 2 s; la carga dio 3,5 s (L2731) y HU-03 sigue «Aprobado» (L2419) | Tabla de verificación RNF-01 a RNF-09; HU-03 «Parcial» en la nube | Alta | §VIII.2.3, Tabla 28 | Agente |
| La conexión Python ↔ Supabase solo se menciona (L288, L1672, L1791) | Explicar el mecanismo con diagrama (§3, apunte 7) | Alta | §VI.3 | Agente |
| L2768 y L2942 atribuyen la latencia a H-03 (es H-04); L403 afirma límites de memoria no hallados; Tabla 27 (L2366) atribuye «límites de tasa» al Gateway Go | Corregir | Media | §VIII.2.3, §III.f, Tabla 27 | Agente |
| Figuras VIII.12–14 rotuladas como tablas de PostgreSQL; son hojas de cálculo sintéticas | Rotular correctamente | Media | §VIII.2.1.d | Agente |
| Sin usuarios finales; HU-07 en SQLite efímero; F-03 parcial | Prueba con usuarios y acta; adaptador Supabase de HU-07 | Alta / Media | §VIII.2.3, Anexo G | Equipo |

### 2.4 Uso de Herramientas Modernas — Satisfactorio (en riesgo)

| Hallazgo | Mejora | Prioridad | Sección | Quién |
|---|---|---|---|---|
| Versiones contradictorias: Spring Boot 3.x / 3.3 y Go 1.22 (L509, L2039) frente a 4.1.1 y 1.25 (L511, L539) | Unificar | Alta | §V.1, §VII.4.3 | Agente |
| Sin ponderar: WhatsApp, Google Meet, Google Drive, Zoom, hojas de cálculo, DevTools y `curl` | Tabla 8.48 de herramientas de apoyo («puntajes sin validar») | Alta | §V.1 | Agente (puntajes: Equipo) |
| Puntajes «pendientes de validación» (L299, L525) | Validarlos | Media | Cap. II y V | Equipo |

### 2.5 El Ingeniero y la Sociedad — Parcial

| Hallazgo | Mejora | Prioridad | Sección | Quién |
|---|---|---|---|---|
| RLS «Permitir todo» pendiente (L394, L3070); `password` «corregida según el equipo» sin evidencia (L3072) | Evidenciar la corrección y el rol de solo lectura | Alta | §VIII.7, Tabla 4 | Equipo |
| La Figura VIII.13 muestra contraseñas legibles y el script del Anexo B las genera en claro (L3305) | Ocultarlas | Alta | §VIII.2.1.d, Anexo B | Equipo (imagen), Agente (texto) |
| Sin matriz de impactos ni ética de IA (sesgo, falsos positivos y negativos, responsabilidad) | Añadirlas | Alta | §III.a, §III.e | Agente |
| Sin validación con usuarios finales | Sesión con acta | Alta | §VIII.2.3 | Equipo |

### 2.6 Medioambiente y Sostenibilidad — Parcial

| Hallazgo | Mejora | Prioridad | Sección | Quién |
|---|---|---|---|---|
| §IX.3 (L3096) afirma que se «evitó» contrarrestar beneficios sin medir el costo propio | Redactar como beneficio no medido | Alta | §IX.3 | Agente |
| Sin tabla ODS → meta → indicador → evidencia | Añadirla (ODS 7 en lenguaje potencial) | Alta | §1.2 | Agente |
| Sin CO2e calculado ni factor del SEIN validado; CHG-001-2026 sin implementar | Validar el factor; rotular «estimado» | Media | §II.b, §III.c | Equipo |

### 2.7 Gestión de Proyectos — Parcial

| Hallazgo | Mejora | Prioridad | Sección | Quién |
|---|---|---|---|---|
| Gantt ejecutado con corte 11/11 (L2105–2107); Tablas 23 y 24 con Sprints 7–8 y PMV3 «Planificado» | Rehacer Gantt y tablas con datos de Trello | Alta | §VII.5.2–5.5 | Equipo (texto: Agente) |
| Sin % de avance por PMV (solo 53,6 % al 29/10 y PMV1 100 %) | Tabla de avance por PMV con fecha de corte | Alta | §VII.6.2 | Equipo |
| Scrum (Tabla 7) frente a Scrumban (L1856); sprints de 2 semanas (L464) frente a 1 semana (L1865); HU-01 a HU-20 (L2156) frente a HU-16 | Unificar | Media | §IV, §VII.2, §VII.6.1 | Agente |
| «Video y póster: Ejecutada» (L2772) con el video de la U-III; artículo en inglés no mencionado | Marcar «Parcial» | Media | Tabla 30 | Agente |
| Tarea «Cluster Kubernetes» completada en Trello | Corregir en Trello | Media | §VII.6 | Equipo |

## 3. Verificación de los apuntes del docente

| # | Apunte | Estado | Evidencia | Qué falta |
|---|---|---|---|---|
| 1 | Referencias solo al final | **Cumple** | Lista única en L3151–3185 | Citar o retirar [4], [5], [8], [9]; ordenar por aparición |
| 2 | Todas las herramientas por factores ponderados | **Parcial** | Tablas 8.0 y 8.1–8.47 | WhatsApp, Meet, Drive, Zoom, hojas de cálculo, DevTools, `curl` |
| 3 | Wireframes en ingeniería, explicados | **Cumple** | Figuras 2–5 (L1423–1477) | — |
| 4 | Prototipos por PMV tras el flujo | **Cumple** | L1495, Figuras 6–12 | — |
| 5 | % de avance por PMV y Gantt ejecutado | **No cumple** | Corte 11/11 | Datos de Trello al cierre |
| 6 | Capturas que no muestran el link | **No cumple** | 9 de unas 55 capturas de navegador muestran la URL | Ver lista abajo |
| 7 | Cómo se conectó Python con Supabase | **Parcial** | Solo menciones y enlaces del Anexo G | Explicación y diagrama |
| 8 | Discusión respecto a los entregables | **Cumple** | §VIII.6 (L3004–3036) | Corregir H-03 → H-04 |
| 9 | Una conclusión por objetivo (4) | **Cumple** | §X.1 (L3104–3114) | Añadir PE4 |
| 10 | FURPS+/OWASP en el informe y anexos, hallazgos y corrección | **Parcial** | §VIII.7, Tablas 34.a–34.b, Anexo F | Insertar capturas de las correcciones; 13 hallazgos siguen pendientes o parciales; sin re-medición tras la ola 2 |
| 11 | Enlace directo a los adaptadores Supabase y SQLite | **Cumple** | Anexo G (enlaces con línea, verificados en `main`) | Adaptador Supabase de HU-07 (pendiente) |
| 12 | Repasar las 6 competencias | **Parcial** | El informe usa las 7 del sílabo (Tabla D.2) | Repaso explícito en el cuerpo; confirmar a qué «6» se refiere el docente |
| 13 | Póster dentro del informe | **Cumple** | Anexo H | Reexportar Word/PDF |
| 14 | Cómo se mide que no haya falsos positivos | **No cumple** | Solo MAE/RMSE/sMAPE | Método y declaración de que hoy no se mide |

**Recuento:** 7 Cumple, 4 Parcial, 3 No cumple.

### Apunte 6: capturas de navegador

- **Con URL visible (9):** VII.6.1, VII.6.2, VIII.15.f, VIII.17, VIII.18, VIII.25, VIII.29, VIII.30, VIII.31.
- **Sin URL visible:** §VII.6 Trello (VII.6.3 a VII.6.9); §VIII.1–2.1 (VIII.1, VIII.7, VIII.47, VIII.8, VIII.9, VIII.10, VIII.12–14, VIII.15, VIII.15.a–e, VIII.15.g); §VIII.2.2 (VIII.19–24, VIII.26–28, VIII.33, VIII.34); §VIII.2.3 y §VIII.3 (VIII.48, VIII.48.a, VIII.49, VIII.50, VIII.51); Anexo A (A.2 a A.8, que además muestran repositorios abandonados en lugar del monorepo).
- **De consola** (el pie ya dice «Consola de Windows» y la fecha): 1.a–1.c, VIII.1.a, VIII.3.a–g, VIII.8.a, VIII.32, VIII.38–46, VIII.51.a. Falta confirmar con el docente si también requieren URL.

### Apunte 7: cómo se conectan los servicios Python con Supabase (para redactar en §VI.3)

Data Processing elige el adaptador de históricos con la variable `HISTORICAL_SOURCE` (`supabase` o `sqlite`) en `infrastructure/historical_sources.py`; ambos implementan el puerto `HistoricalLogsSource`. `SupabaseHistoricalLogsAdapter` consulta con `httpx` la API REST de Supabase (PostgREST, `/rest/v1/logs`) usando las cabeceras `apikey` y `Authorization: Bearer` con un token de lectura, pagina por cursor (`timestamp`, `log_id`) y traduce 401/403 y los tiempos de espera a errores de dominio. Las credenciales llegan solo por variables de entorno. Prediction no lee de Supabase: guarda las decisiones HU-07 en SQLite (`src/decisions/adapters/sqlite_repository.py`); la migración para Supabase existe, pero no está aplicada. El frontend se autentica con Supabase Auth y el Gateway valida el JWT (JWKS).

### Apunte 14: falsos positivos (respuesta para el docente)

Hoy **no se mide**. El modelo es de regresión (CPU a 15 min) y se evalúa con MAE, RMSE y sMAPE frente a persistencia y media móvil, con datos simulados; ninguna recomendación se ejecuta sin aprobación humana. Para medirlo: se define *positivo* como «CPU predicha > T» (p. ej., 80 %), se compara con la CPU real en t+15 y se calculan la tasa de falsos positivos FP/(FP+VN), la precisión y el *recall*. Con el dataset actual no sería concluyente (solo 2 de 864 registros superan el 80 %).

## 4. Plan de acción para pasar a Satisfactorio

| N.º | Acción | Prioridad | Atributos | Quién |
|---|---|---|---|---|
| 1 | Corregir el dataset real (864 registros, 5 min, un nodo) en el informe y el póster | Alta | 1, 3 | Agente |
| 2 | Verificación de RNF-01 a RNF-09 y HU-03 «Parcial» | Alta | 3 | Agente |
| 3 | Explicar la conexión Python ↔ Supabase con diagrama (apunte 7) | Alta | 3 | Agente |
| 4 | Método de falsos positivos y ética de IA (apunte 14) | Alta | 1, 2, 5 | Agente |
| 5 | Coherencias de texto: variables, H-03 → H-04, L403, L2366, versiones, Scrum/Scrumban, L2772, L3096 | Alta | 1, 3, 4, 6, 7 | Agente |
| 6 | PE4, tabla causa → RF/HU, tabla ODS → indicador, matriz conocimiento → diseño, impactos | Media | 1, 2, 5, 6 | Agente |
| 7 | Tabla 8.48 de herramientas de apoyo (apunte 2) | Media | 4 | Agente (puntajes: Equipo) |
| 8 | Repaso de competencias en el cuerpo (apunte 12) y referencias citadas en orden | Media | Todos | Agente |
| 9 | Gantt ejecutado, % de avance por PMV y Tablas 23–24 (apunte 5) | Alta | 7 | **Equipo** (datos de Trello) |
| 10 | Recapturar con URL visible la lista del apunte 6 y reemplazar A.2–A.8 | Alta | 3, 5, 7 | **Equipo** |
| 11 | Evidencia de `password` y RLS; tapar contraseñas de la Figura VIII.13 | Alta | 5 | **Equipo** |
| 12 | Prueba con usuarios finales y acta (no fabricarla) | Alta | 2, 3, 5 | **Equipo** |
| 13 | Capturas de las correcciones FURPS+/OWASP en §VIII.7 (apunte 10) | Media | 3, 5 | **Equipo** |
| 14 | Confirmar con el docente a qué «6 competencias» se refiere y si las capturas de consola requieren URL | Media | Todos | **Equipo** |
| 15 | Reexportar Word y PDF y repetir esta evaluación | Cierre | Todos | Agente |

Las acciones 1 a 8 (agente) cubren el apunte 2 (parcial), los apuntes 7, 12 y 14 y las 20 correcciones de texto pendientes del 26/11. Las acciones 9 a 14 dependen del equipo y son las que impiden que Gestión de Proyectos y El Ingeniero y la Sociedad pasen a Satisfactorio.

## 5. Declaración de honestidad

No se subió ninguna calificación. Los dictámenes son una estimación de apoyo y el docente puede aplicar otra rúbrica. La revisión de las capturas se limitó a la barra de direcciones. «Corregido según el equipo» no equivale a verificado, y las cifras FURPS+ (86 %) y OWASP (83,5) son de la semana 13, anteriores a la ola 2.
