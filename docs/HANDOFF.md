# HANDOFF — migración a green-ai-monorepo

Actualizado por Claude Code el 2026-11-06. Encargo original: `docs/historico/traspaso-claude/PROMPT_CLAUDE.md`.
Hechos históricos previos: `docs/historico/semana10/HANDOFF.md` (el estado y las pruebas actuales prevalecen).

## Estado en una línea
Monorepo creado, fuentes copiadas sin Git anidados; las 6 suites de pruebas reproducen la línea base; el stack
`green-ai-mono` arranca en Docker y pasa el smoke 14/14 con datos simulados; perfil SQLite de desarrollo con
pruebas de contrato compartidas con PostgreSQL/PostgREST real; Gateway Go equivalente al Java (alternativa, no
predeterminada); Antigravity CLI validado con una revisión
de solo lectura y un cambio pequeño integrado. **Nada publicado, nada desplegado, workspace antiguo intacto.**

## Requisitos del encargo (resumen)
Monorepo con un solo Git; copiar (no mover) preservando cambios locales; recomendaciones dentro de Prediction;
ramas `main`/`test`; perfil SQLite de desarrollo con puertos/adaptadores sin simular Supabase; evaluar Go;
comparar hosting a costo cero; CI/CD revisable sin despliegue automático; DOCX desde Markdown; Claude coordina a
Antigravity sin IDE; honestidad experimental.

## Fuentes copiadas (SHA en `docs/migracion/manifiesto-copia.json`)
| Servicio | Origen | Rama / SHA | Archivos |
|---|---|---|---|
| monitoring | green-ai-monitoring | main d476c32 | 60 |
| simulator | green-ai-simulator | main 47536d7 | 32 |
| gateway | green-ai-gateway | main 9d043fa | 16 |
| data-processing | green-ai-data-processing/Green-IA/data-processing-service (+ datasets/) | main 9d24e3e | 60 + 4 |
| prediction | green-ai-prediction/green-ai-project-docs | Criss 8585d6b | 127 |
| frontend | green-ai-front-end/Frontend-GreenAi | main 2b34192 | 26 |
| infraestructura | raíz del workspace (compose, prometheus-demo, observability/) | b644980 | 10 |
Los 9 repos hijos estaban limpios (sin cambios locales) al copiar; coincide con `output/traspaso-claude/estado-final-repos.json`.
GreenAi_TPI no se migra (D-03). `project-docs` tiene sin versionar `Semana12/` y un PDF: se copiaron las guías y el entregable de Semana 12.

## Commits en `main` (monorepo)
Traslado verbatim → rutas de dataset → Compose aislado → adaptador agy → documentación base → cambio de Antigravity (merge).
Ver `git log --oneline`. Rama `test` creada desde `main`.

## Pruebas ejecutadas en el monorepo (2026-11-06)
| Servicio | Comando | Resultado | Comparación |
|---|---|---|---|
| monitoring | `mvnw.cmd -q -B verify` | 112 tests, 0 fallos | — |
| gateway | `mvnw.cmd -q -B verify` | 11 tests, 0 fallos | = handoff semana10 |
| simulator | `uv run --frozen python -m unittest discover -s tests` | Windows: 10 tests, 1 fallo | El fallo (`test_realtime_exporter_and_graceful_termination`) ocurre igual en el repo original en Windows (señales). |
| simulator (Docker) | `docker run ... green-ai-mono-simulator:local -m unittest discover -s /tests -v` | **10/10 OK** | Confirma que el fallo es solo de Windows. |
| data-processing | `pytest -q` | 88 passed | Antes del ajuste de rutas: 2 fallos por no encontrar `BD_GreenAi.xlsx` |
| prediction | `run_pipeline.py --skip-mlflow` + `pytest` | 96 passed | Sin el pipeline: 6 fallos con 503 MODEL_UNAVAILABLE (esperado: el modelo se genera en build) |
| frontend | `node --test tests/*.test.cjs` (lista explícita) | 13/13 | `node --test tests/` falla en Node actual: hay que pasar los archivos |
| infraestructura | `docker compose ... config --quiet` | OK (también overlay Grafana) | — |
| stack completo | `docker compose -f .../docker-compose.yml -f .../compose.swagger.yaml up -d --build` | 7 servicios Up; prediction y data-processing healthy | Proyecto `green-ai-mono`; workspace antiguo sin contenedores en marcha |
| smoke HTTP | `python software/infraestructura/smoke/smoke.py --out docs/evidencias/smoke-20261106.json` | **14/14** | Mismos casos que el smoke de semana 10 + monitoring vía Prometheus, JWT inválido, CORS y frontend |

### Smoke 2026-11-06 (datos SIMULADOS)
Prediction ready/OpenAPI 200; predicción 200 `origin=estimated`; recomendación 200 `eligible_for_review`,
`executionAllowed=false`; recomendación inválida 422; data-processing health 200; monitoring catálogo y CPU actual 200
con series `origin=simulated` del simulador vía Prometheus; Gateway 401 sin JWT (predicción y recomendación) y con JWT
inválido; preflight CORS desde `http://127.0.0.1:13001` aceptado; frontend 200; Prometheus con jobs prediction y
simulator UP. **No** autentica un usuario real de Supabase ni prueba precisión o ahorro.

### Consumo observado en reposo (docker stats, Windows/WSL2)
gateway 283 MiB · monitoring 211 MiB · prediction 174 MiB · data-processing 76 MiB · prometheus 41 MiB ·
simulator 22 MiB · frontend 9 MiB. Imágenes: prediction 2,85 GB (el lock incluye jupyter/mlflow), gateway 520 MB,
monitoring 457 MB. Relevante para D-06 (Go) y D-07 (hosting con 512 MB típicos en planes gratuitos); medición única, sin carga.
Avisos de deprecación en pytest/Maven no se ocultaron ni se cambiaron umbrales.
El pipeline de Prediction reescribe `software/prediction/results/manifest.json` (versionado); se restauró con `git checkout`.

## Antigravity
Detalle y registro de la prueba inicial: [TOOLS_EVALUATION.md](TOOLS_EVALUATION.md). Resumen:
- `agy` 1.5.2 autenticado; headless `-p --output-format json`; continuidad con `--conversation <id>`.
- Lecciones: (1) `SUCCESS` + exit 0 puede venir vacío o con "Wait for subagent response."; (2) las acciones denegadas solo aparecen en `denied_actions`; (3) las reglas `command` se comparan con la línea completa → lanzar con `cwd` del servicio y regex anclada; (4) concesión global heredada `command(powershell)` → denegada siempre por el adaptador.
- Plan Google AI Pro: no verificado en la cuenta (lo confirma el usuario). Créditos de pago desactivados por sesión.

## Honestidad experimental
Sin respaldo verificado (no convertir en resultados): XGBoost como modelo final, RMSE 7,1 %, mejora 57,7 %, 45 ms,
RAM < 35 MB, ahorro 18,4 %, 50 propuestas rechazadas, afirmaciones de Kubernetes/RabbitMQ. El informe copiado en
`entregables/semana12/` contiene 66 menciones de estos términos; revisarlo antes de reutilizarlo. Capturas prueban
solo el caso mostrado; Swagger no prueba precisión; CPU simulada no es energía física.

## Perfil SQLite (2026-11-06) — ver D-05
| Prueba | Resultado |
|---|---|
| Data Processing completo, sin PostgREST | 106 passed, 8 skipped (PostgREST de pruebas no configurado → NO verificado en esa ejecución) |
| Data Processing completo + PostgreSQL 17/PostgREST v13 de pruebas | **114 passed** (contrato idéntico en ambos backends + lector sin escritura) |
| Stack con `compose.sqlite-dev.yml`, semilla completa (50 hardware, 100 000 logs) | `/api/v1/historical-logs` 200 `source=sqlite`; página 2 por cursor coherente; cursor inválido 422; Gateway sin JWT 401 |
| Smoke del stack con el overlay | 14/14 |
Comandos: ver `software/infraestructura/compose.sqlite-dev.yml` y `compose.contract-postgres.yml` (cabeceras).
La BD de contrato se levantó y destruyó (`down -v`) en cada ejecución; sus contraseñas y el secreto JWT fueron
aleatorios en memoria y no se guardaron.

## Avance del 2026-11-06 (tarde)
- **HU-05 MLflow:** `run_pipeline.py` sin `--skip-mlflow` registra el experimento `computational-demand-prediction`
  (id 394141087236111562), con 1 run `random_forest_15m` y MAE de test 3,85, en `software/prediction/mlruns/`
  (ignorado por Git). Falta una captura de la UI (`mlflow ui`).
- **CHG-07:** sin PDF; el reporte se entrega en JSON/CSV + Markdown; las pruebas, con capturas.
- **Frontend «Racks con calor»** (`software/frontend/network.html`, `racks.js`, `racks.css`, `racks.json`):
  50 nodos simulados en 5 racks, CPU en vivo cada 15 s y predicción por nodo. Lo hizo Antigravity (encargo 06,
  Gemini Flash) y lo revisó Claude: 20/20 pruebas. **Falta la verificación visual con sesión real**: el usuario
  inicia sesión en http://127.0.0.1:13001.
- Pendiente del frontend: reducir la verbosidad del resto de páginas y mostrar el PMV2 completo (reporte CSV,
  recomendación, experimento, alertas).
- Despliegue: el usuario evalúa Back4App (contenedores desde GitHub) y Deno Deploy (probablemente solo JS/TS:
  verificar). Idea: repartir servicios entre dos proveedores, con llamadas HTTPS públicas entre ellos.

## Sprint actual frente al plan (revisado el 2026-11-06)
Plan base: `docs/historico/trabajos-desarrollados/4. Gestión de Proyecto.md` §4.8 (8 sprints de 2 semanas desde el
25/08/2026).
- **Calendario:** el 06/11 corresponde al **Sprint 6** (03–14/11, semanas 11–12). La semana 13 empieza el **Sprint
  7** (17–28/11). El curso va una semana por delante del calendario del plan: el informe 9–12 ya se entregó el
  05/11. Ajustar las fechas del cronograma, línea base frente a ejecutado.

| Sprint | Comprometido | Estado real |
|---|---|---|
| 5 (S9–10) | Modelo seleccionado «≥ 90 %», Policy Engine, API | Hecho (RF, política, `/v1/predictions`, `/v1/recommendations`). El criterio «≥ 90 %» no aplica a una regresión: reformular como MAE frente al baseline. MLflow no evidenciado |
| 6 (S11–12) | Grafana con predicciones y eficiencia, alertas, indicadores de kWh y CO₂e | Alertas **hechas el 2026-11-06** (SimulatorTelemetryDown, NodeCpuSaturationRisk, NodeMemoryPressure, PredictedCpuHigh; promtool OK). Resto parcial: el dashboard `pmv2.json` existe; solo hay alerta de disponibilidad; `/v1/energy` calcula kWh, pero no hay datos de potencia reales y el CO₂e exige un factor con fuente |
| Lab. 11 (S11) | **Despliegue en la nube (no localhost)**, BD remota con *seeding*, pruebas G/W/T con URL pública | **Atrasado**: solo hay servicios antiguos en Render; el monorepo no está desplegado. Bloquea el video (ind. 9–10) |
| **7 (S13–14)** | **RBAC, reportes PDF/CSV, diseño del plan experimental y ejecución del baseline** | **Hecho el 2026-11-06 (salvo PDF):** rol VIEWER de solo lectura en Java y Go (Java 12/12; Go con pruebas nuevas; enum de Supabase ampliado, falta aplicarlo en Supabase); reporte JSON/CSV `GET /api/processing/v1/reports/historical-summary` (Data Processing 121 passed; encargo 05 de Antigravity con Gemini Flash, revisado); experimento baseline frente a Green AI (`docs/academico/10-plan-experimental.md`): con margen del 10 %, riesgo de SLA 15,9 % → 9,5 %; energía modelada −0,2 % (no hay ahorro demostrado). **PDF pendiente** |
| 8 (S15–16) | Experimento Green AI, análisis comparativo, informe y sustentación | Pendiente |

Criterio del PMV3 por corregir: «ahorro energético ≥ 15 %» no tiene sustento. Reformular como «medir la
diferencia de energía estimada, utilización y SLA frente al baseline, con su incertidumbre».
Orden recomendado: (1) desplegar a staging (D-07) → (2) cerrar los pendientes del Sprint 6 → (3) Sprint 7:
plan experimental + baseline, reportes CSV/PDF, rol observador → (4) documento de la semana 13.

## Documentación académica corregida (2026-11-06, segunda parte)
- El usuario aportó las guías del docente (`guias/exportados_docente/`, leídas íntegras), los trabajos previos
  (`docs/historico/trabajos-desarrollados/`) y 9 artículos (`guias/articulos/`).
- Se creó `docs/academico/` (**sin imágenes; no se entrega**), con el índice C1–C6, la revisión docente con
  puntajes (8,5/20 según la captura) y el plan de la semana 13, más un documento por competencia.
- Es la referencia para las próximas entregas. Lo único que se exportará será el documento de la semana 13.
- **Hallazgos clave:**
  1. Las cifras de la PoC (XGBoost MAE 5,4 %, RMSE 7,1 %, 45 ms, menos de 35 MB) no tienen experimento. El
     pipeline real elige Random Forest (MAE 3,22, RMSE 4,59 pp en validación).
  2. Khan et al. está mal citado (el 87,48 % es la mejora de un clustering).
  3. El presupuesto omitía recursos en la línea base y fijaba la contingencia sin vínculo con los riesgos.
  4. Las listas de Trello no coinciden con la lista de cotejo S10.
  5. Nombre inconsistente del integrante Quintana.
  6. `S6.Arquitectura Híbrida.md` está vacío.
- EDT en `herramientas_IA/diagramas/edt-green-ai.puml` (sin renderizar).

## Documentación académica (2026-11-06)
- Índice por semana: `entregables/README.md`; guías: `guias/README.md`; cambios técnicos que deben reflejarse en
  las semanas 13–16: `entregables/informe-corregido/cambios-tecnicos-a-reflejar.md`.
- Semanas 9–12: el **informe entregado** (PDF del usuario en `exportados/semana12/`, no versionado) se convirtió a
  `entregables/informe-corregido/informe-unidad-III.md` con 54 imágenes y 41 tablas, mediante
  `herramientas_IA/exportacion/pdf_a_markdown.py`. Se revisaron a mano la portada y varias páginas (22, 47); el
  código del anexo perdió la sangría.
- Semanas 1–2, 4 (por confirmar) y 6 importadas desde `project-docs` (solo en el respaldo del workspace antiguo) con las imágenes separadas.
- **Faltan las guías del docente de las semanas 1–7 (y 10–11, si existen)**: el usuario ofreció enviarlas.
- No exportar DOCX/PDF salvo pedido expreso del usuario (instrucción del 2026-11-06).
- El informe entregado contiene cifras sin respaldo (XGBoost RMSE 7,1 %, 57,7 %, 45 ms, menos de 35 MB, 18,4 %):
  no reutilizarlas en las próximas entregas.

## Riesgos detectados
- **Supabase con RLS permisiva (según el snapshot `software/simulator/docs/assets/esquema-verificado.json`, 2026-09-22):**
  políticas `"Permitir todo"` (`ALL`, `true`, rol `public`) en `hardware`, `logs` y `usuario`. Además `usuario`
  tiene una columna `password` junto a `password_hash`. Si sigue vigente, la clave *publishable* (pública en el
  frontend) permitiría leer y modificar esas tablas. **No se comprobó el estado actual ni se tocó la BD**. Revisar
  con prioridad en Supabase: restringir las políticas y eliminar `password` en texto plano.
- `BD_GreenAi.xlsx` (versionado aquí y en el repo original) contiene en la hoja `Usuarios` contraseñas en texto
  plano de usuarios sintéticos (`Admin123!N`). No son credenciales reales conocidas, pero no deben reutilizarse; si
  se usaron para crear usuarios reales en Supabase, cambiarlas. La semilla SQLite no carga esa hoja.
- `GreenAi_TPI/Backend/.env` (solo en el respaldo del workspace antiguo) versionado en GitHub (clave Supabase *publishable* + URL). Decide el propietario.
- `.gitignore` del workspace antiguo está envuelto literalmente en un here-string de PowerShell (`@' ... '@ | Set-Content`): sus reglas pueden no aplicarse como se espera. No se modificó.

## Pendientes (en orden propuesto)
1. ~~Simulator en Docker~~ — hecho (10/10) tras arrancar Docker Desktop con autorización del usuario.
2. ~~Arrancar `green-ai-mono` y smoke~~ — hecho (14/14). Falta: recorrido desde el navegador con sesión real de
   Supabase (añadir `http://127.0.0.1:13001` a los redirects de Supabase Auth si se usa login) y capturas sin tokens.
   El stack queda en marcha; detener con `docker compose -f software/infraestructura/docker-compose.yml down` (sin `-v`).
   Separar dependencias de entrenamiento/notebooks de la imagen de inferencia de Prediction (2,85 GB).
3. Graphify del monorepo: generado con `graphify update .` (ver abajo); revisar `.graphifyignore`.
4. Hosting (D-07): investigación con fuentes oficiales fechadas y recomendación; workflows `.github/workflows` con activación manual (`workflow_dispatch`) y GitHub Environments. Adaptar `software/frontend/.github/workflows/deploy.yml` (no se ejecuta desde una subcarpeta).
5. ~~SQLite (D-05)~~ — hecho. Pendiente: ejecutar `tests/test_historical_logs_contract.py` contra un proyecto
   **Supabase de pruebas** (requiere su URL, API key y JWT de lectura, aportados por el usuario) antes de promover a `main`.6. ~~Evaluación Go (D-06)~~ — Gateway Go validado (30 pruebas, 0 diferencias en 39 casos frente a Java, smoke 14/14,
   16 MB / ~10 MiB / 0,5 s frente a 520 MB / ~290 MiB / 6–8 s). **No es el predeterminado**; activarlo es decisión del
   usuario/equipo (afecta a `docs/exposicion` y a `software/gateway/AGENTS.md`). Monitoring en Go: solo si D-07 lo
   justifica. Comandos: `software/gateway-go/README.md`. El contenedor `gateway-go` (puerto 18082) queda en marcha.
7. DOCX: instalar Pandoc de forma reproducible (o `pypandoc-binary` en `.tools/`) y exportar `entregables/semana12/`; revisar tablas e imágenes visualmente.
8. Perfiles de Agency Agents (máx. 3) tras verificar nombres en el repositorio oficial.
9. Comprobación final: sin gitlinks/secretos/Git anidados, arranque desde clon limpio, lista de aceptación.
10. Refactor sugerido por la revisión 01: `application/runner.py` importa adaptadores y maneja señales (hexagonal).

## Comandos útiles
```powershell
git -C C:\Practicas\202620\TallerProyectos\green-ai-workspace\green-ai-monorepo status
git ls-files -s | Select-String '^160000'        # debe estar vacío
git worktree list                                  # worktrees de agentes
```

No borrar el workspace antiguo ni cambiar producción: requiere autorización expresa tras la lista de aceptación.

## Verificación visual de Racks (2026-11-06, con sesión real del usuario en el panel)
- OK: 50 nodos en 5 racks con CPU real del stack, resumen (CPU media 49,9 %), rol OPERATOR visible, panel de detalle de HW001.
- Fallo: «Predecir 15 min» → 422 INSUFFICIENT_DATA (2 registros). Causa: el simulador se reiniciaba cada hora y perdía el historial. Corregido: duración por defecto 86400 s en docker-compose.yml.
- Errores de la UI para el próximo encargo de frontend: el panel no muestra los errores de la API y el refresco de 15 s borra el resultado de la predicción. Con la escena «normal» todos los nodos quedan en ~50 %; para la demo usar SIMULATOR_SCENARIO=configs/scenarios/high.json o variar la carga.

## Frontend PMV2 (2026-11-06, encargo 07 de Antigravity + correcciones de Claude)
- Dashboard con menos texto y sección «Capacidades PMV2»: recomendación con restricciones, reporte de históricos (resumen + CSV) y experimento baseline vs Green AI (riesgo SLA 3,97 % / 3,97 %; energía modelada −0,16 %; etiqueta «datos simulados, energía modelada»). Verificado en el panel con sesión real.
- Racks: muestra errores de la API (INSUFFICIENT_DATA, 403) y conserva la selección entre refrescos.
- Corrección de Claude: las fechas del reporte se envían con zona horaria (UTC). Etiqueta «Diferencia de energía». Frontend 31/31 pruebas.
- Pendiente: verificar en el panel «Ver resumen» y «Descargar CSV» tras la corrección; capturas para la semana 13; panel de Grafana con predicciones.

## Prediction ligera (2026-11-07)
- Dockerfile multi-etapa + `requirements.serve.txt` + importación diferida de xgboost: imagen 2,85 GB → 510 MB; RAM en reposo 174 → 133–142 MiB; con `PYTHONOPTIMIZE=2` y sin pip, 122 MiB (una medición). Suite 100 pruebas OK; stack reconstruido, smoke 14/14. Detalle: `docs/evidencias/prediction-imagen-ligera-20261107.md`. Sin commitear. Pendiente: desplegar en Render (`docs/GUIA-DESPLIEGUE-RENDER.md`). Los contenedores `green-ai-mono` siguen en marcha.
- `entregables/` reorganizado: `informe-corregido/` (lo que se entrega) y `trabajos-previos/`.

## CI/CD (2026-11-07)
- Añadidos `.github/workflows/ci.yml` y `pages.yml` (main = producción en la raíz de Pages, test = desarrollo en `/dev/`). Guía: `docs/GUIA-GITHUB-PAGES-Y-CI.md`. Solo validados como YAML; sin ejecutar en GitHub. Retirado `software/frontend/.github/workflows/deploy.yml`.

## Estado al 2026-11-07 (noche)
Resumen para continuar en un chat nuevo: `docs/CONTINUAR-EN-NUEVO-CHAT.md`. Frontend nuevo (pestañas, ayuda, avisos de espera, energía, red de flujos) en `test` con 48 pruebas; mejora del modelo: solo plan (`docs/MEJORA-MODELO-PREDICCION.md`); Antigravity falló en headless por permisos de `command` (sin cambios), el frontend lo implementó Claude.

## Semana 13 e informe corregido (2026-11-07, tarde) — Claude coordina, Antigravity (Gemini 3.8 Flash) redacta
**Entregables exportados** (en `exportados/semana13/`, no versionado): `…-informe-unidad-III-CORREGIDO.docx` (99 págs.,
15 capturas pendientes), `…-semana13-calidad-FURPS-OWASP.docx` (36 págs., 11 pendientes) y
`MODELO-FURPSPLUS-Green-AI.xlsx` (hojas Inicial / Actual / Esperado). Instructivo de capturas por integrante:
`entregables/CAPTURAS-PENDIENTES.md`. Faltan NRC (`NRC-PENDIENTE`) y URL del video (`VIDEO-URL-PENDIENTE`).

| Trabajo | Resultado | Revisión de Claude |
|---|---|---|
| Informe corregido (`entregables/informe-corregido/informe-unidad-III.md`) | 3 encargos en paralelo (partes I–VI, VII, VIII–anexos); cifras sin respaldo retiradas; RF real; discusión con 3 antecedentes; presupuesto PMBOK (S/ 24 872,40 cuadra); carátula con Claude declarado como asistente de IA | Verificado XGBoost 15 min MAE 3,457 vs RF 3,222 (`results/metrics/model_comparison.csv`) y energía 4 888/4 896 Wh; borrada imagen vieja del presupuesto (S/ 22 080 con K8s); enlace Trello corregido a PL8uQ4rF; URL de Prediction corregida (`-zxly`) |
| Diagramas | `componentes-green-ai.puml`, `despliegue-green-ai.puml` y EDT renderizados con PlantUML local | Sustituyen las capturas C102/C103 |
| Auditorías S13 (`docs/calidad/01..07`) | FURPS+ 85 % → 87 % tras ola 1 (esperado 98 %); OWASP 80,5 → 85,0/100; dictamen «Apto para producción con observaciones» | La 1.ª auditoría FURPS+ daba 96 % (sobrecalificada): se recalificó (HU-05/07/09/11/13/15, hexagonal del simulador, cold start). Rutas `file:///` sustituidas |
| Ola 1 de mejoras (commit `d24d86f`) | nginx: X-Frame-Options, Permissions-Policy, COOP y cabeceras repetidas en `config.local.js`; SRI SHA-384 en CDN; Actions fijadas por SHA; `entregables/guia-de-uso/GUIA-RAPIDA-USUARIO.md` | `node --test` 48/48; `nginx -t` OK; cabeceras comprobadas con curl en contenedor; SRI cargado en navegador sin errores. Evidencia: `docs/evidencias/semana13-ola1-verificacion.md`. Workflows **no ejecutados** en GitHub |
| Documento S13 (`entregables/semana13/semana13-calidad-furps-owasp.md`) | Redactado por Antigravity | Salidas de comandos **inventadas** (puerto 8080, grep, node --test) sustituidas por salidas reales; nombres de alertas corregidos |
| Trello (`entregables/trello/GUIA-TRELLO-POR-INTEGRANTE.md`) | Tarjeta por tarjeta y plan por integrante en 4 días; sin dailies retroactivos inventados | 16 rutas de evidencia inventadas corregidas; checklist HU-07 sin falso «hecho». Validador `herramientas_IA/trello/validar_trello.py` (el JSON actual: 57 errores) |
| Video (`entregables/video/GUION-VIDEO-UNIDAD-III.md`) | Guion de 25 min, 7 episodios, diálogos y planes B | Quitadas cifras anticipadas (600/600, p50 128 ms); marcadores `[leer …]`. Script `herramientas_IA/video/carga_transacciones.py` **no ejecutado** |
| Exportación | `md_a_docx.py` rediseñado (plantilla de estilos, carátula, encabezado/pie, tablas verdes, horizontal para ≥ 9 columnas), `actualizar_word.ps1` | Revisado en PDF por Word. El validador XSD de la skill docx falla en Windows por su instalación (falta un archivo de esquemas), no por el documento |
| Skills | `find-skills` (vercel-labs/skills) instalado en `.claude/skills/`; elegida la skill `docx` de Anthropic (214 k instalaciones) | Las demás opciones tenían < 1 k instalaciones |

Incidencias: Antigravity intentó ejecutar un comando en el encargo 17 (denegado; se reanudó la conversación).
Una exportación de Excel por COM se colgó (instancia oculta cerrada a mano). `exportados/` sigue sin versionar.

Push a `origin/test` (autorizado por el usuario, 2026-11-07): commits d24d86f..900d173. GitHub Actions run 42403467382 (CI): prediction, data-processing, gateway-go, frontend, monitoring e imágenes Docker **success**; Pages (run 42403467377) **success** con las acciones fijadas por SHA.

**PR #1 fusionado en `main`** (2026-11-08 00:15 UTC, commit e129b93, fusión con bypass del administrador a pedido del usuario; ruleset de `main` con 1 aprobación). CI de main (run 42428931873) y Pages (run 42428931843) **success**. Producción https://woshtsu.github.io/green-ai-workspace-cld/ ya sirve el frontend nuevo (`flows.html` 200, SRI presente); `/dev/` sigue en pie. Producción y desarrollo comparten el Gateway de Render.

Corrección 2026-11-08 00:45 UTC: la variable de repositorio `GATEWAY_URL_PROD` valía `https://` (incompleta desde el 07/11), por lo que producción servía `gatewayBaseUrl: "https:"`. Se fijó a `https://green-ai-gateway-dev.onrender.com` (autorizado por el usuario) y se relanzó Pages (run 42431158995, success). Verificado: config de producción correcta, `/dev/` 200 y preflight CORS desde github.io 200.

Diagnóstico 2026-11-08: 429 intermitente de Render/Cloudflare entre servicios por URL pública (Prometheus→Prediction /metrics marcado down; desde fuera, 200) y 504 por arranque en frío. No es rendimiento del código (Monitoring 0,5 s). Red privada no disponible: los servicios gratuitos no reciben tráfico privado (https://render.com/docs/free). Añadido `herramientas_IA/video/mantener_despierto.py` (probado: 6/6 en 200). Pendiente opcional: Prometheus→Prediction cada 60 s y refresco del frontend a 30 s.

Ajuste 2026-11-08 (pedido del usuario, opción B: grabar con la URL de producción y backend *-dev): refresco del frontend 15 → 30 s (monitoring.js, racks.js, flows.js, textos de ayuda e index) y Prometheus→Prediction 60 s (`prometheus.render.yml`, timeout 20 s; alertas con ventanas ≥ 2 min). Frontend 48/48; YAML válido (promtool no ejecutado: Docker apagado). Guion: sección 0 con los cambios y las herramientas.

**PR #2 fusionado en `main`** (2026-11-08, commit b5975b0, bypass del administrador a pedido del usuario). Pages y CI de main **success**; producción sirve el refresco de 30 s y `gatewayBaseUrl` correcto. Prometheus-dev redesplegado en Render (deploy dep-dbnupobl550s73890k7g, commit af903e4): Prediction 1m **up**, Simulator 15s **up**.

Guion del video adaptado a grabación por partes (2026-11-08): sección 0.5 (quién graba qué, franja común con `mantener_despierto.py` a cargo de Ricardo, ajustes OBS, entrega de clips; edita Jhonny Cristhian), episodio 4 solo con navegador (GitHub Actions y archivos de resultados; métricas base corregidas según `model_comparison.csv`: persistencia 4,61/6,39, media móvil 3,74/5,19, XGBoost 3,46/4,79), carátula y cierre con clips individuales y URLs de producción en lugar de `/dev/`.

2026-11-09: PR #4 fusionado: `exportados/semana13/` con los .docx y el .xlsx (excepción en .gitignore). Reexportar y volver a subir si cambian los .md.

## Video Unidad III: grabador y prueba de carga (2026-11-09, chat del video; sigue en curso)
- `carga_transacciones.py` **probado contra Render por primera vez**: `--iteraciones 5` → 16/16 HTTP 200; p95 2,8–3,5 s; recomendaciones `eligible_for_review` 5/5 (`docs/evidencias/carga-ensayo-5.csv`). Un intento previo dio 504 al descubrir nodos (pasajero entre Gateway y Monitoring): ahora el descubrimiento reintenta hasta 3 veces y registra cada intento en el CSV. Si Supabase rechaza el login, el script muestra el motivo. Estimación para 200 iteraciones: ~8–9 min.
- Nuevo `herramientas_IA/video/grabar_episodios.py` (Playwright + Edge + ffmpeg gdigrab; un MP4 por episodio en `exportados/video/` con rótulos y `-pasos.md` con minutos para la locución; verifica el HTTP de cada llamada y marca FALLO sin ocultarlo) y `ep3_terminal.ps1` (carga real en Windows Terminal). Runtime en `.tools/video` (venv con playwright 1.48.0; perfil de Edge en `.tools/video/perfil-edge`). Ensayos sin grabar: Ep. 1, 2, 4, 5 y 7 OK; Ep. 6 se omite sin sesión de Trello (tablero privado). Prueba de 5 s de ffmpeg: escritorio 1920×1080 correcto.
- Históricos en la nube: `green-ai-data-processing-dev` tenía `HISTORICAL_SOURCE=none` (el reporte del Ep. 2 daba 503). El usuario configuró en Render `HISTORICAL_SOURCE=supabase`, `SUPABASE_ENABLED=true`, URL, `sb_publishable` y la clave legacy `anon` como `SUPABASE_READ_TOKEN`; verificado: `/api/v1/reports/historical-summary` HW045 10–11/07 → 200, `source=supabase`, 40 registros. Riesgo: funciona porque la RLS es permisiva; al endurecerla hará falta un JWT de lectura dedicado. `render.yaml` y la guía actualizados.
- Guion: tabla 6.1 corregida con `model_comparison.csv` (antes tenía MAE/RMSE inexistentes) y retiradas de 6.3 las cifras sin medición (arranque en frío 140→45 s, inferencia 85→28 ms).
- Riesgos de rúbrica: el video automático no lleva cámara (cada integrante graba cara y voz encima); Ind. 9 solo tiene 1 llamada del PMV1 en la carga (opción: añadir métricas por iteración → 801); Ind. 11 usa funciones PL/pgSQL y trigger, no `CREATE PROCEDURE`.
- Pendiente: grabar Ep. 1, 2, 5, 3, 4 y 7 (el usuario decide cuándo); Ep. 6 cuando el tablero esté completo (otro chat revisa Trello).

## Video Unidad III: grabación de pantalla (2026-11-10, 00:50–02:00)
- **Grabados los 7 episodios** con `grabar_episodios.py --ritmo 1.6` (sin voz, 1920×1080, tema oscuro): Ep1 1:48, Ep2 2:23, Ep3 7:58, Ep4 2:49, Ep5 1:48, Ep6 2:11, Ep7 3:54 → `exportados/video/` (no versionado). Revisados con mosaicos de 12 fotogramas por clip: datos visibles, sin pantallas vacías ni errores. El 1.er Ep. 3 se descartó (letra ilegible y Prometheus tapado por la terminal) y se regrabó.
- **Ep. 3 / Ind. 9:** dos corridas reales, ambas 601/601 HTTP 200. La del video (01:49–01:56, 414 s): p50/p95 dataset 892/1511 ms, predicción 2700/3471 ms, recomendación 2704/3475 ms; 200 `eligible_for_review`. CSV `docs/evidencias/carga-video.csv`; 1.ª corrida en `carga-video-20261110-0127.csv`. Captura C309 insertada en el informe (`evidencias-nube/carga-601-transacciones-render.png`); falta reexportar el Word.
- Cambios del grabador: Edge normal + CDP (`launch_persistent_context` salía con código 0 en Edge 157 con el perfil; además así Google/Trello permiten iniciar sesión); tema oscuro forzado (`--force-dark-mode` + `prefers-color-scheme: dark`); sin banda verde sobre GitHub; detección de 404 de GitHub (el Ep. 4 enlazaba `model_comparison.csv`, que está en `.gitignore` → ahora muestra `docs/academico/06-prueba-de-concepto.md` §3; guion corregido); Trello: selector `card-name`, cookies «Solo necesarias», espera de inicio de sesión; Ep. 3: letra ×2 en Windows Terminal (SendKeys `^{ADD}`), la terminal se cierra sola y Edge pasa al frente.
- Ensayos previos: el Ep. 5 da 422 si el simulador lleva < 20 min despierto (esperado); un 504 aislado al refrescar racks durante el despertar.
- Pendiente: locución y cámara de cada integrante, carátula/intro/cierre, montaje (Jhonny), subir y reemplazar `VIDEO-URL-PENDIENTE`; reexportar el informe Word.

## Video Unidad III: carátula, cierre y montaje (2026-11-10, 02:00–02:25)
- Nuevo `herramientas_IA/video/portada_cierre.py`: carátula (proyecto, docente, 4 integrantes con rol, 7 episodios; 0:46) y cierre (indicadores → minuto real de cada episodio calculado con ffprobe, QR del repo y de la app, créditos y declaración del asistente de IA; 0:47) como diapositivas HTML a pantalla completa; `unir` recorta el blanco inicial de cada clip (Ep. 3: 2 s) y recodifica (con `-c copy` quedaban DTS repetidos).
- **Video completo:** `exportados/video/green-ai-unidad-III.mp4` (24:28, 1920×1080, 30 fps, sin audio, 24,7 MB; decodificado sin errores) + `descripcion-youtube.txt` (marcas de tiempo). Se tapó con fondo oscuro un `about:blank` de 5 s en 12:29–12:33 (Ep. 3, al cerrarse la terminal); quedan 3 s de carga de página (Prometheus y Trello).
- Sin logo de la UC (no está en el repo; C100 sigue pendiente) ni NRC (pendiente). Sin voz ni cámaras: la rúbrica pide cámara y nombre completo de los 4 → grabar encima en la edición.
- Fallos corregidos por el camino: Edge restauraba la pestaña anterior al matarlo y las diapositivas se grabaron en una pestaña de fondo (ahora cierre limpio por CDP `Browser.close` y pestaña nueva); `--start-fullscreen` no se aplica al conectar por CDP (ahora `Browser.setWindowBounds` fullscreen); `about:blank` blanco al iniciar cada clip (ahora página oscura).

**PR #5 fusionado en `main`** (2026-11-10 07:36 UTC, commit 27ef69f, bypass del administrador a pedido del usuario). CI del PR 12/12 en verde. El video (`exportados/video/green-ai-unidad-III.mp4`) queda solo en local y en el Drive del equipo, no en GitHub.

**Guion sincronizado con el video (2026-11-10):** `GUION-VIDEO-UNIDAD-III.md` §0.5 (voz y cámara encima del video, tramos por integrante según su rol), §2.2, §5 (locución por minuto real, con las cifras que se ven), §8 y marcas de YouTube con los minutos de 24:28. Detectado: la tabla del doc 08 que sale en el Ep. 4 no coincide con §6.2 (433/447): pendiente actualizar el doc 08.

## 2026-11-10 noche — video subtitulado
- Guion §5 ampliado (subagente Sonnet, revisado: cifras contrastadas con fotogramas; corregidos errores 0,5 y respuesta «Mantener capacidad / Lista para revisión humana» en 16:38).
- Corte 0:44,5–0:46,5 y desplazamiento −2 s de los minutos del guion y de `descripcion-youtube.txt`.
- Nuevo `herramientas_IA/video/guion_a_srt.py` (188 subtítulos); render `green-ai-unidad-III-subtitulado.mp4` (local/Drive, no en GitHub). Revisión por fotogramas; la revisión visual completa la hace el equipo.

## 2026-11-11 — Revisión de Dina al informe corregido (Unidad III)
- Hallazgos verificados contra `entregables/informe-corregido/informe-unidad-III.md`. Ciertos: tablas sin «Tabla N», criterios de HU sin formato BDD, PMV3 hasta el 12/12 (texto y 3 Gantt), Anexo A sin guion y Trello sin nomenclatura PMVn-HUxx. Ya cumplidos: árbol de problemas, pruebas por PMV y discusión. El código «AG-I06» que propuso Dina no está en la consigna, así que no se usó.
- Informe (subagente Sonnet, revisado por Claude):
  - 34 tablas numeradas;
  - 16 HU con criterios Dado/Cuando/Entonces;
  - párrafo de competencia al inicio de III y de V;
  - PMV3 del 17/11 al 30/11: Sprint 7 del 17/11 al 23/11 y Sprint 8 del 24/11 al 30/11, ambos de una semana, como adaptación al calendario lectivo;
  - Gantt nuevos `evidencias/gantt-planificado-2026-11.png`, `gantt-ejecutado-2026-11.png` y `cronograma-pmv-2026-11.png` (fuente en `fuentes/cronograma-planificado.puml`);
  - Anexo A con una tabla que relaciona la lista de cotejo con el guion. Los ítems 1–3 y 6–8 quedan «No cubierto en el guion» porque son del informe escrito.
  - Las fechas de las tareas 7.1–8.6 son una propuesta y hay que revisarlas.
- Fechas ≤ 30/11 (subagente Haiku) en `entregables/semana13/...md`, `docs/calidad/02, 05 y 06` y `llenar_modelo_furps.py`. `validar_trello.py` acepta títulos `PMVn-HUxx`.
- Word y Excel reexportados en `exportados/semana13/`:
  - informe: 102 páginas y 14 marcadores `CAPTURA-PENDIENTE`;
  - semana 13: 34 páginas y 11 marcadores.
- Pendiente: los cambios de la guía de Trello (títulos `PMVn-HUxx`, HU-08 para Ricardo, fechas) están en la rama local `worktree-agent-a8e294441df89aac0`, commit `f281f55`, y no se integraron. El working copy tiene cambios ajenos sin commit en `GUIA-TRELLO-POR-INTEGRANTE.md` (sección 0, export del 09/11). Antes de integrar, el dueño de esos cambios debe confirmarlos.

## 2026-11-11 (noche): PMV3 orientado a procesos, árbol de Dina y reorganización de carpetas
- La guía de Trello del usuario (miembro único por tarjeta) se combinó con la rama del subagente: títulos `PMVn-HUxx`, sección 2.4 y fechas ≤ 30/11 (`1ad36c8`). HU-08 queda como miembro único de Gina, como dice la versión del usuario.
- PMV3 reorientado a procesos de software (subagente Sonnet):
  - Sprint 7: proceso de desarrollo, calidad ola 2, CI/CD documentado, Trello/DoD.
  - Sprint 8: ola 3 y nueva medición, métricas del proceso, documento final con guía de uso, video, cierre el 30/11.
  - CO2e (HU-10), PDF y la ampliación de HU-16 pasan a trabajo futuro.
  - Gantt regenerados con `entregables/informe-corregido/fuentes/gantt_render.py`; EDT regenerada (`herramientas_IA/diagramas/edt-green-ai.puml`).
  - Capturas nuevas de proceso: C310–C313.
  - Anexo C con las observaciones del docente y una tabla de atención. El guion del Anexo A se quitó, a pedido del usuario.
- Ediciones de Dina incorporadas: el árbol de problemas en §1.1 (Figura 1; las demás figuras se corrieron +1) y las mayúsculas de la portada. No se aplicaron dos: su «multirecurso» (lo correcto es «multirrecurso») y su RMSE, que en su Word quedó roto.
- Reorganización por preferencia del usuario, registrada en `AGENTS.md`. La documentación del equipo va solo en `guias/` (guías del docente), `entregables/` (fuentes .md) y `exportados/` (Word/Excel versionados; video no). Movimientos:
  - `entregables/word/` → `exportados/semana13/`
  - `entregables/trabajos-previos/` y `guias/TrabajosDesarrollados/` → `docs/historico/`
  - guía y revisión de Trello → `entregables/trello/`
  - guion → `entregables/video/`
  - guía rápida → `entregables/guia-de-uso/`
  - Commit `7b6f600`. Rutas actualizadas con sed y verificadas solo con grep.
- Word reexportado: `exportados/semana13/…-CORREGIDO.docx`, 109 páginas, 35 tablas, 18 marcadores `CAPTURA-PENDIENTE` (14 + C310–C313). Las exportaciones viejas de `exportados/semana13` se guardaron en el scratchpad antes de sobrescribirlas.

## 2026-11-11 (cierre): guías de las semanas 14 y 15-16 y Gantt del PMV3
- Guías nuevas en `guias/semana14/` y `guias/semana15-16/`, con su índice en `guias/README.md`. Los `.md` de «Cartel científico» y «Poster-ejemplo-1/2», que estaban vacíos, se reemplazaron por transcripciones de los PDF del docente, que solo traen imágenes. Las hizo un subagente Haiku; algunas cifras pequeñas del póster 2 son aproximadas.
- PMV3 replanificado según la lista de cotejo de la Unidad IV:
  - Sprint 7: ingeniería inversa (fases 1–4), proceso de desarrollo y CI/CD, ola 2 de FURPS+/OWASP, rendimiento y métricas de ML, Trello/DoD y preparación de pruebas con usuarios, borrador del informe final y del reporte ICACIT.
  - Sprint 8: ingeniería inversa (fases 5–7), ola 3 y nueva medición, pruebas con usuarios y acta, informe final con guía de uso, artículo en inglés con trazabilidad, póster y video con 7 operaciones, cierre el 30/11.
- Cambios en el informe (Sonnet): Gantt planificado y ejecutado regenerados (`fuentes/gantt_render.py`); cronograma regenerado con PlantUML (`.tools/plantuml/plantuml.jar`); la Tabla 30 de VIII.2.3 detalla la evidencia prevista para los indicadores 8–10.
- Aviso: el eje del Gantt sigue la línea base (Sprint 7 = «Sem 13»). El docente lo llama semana 14 porque el calendario se adelantó una semana, como explica VII.5.3.

## 2026-11-11 (22:40): capturas automáticas
- Herramientas nuevas en `herramientas_IA/capturas/`:
  - `capturar_web.py`: Chrome headless con perfil temporal vacío, en modo claro y en segundo plano. Solo sirve para páginas públicas o locales; no usa sesiones.
  - `terminal_a_png.py`: convierte en imagen la salida REAL de un comando, recortada sin modificarla.
- Pruebas ejecutadas hoy, todas en verde:
  - frontend: `node --test`, 48/48;
  - Prediction: `pytest`, 100 passed;
  - Data Processing: `pytest`, 121 passed y 8 skipped;
  - Monitoring: `mvnw -B verify`, 112 tests y BUILD SUCCESS.
  - Gateway Go no se ejecutó: no hay Go local y Docker Desktop estaba apagado.
- Capturas insertadas en el informe:
  - C101: SQL en GitHub;
  - C301: suites de pruebas;
  - C303: MLflow, run `random_forest_15m`, servido localmente con `mlflow ui` en el puerto 5055;
  - C304: `/alerts` de Prometheus en Render, que tiene 6 reglas (4 de operación y 2 de demostración);
  - C305: Swagger de Prediction en Render;
  - C311: GitHub Actions.
- Capturas insertadas en semana 13: S02, S03, S05, S09, S10. Las imágenes están copiadas en `entregables/semana13/evidencias/`. En S03 se aclaró el texto de las «cuatro reglas».
- Faltan:
  - por sesión iniciada: app web (S01, S06, C306–C308, S08), Trello (C201–C204, C312, C313) y Render (S04);
  - por Docker: C302 (smoke) y S07 (cabeceras de nginx);
  - el logo (C100/S00);
  - C310: PR con revisión, planificado.
- Word reexportados: el informe tiene 113 páginas y 12 marcadores pendientes; semana 13 tiene 36 páginas y 6 marcadores.

## 12/11/2026 — Capturas extraídas del video de la Unidad III
- `ffmpeg -ss <t> -i exportados/video/epN-*.mp4 -frames:v 1 -vf crop=1920:1030:0:0` → 8 PNG en `entregables/informe-corregido/evidencias-nube/` (S01 y S06 copiadas también a `entregables/semana13/evidencias/`). Tiempos: ep1 21 s, ep2 37 s y 97 s, ep4 115 s, ep5 30 s y 70 s, ep6 10 s y 60 s.
- Insertadas en el informe (C201, C202, C302, C306, C307, C308) y semana 13 (S01, S06). Pies de figura VII.6.1, VIII.4 y VIII.31 ajustados a lo que la imagen muestra realmente.
- Reexportados: informe 116 páginas, 6 marcadores; semana 13 37 páginas, 4 marcadores.
- Pendientes: C100/S00, C203, C204, C310, C312, C313, S04, S07, S08.

## 12/11/2026 — Sprint 7: rama de trabajo y PR #6 (para C310)
- Worktree `../green-ai-s7`, rama `sprint7/7.2-proceso-pr` desde `origin/test` (no incluye los commits locales de `test` sin publicar). Commit 7de9a15: `.github/pull_request_template.md` con la DoD del equipo (tarea 7.2, proceso de desarrollo).
- Push de esa rama y PR https://github.com/woshtsu/green-ai-workspace-cld/pull/6 (`sprint7/7.2-proceso-pr` → `test`), autorizado por el usuario. La cuenta activa de `gh` (R772-cpu) no tiene permiso: se usó `GH_TOKEN=$(gh auth token --user woshtsu)` solo para el comando, sin cambiar la cuenta activa.
- Falta para C310: CI en verde en el PR y la aprobación de otro integrante (el autor no puede aprobar su propio PR). Después, capturar la pestaña «Conversation» o «Files changed» con la revisión aprobada y fusionar.
- Logo C100/S00: el usuario dice que lo agregó, pero no se encontró en el repo ni en Descargas/Escritorio/Imágenes; el informe estaba abierto en Word (archivo `~$…`), así que no se reexportó para no pisar cambios.

## 12/11/2026 (00:40) — Logo, PR #6 y nginx
- Logo UC del usuario (RGB con fondo negro, logo gris 34) convertido a PNG transparente con PIL → `logo-uc.png` en las carpetas `evidencias/` del informe y de semana 13; reemplaza C100 y S00.
- C310: captura del usuario del PR #6 (abierto, sin revisión) insertada con pie honesto. CI del PR: 6/6 checks en verde (`gh pr checks 6`).
- S07: captura del usuario de `nginx.conf` en GitHub insertada como evidencia de configuración.
- C203: el Daily del 09/11 no se completó en Trello; la lista pide un Daily real posterior, sin retrofechar.
- Reexportados: semana 13 (38 páginas, 2 marcadores: S04, S08) e informe (116 páginas, 4 marcadores: C203, C204, C312, C313; portada con el logo revisada en PDF).

## 12/11/2026 (mediodía) — Capturas del equipo y S08
- Insertadas C203, C204, C312 (2 imágenes), C313 y S04 con pies que describen lo que se ve (C203: solo comenta la Scrum Master; C313: sin checklist visible). Párrafo de Daily en VII.6 ajustado a lo que consta en Trello.
- S08: navegador integrado en https://woshtsu.github.io/green-ai-workspace-cld/login.html → `window.supabase` = object, Font Awesome y supabase-js con `integrity` cargados, consola sin mensajes. `dashboard.html` sin sesión redirige a login; se cargaron sus scripts con el mismo `integrity` (supabase-js 2.117.1 y chart.js 4.4.8): ambos «integridad OK», `window.Chart` = function. Imagen con `terminal_a_png.py`.
- Reexportados: informe 117 páginas, semana 13 38 páginas, **0 marcadores CAPTURA-PENDIENTE**. Siguen NRC-PENDIENTE y VIDEO-URL-PENDIENTE si aplican.

## 12/11/2026 (tarde) — PR #6 fusionado y Word para revisión del equipo
- PR #6 fusionado en `test` (02bb985) por woshtsu; `gh pr view 6` → 0 reviews: no hay aprobación formal registrada. C310 reemplazada por la captura del PR fusionado, con pie honesto.
- `md_a_docx.py`: nuevo prefijo `PENDIENTE-EQUIPO` (mismo recuadro amarillo, no cuenta como captura). Anexo A: recuadro con el enlace del video pendiente (en edición, se subirá a Drive). Tabla del Anexo C (7.2) actualizada.
- Informe reexportado: 118 páginas, 0 capturas pendientes; quedan el recuadro del video y NRC-PENDIENTE en la portada.

## 12/11/2026 (tarde) — test sincronizada y publicada
- `git merge origin/test` (trae el PR #6) → 857c82c; push a `origin/test` autorizado por el usuario (con el token de woshtsu, sin cambiar la cuenta activa de gh). `origin/test` = `test`.
- En el remoto están `exportados/semana13/` (informe corregido .docx, semana 13 .docx y modelo FURPS+ .xlsx) y el PDF de semana 12. `exportados/video/` sigue ignorado (el video va a Drive).
- Worktree `../green-ai-s7` y rama local `sprint7/7.2-proceso-pr` eliminados (ya fusionada).

## 12/11/2026 (13:00) — Enlace del video y PDF
- Anexo A: enlace del video en Google Drive (carpeta) dado por el usuario; recuadro PENDIENTE-EQUIPO retirado; Anexo C 7.2 «Atendido».
- Word reexportado (117 páginas) y PDF generado con Word (`ExportAsFixedFormat`, marcadores desde títulos): `exportados/semana13/Porras-Huaman-Barrera-Quintana-informe-unidad-III-CORREGIDO.pdf`, 117 páginas, enlace en la p. 108. Único pendiente en el texto: NRC-PENDIENTE (portada).

## 12/11/2026 (tarde) — NRC 30170 y nombre «Claudio»
- NRC 30170 en las portadas del informe y de semana 13. El usuario pidió nombrar al asistente «Claudio»: portada «Claudio (Claude de Anthropic, …) – asistente/agente de IA…», se mantiene explícito que es IA.
- Reexportados ambos Word y el PDF. El primer intento falló al guardar el informe (OSError: Word aún tenía el archivo) y se subió por error un .docx sin formato (153 p., commit 12d39ab); corregido en el commit siguiente: informe 117 p., PDF 117 p., NRC y «Claudio» en la p. 1, 0 «PENDIENTE».

## 15/11/2026 — Evidencias reales en lugar de texto, Figuras 7/8/VIII.2 y cifras corregidas
- Política del docente: solo valen capturas de la máquina real o de producción. Nueva herramienta `herramientas_IA/capturas/captura_ventana.ps1`: abre una consola real (conhost), ejecuta el comando, captura la ventana con PrintWindow y la cierra. `terminal_a_png.py` queda en desuso para entregables (es un render, no una captura).
- Renders retirados: C301 (suites), S10 y S08. Nuevas capturas reales (subagentes Sonnet + Claude), todas revisadas:
  - Suites: C301a Prediction 100 passed; C301b Data Processing 121 passed, 8 skipped; C301c Monitoring 112, BUILD SUCCESS; C301d Gateway Java 12; C301e Gateway Go 32 PASS (`go test -race`, Docker golang:1.25); S10 Frontend 48/48; C301f Simulator 10 OK (Docker python:3.12; pyproject exige >=3.12). Total 435 aprobadas (antes el informe decía 333 y semana 13 «415+»).
  - Semana 13: S05b (Select-String de textos de la guía), S07a (`nginx -t`), S07b (`curl -sSI` con cabeceras), S08b (hash SRI = integrity, 3 recursos), S09b (17 `uses:` fijados por SHA). Bloques «Resultado obtenido» eliminados.
  - Métricas del informe: M01 pipeline seed 42 (Tabla 26 coincide salvo latencia), M02 pandas sobre BD_GreenAi.xlsx (Tabla 2 coincide), M03 `docker images` (2,85 GB / 510 MB / 520 MB / 16,2 MB), M04 `docker stats` (Monitoring 239 MiB, DP 90 MiB, Go 8 MiB, Java 286 MiB, Prediction 141 MiB), M05 `run_experiment.py` (n=126 = 129−3), M06 `promtool` (6 reglas).
- Correcciones de cifras: latencias de la Tabla 26 (las anteriores no tenían fuente; ahora las de la corrida capturada), Go 30→32, 333→435, Python del simulador 3.12, 4→6 reglas de alerta, Tabla 31 ΔSLA −6,35 pp, energía −0,17/−0,16/−0,13 %, reducción relativa 40,0 %, Monitoring ~239 MiB; semana 13 114→121 y 415+→435.
- Figura VIII.2: el PNG era totalmente negro (extracción perdida); reemplazado por ecuación nativa. Figuras 7 y 8 mostraban un diseño de 13 tablas que nunca se implementó (no hay SQL en el repo): Figura 7 = nuevo modelo lógico (`fuentes/modelo-logico-green-ai.puml`), Figura 8 = captura del visualizador de esquema de Supabase exportada por el usuario (`evidencias-nube/captura-supabase-esquema-fisico.png`).
- Riesgo observado: la tabla `usuario` de Supabase tiene columnas `password` y `password_hash` (tarjeta de Trello «Revisar RLS Supabase y password» vencida el 11/11).
- Reexportados: informe 123 páginas (Word y PDF revisados en las páginas de las Figuras 7, 8 y VIII.2), semana 13 38 páginas. Docker Desktop quedó encendido; el stack local se bajó.
- Sin captura todavía: consola DevTools real (S08 original, bloqueada por Cloudflare en el gateway), latencias locales <30 ms Java / <4 ms Go y cold start ~60 s de semana 13 (filas M-P01).

## 19/11/2026 — Sprint 7: ola 2 implementada (subagentes en worktrees) y guías de semana 14
- Zips del usuario («FURPS+ Y OWASP», «green-ai-ingenieria-inversa») extraídos en `guias/semana14/` (sin secretos: las coincidencias eran cursores de paginación y un ejemplo truncado) y zips borrados.
- Contrato común: `docs/contratos/sprint7-ola2.md`. Tras el hallazgo H-01 (Prediction/Data Processing accesibles en Render sin Gateway) se añadió el secreto compartido `X-Green-Gateway-Secret` = `GATEWAY_SHARED_SECRET` (falla cerrado con 503).
- Antigravity (`agy_task.py`) falló dos veces sin cambios: 1) intentó ejecutar un comando (bloqueado por ALWAYS_DENY), 2) una lectura de archivo denegada en headless. El encargo S-01 pasó a un subagente Sonnet.
- Integrado en `test` (cherry-pick; las ramas de subagentes partían de `main` 27ef69f, con código idéntico a `test` salvo 2 líneas de docs):
  - frontend `6ed72e1`: tabla accesible U-02, etiquetas F-06, botón PDF, panel de decisiones HU-07 (textContent, sin innerHTML).
  - data-processing `e882e67`: `format=pdf` con puerto ReportRenderer + fpdf2 2.9.0 (Pillow 12.2.0 por wheel cp314). Imagen 426 → 498 MB.
  - simulator `745fd72`: puertos en application/ports.py, composición en adapters; md5 de samples.jsonl idéntico con seed 42.
  - prediction `41fb923`: decisiones HU-07 (src/decisions, SQLite, migración 001 no aplicada, .env.example con GATEWAY_SHARED_SECRET vacío).
  - gateways `69da20b`: rutas `/api/recommendations/v1/recommendations/{uuid}/decisions`, IdentityHeadersFilter (Java) y cabeceras repuestas (Go).
- Pruebas reales capturadas (consola, 19/11): Prediction 116, Data Processing 128 + 8 skipped, Gateway Java 19, Gateway Go 40 PASS, Simulator 14, Frontend 63, Monitoring 112 → 492 aprobadas. Capturas `entregables/informe-corregido/evidencias-nube/captura-S7-*.png`.
- Arranque en frío Render medido (`herramientas_IA/operacion/medir_arranque_frio.ps1`): 1.ª petición 12,6–69,5 s, 2.ª < 0,8 s. Doc `docs/operacion/mlflow-y-precalentamiento.md` (F-04, P-01).
- Entregables: `entregables/semana14/reporte-icacit.md` (7.6) y `entregables/semana14/sprint7-ola2-implementacion.md`.
- Pendiente (requiere autorización o sesión del equipo): despliegue a Render y `GATEWAY_SHARED_SECRET` remoto, migración en Supabase, F-01 RLS/`password`, F-03 sesión real en /dev/, escaneo axe/Lighthouse, R-01 carga en staging, revisión del PR por otro integrante. difftest Java↔Go no se ejecutó contra el stack.

## 12/11/2026 (noche) — Semana 13: OWASP Top 10:2021 → 2025
- Motivo: el entregable de semana 13 (no el informe corregido) usaba OWASP Top 10:2021; debe usar la edición vigente https://top10.owasp.org/2025/ (lista verificada en la web oficial).
- Mapeo oficial: SSRF (A10:2021) absorbida en A01:2025; A05→A02 Security Misconfiguration; A06→A03 Software Supply Chain Failures; A02→A04; A03→A05; A04→A06; A07/A08/A09 renombradas; **A10:2025 Mishandling of Exceptional Conditions es nueva**.
- A10:2025 evaluada por inspección estática del código (sin pruebas en ejecución): Parcial (3), 8,0/10. Nuevo hallazgo **OW-13** (ola 3, Ricardo Porras, 30/11/2026): `recover` en gateway-go, manejador global/`server.error.include-*=never` en el Gateway Spring, pruebas de cuerpos 500 genéricos y timeouts uniformes en el frontend.
- Puntajes: seguridad 0–100 79,0 → 83,5 (antes 80,5 → 85,0); matriz OWASP 28/34/48 de 50; global 198/208/244 de 250 (79,2 % / 83,2 % / 97,6 %; antes 80,0 % / 84,0 %).
- Corregida una incoherencia previa: el .md mostraba A01 y A02:2021 (ahora A01 y A04:2025) como «Parcial (3)», pero el Excel y los totales los contaban como «No cumple (1)». Se alineó el .md con el Excel.
- Archivos: `entregables/semana13/semana13-calidad-furps-owasp.md`; nuevo `docs/calidad/08_reclasificacion_owasp_2025.md` (clasificación vigente); nota al inicio de `docs/calidad/04–07` (se conservan como registro histórico 2021); `herramientas_IA/calidad/llenar_modelo_furps.py` (lista 2025).
- Exportados: `MODELO-FURPSPLUS-Green-AI.xlsx` (salida: Inicial 198, Actual 208, Esperado 244 de 250) y `…-semana13-calidad-FURPS-OWASP.docx` (39 págs., 0 capturas pendientes; `md_a_docx.py --encabezado "Green AI · Semana 13: calidad FURPS+ y OWASP"` + `actualizar_word.ps1`; el primer `actualizar_word.ps1` dio COMException, al reintentar terminó OK). También se añadieron líneas en blanco antes de 4 listas que pandoc unía al párrafo (§5, §6.2, §6.4).
- Entorno `.tools/docx` recreado en esta máquina (ignorado por Git).

## 12/11/2026 (noche, 2) — Semana 13: roles alineados y reparto de revisión
- Tabla de roles (§4.3) alineada con el acta de constitución y la gestión del proyecto: Jhonny PO (documentación, pruebas, gobernanza); Gina Scrum Master y ML Lead; Ricardo backend, contratos e integración (Lead Backend & MLOps); Leonid infraestructura, Docker y observabilidad, con UI/UX. Se retiraron etiquetas que no figuraban antes («Especialista en Ciberseguridad», «Ingeniero de Frontend y UX»). Los factores asignados no cambian.
- Responsables OWASP iguales en el Word y el Excel (antes diferían): OW-A01 Ricardo (con el dueño de Supabase) 23/11; OW-A04 Gina (con el dueño de Supabase, por el Excel del dataset) 23/11; OW-A06 y OW-A09 Ricardo 23/11; OW-A07 Leonid 30/11; OW-A10 Ricardo 30/11. Los FURPS+ ya coincidían con 01_auditoria_furps.md.
- Nuevo `entregables/semana13/REVISION-POR-INTEGRANTE.md`: qué secciones del Word, filas del Excel y documentos 01–08 revisa y confirma cada integrante, con una tabla de confirmación. El plazo lo fija Gina.
- Reexportados: Excel (198 / 208 / 244 de 250, sin cambios) y Word (40 págs.). Revisada en el PDF la página de la tabla de roles.
- Decisión del usuario: `docs/calidad/01–08` se quedan en `docs/calidad/` (no se mueven a `docs/`).

## 12/11/2026 (noche, 3) — Semana 13 cerrada y exportada
- Revisiones del equipo aplicadas (Jhonny, Gina, Leonid, Ricardo). Decisiones: M-F11 Ricardo 18/11; M-U07 09/11; M-R05 Ricardo 13/11 (sin decisión explícita: fecha de la auditoría); M-P01 Leonid; M-S01 Ricardo 23/11; OW-A04 30/11.
- M-R01 → Parcial (Prediction usa {code, message}). Cifras finales: FURPS+ 168 → 172 / 200 (ponderado 84,78 → 86,28; el «85,00 ponderado» anterior no seguía las ponderaciones); global 196 → 206 → 244 de 250.
- S11/S12 (consola de Supabase, tomadas por el equipo) verifican OW-01 y OW-03. Evidencias S11–S48c en `entregables/semana13/evidencias/` y anexo §13 del Word; mapa en `docs/evidencias/semana13-mapa-evidencias.md`, salidas en `docs/evidencias/semana13-salidas/`. Descartadas: S42 (duplicada), S47 (mostraba un correo), S49 (Render gratis no muestra memoria).
- LICENSE MIT añadido (M-PL05). §9.7 con la salida real de Leonid. Enlaces del §12 fijados a la etiqueta `semana13-entrega`; Ola 1 enlazada al commit d24d86f.
- `llenar_modelo_furps.py`: toma «Evidencia: Sxx» del Word y en «3-Esperado» escribe la meta. Exportados: Excel, Word (54 págs.) y PDF del Word. `actualizar_word.ps1` falló dos veces con COMException porque el usuario tenía el Word abierto; a la tercera, OK.
- No ejecutado aquí (sin pytest/Go/Maven): suites de backend; el equipo dice haberlas verificado en su equipo (S50a–d pendientes si se piden).

## 19/11/2026 — Merge con origin/test (revisión de semana 13 del equipo)
- `origin/test` traía 5 commits de «estudianteuc» (12/11): semana 13 migrada a OWASP Top 10:2025, evidencias S37–S48, Word y PDF de entrega final. Conflictos resueltos así: semana 13 = versión del equipo como base + reaplicadas las capturas reales del 15/11 (§9.5–9.10 sin bloques «Resultado obtenido») y las cifras verificadas (435 pruebas, Go 32, DP 121 + 8). La verificación de nginx de Leonid (12/11) queda citada en texto. Pendientes del equipo S50a–S50d cubiertos con capturas reales (S50a–S50e). HANDOFF: unión de ambas partes.
- Semana 13 reexportada (56 páginas, Word y PDF) desde el Markdown fusionado.

## 19/11/2026 (noche) — PR #7, delegación y guía de despliegue
- PR https://github.com/woshtsu/green-ai-workspace-cld/pull/7 (`test` → `main`), revisor propuesto Jhonny. Colaboradores con acceso: woshtsu (admin) y reit-art (write); `main` sin protección de rama.
- Gateway en Render comprobado con curl: health 200, API sin token 401, CORS 200 → sin bloqueo de Cloudflare; no se crea otro gateway.
- `usuario.password`: ningún código la usa (`git grep`). SQL para hashear con pgcrypto (bcrypt), borrar la columna y cerrar RLS/grants en `docs/operacion/despliegue-ola2-secreto-y-supabase.md` (lo ejecuta Ricardo). El Excel público también la contiene (OW-04): opción A propuesta, no ejecutada.
- Para el equipo: `entregables/semana14/pasos-revision-pr-ola2.md` y `entregables/semana14/delegacion-sprint7.md` (Jhonny revisa PR, Leonid valida /dev/ y Lighthouse, Gina Trello/Daily/Review).

## 25/11/2026 — «No me deja aprobar» (403) y PR #7
- PR #7 aprobado por CristhianQuintana (Jhonny) y fusionado en `main` (51234b4) con 12 checks en verde. C310 del informe = captura del PR #7 aprobado + fusionado (Figuras VIII.36 y VIII.36.a). Informe reexportado: 124 páginas.
- Causa del 403 al pulsar «Aprobar» con rol OPERATOR: los servicios de Render (rama `test`, autoDeploy **off**) siguen en commits del 07–09/11 (gateway Go b7f7712, prediction 886b034, data-processing 5c6dd2d). GitHub Pages sí publicó el frontend nuevo; el gateway viejo no conoce la ruta de decisiones y responde 403. No es un problema de rol.
- Frontend: `friendlyError` distingue 403 con rol ADMIN/OPERATOR (función no desplegada), 404 y 503; prueba nueva (64/64).
- Pendiente: desplegar manualmente gateway, prediction y data-processing desde `test` (con `GATEWAY_SHARED_SECRET` configurado en gateway y prediction).
- 25/11 20:28: el usuario configuró `GATEWAY_SHARED_SECRET` en gateway y prediction («Save only»). Despliegue manual vía Render API de gateway-dev, prediction-dev y data-processing-dev con `c807af9` → los tres `live` a las 20:30. Verificado con curl: Prediction directo con cabeceras falsas → 401 «Petición no originada en el Gateway» (secreto activo); gateway ruta de decisiones sin token → 401; Data Processing `format=pdf` → 200 `application/pdf` (%PDF-1.3).
- Usuario VIEWER creado por el usuario con SQL en Supabase (auth.users + auth.identities + user_roles=VIEWER); se le dio SQL para cambiar correo, nombre y la contraseña (la inicial quedó escrita en el chat).

## 25/11/2026 (noche) — Entrega S15: informe final Unidad IV y póster
- `entregables/semana15/informe-unidad-IV.md` generado con `herramientas_IA/exportacion/construir_informe_iv.py` (base: informe corregido de la U-III + `informe_iv_secciones.md`). Mejoras ICACIT Alta aplicadas: Tabla 4 y Tabla 33 con el estado real (H-01 mitigado solo en rutas de decisiones; H-02/F-01 sin verificar; F-03 parcial; decisiones en SQLite efímero), ODS 13 como método de estimación sin reducción medida, Tabla 32 reducida a lo verificado (Windows 11 + contenedores Linux, Render), dato «1 000 a 8 000» marcado como referencial no verificado. §VIII.2.3 reescrita con los resultados reales del PMV3 (Tabla 30 y 30.a, Figuras VIII.38–47), OE4 y su conclusión actualizados, Anexo A (mismo video de la U-III, póster) y Anexo D (correspondencia con la plantilla). Resumen: 248 palabras.
- Nueva captura real `entregables/semana15/evidencias/captura-S15-ola2-render-401.png` (25/11 22:11, `captura_ventana.ps1`): Prediction directo con cabeceras falsas → 401 «Petición no originada en el Gateway»; Gateway sin token → 401. Primer intento dio 422 por comillas del JSON en POST; se repitió con GET.
- Exportado: DOCX (`md_a_docx.py`), `actualizar_word.ps1` OK (129 págs.), PDF con Word COM `ExportAsFixedFormat` (129 págs.): `exportados/semana15/Porras-Huaman-Barrera-Quintana-informe-unidad-IV.pdf`. Revisadas con pypdfium2 las páginas 1, 96, 101 y 104. Pies de figura «Figura» quedan a la derecha de la imagen (mismo comportamiento que en la U-III).
- Póster (subagente Sonnet, revisado): `entregables/semana15/poster/poster-green-ai.html` → `exportados/semana15/poster-green-ai.pdf` y `.png` (A1, Edge headless). Cifras cotejadas con el informe (MAE 4,61/3,74/3,22). Sin QR (no hay paquete qrcode en .tools/docx).
- Pendiente del equipo: recuadro PENDIENTE-EQUIPO en §VIII.2.3 (acta de usuarios finales, indicador 9). F-01, F-03 y migración de decisiones a Supabase siguen pendientes.

## 25/11/2026 (noche, 2) — Congreso (CHG-001-2026) aplicado al informe final
- Fuente del congreso: `guias/congreso/` (consigna S14 y memorias con 2 ponencias: BIM/ANIN y satelital/UBA). Elegida la satelital (está en la lista de la consigna). Hallazgo: el modelo de energía omite la refrigeración (PUE implícito 1,0; Uptime Institute 2024: 1,56). CHG-001-2026: puerto `ClimaExternoPort` + adaptadores NASA POWER y sintético; HU-17 y HU-18; PMV3/Sprint 8; 26 h-H; aprobado, **no implementado**.
- Informe del congreso: `entregables/semana15/congreso/informe-congreso.md` → `exportados/semana15/Porras-Huaman-Barrera-Quintana-informe-congreso.pdf` (6 págs., sin filetes, con la foto de Ricardo). Resumen para el equipo: `entregables/semana15/congreso/resumen-hallazgo-equipo.md` → `exportados/semana15/resumen-hallazgo-congreso-equipo.pdf` (2 págs.).
- Informe final reexportado (136 págs.): §VII.8 (Tabla VII.8), refs [15] y [16], trabajo futuro, Anexo D ampliado, Anexo E (foto `entregables/semana15/evidencias/foto-congreso-ricardo-porras.jpg`, convertida desde webp). Quitado el recuadro PENDIENTE-EQUIPO (el texto sigue diciendo que no hay acta). Pies de figura en párrafo propio.
- `md_a_docx.py`: nuevas opciones `--indices` (índices de tablas y figuras por estilo «Leyenda Tabla/Figura») y `--sin-filetes`. Fallo encontrado: con `\t "Estilo,1"` los índices salían vacíos en Word en español; se corrigió con `;` como separador.
- Revisado en PDF: índice de figuras (p. 6), Tabla VII.8 (p. 75), Anexo E (p. 136); congreso pp. 2 y 6.
- 25/11 (noche, 3): 6 fotos más de asistencia del equipo (19/11/2026, aulas UC, Zoom «Universidad Continental Eventos 4»; una muestra la diapositiva de la ponencia de A. M. Martínez) guardadas como `entregables/semana15/evidencias/congreso-evidencia-2..7.jpg` y en un collage (`congreso-evidencias-collage.jpg`). Añadidas como Figura E.2 (informe final, 136 págs.) y Figura 2 (informe del congreso, 6 págs.). Revisadas las últimas páginas de ambos PDF.

## 26/11/2026 — Observaciones del docente: auditoría y póster nuevo
- Auditoría de solo lectura con subagentes (ICACIT nuevo, informe U-IV, falsos positivos). Hallazgos principales: referencias duplicadas en Antecedentes, 7 conclusiones para 4 OE, FURPS+/OWASP con tres versiones contradictorias, 52 capturas web sin URL, no hay adaptador Supabase para decisiones HU-07, no se mide tasa de falsos positivos y `Inf` dice «>80 %» donde el umbral real es el P75 (52,09 %). El informe aún **no** se ha corregido. Decisiones del usuario y pendientes: `docs/CONTINUAR-EN-NUEVO-CHAT.md` (estado 26/11).
- Póster rehecho según plantilla azul y apuntes del docente (`guias/semana15-16/plantillas-poster/`): `entregables/semana15/poster/poster-green-ai.html` → `exportados/semana15/poster-green-ai.pdf` (1 página, A1) y `.png`, exportados con Edge headless y revisados visualmente. QR al video (Drive) generado con `segno` (instalado en `.tools/docx` con autorización).
- Sin verificar: lectura del QR con un teléfono, permisos de la carpeta de Drive, impresión de prueba (referencias y rótulos bajo 18 pt). Asignación de contenidos a las Unidades I–IV inferida (no se halló el sílabo). FURPS+/OWASP del póster = semana 13 (decisión del usuario); el informe U-IV aún muestra «no apto».

## 26/11/2026 (tarde) — Informe U-IV corregido en Markdown, sílabo y ajuste del póster
- Sílabo transcrito a `guias/silabo-taller-proyectos-1.md` (4 unidades; 4 competencias transversales + 3 específicas, además de 4 generales). Póster ajustado a esas unidades y competencias y reexportado; se revirtió un cambio de subagente para mantener FURPS+/OWASP de semana 13 (decisión del usuario).
- `entregables/semana15/informe-unidad-IV.md` es desde hoy la **fuente de verdad** (editado a mano); `construir_informe_iv.py` quedó bloqueado salvo `--forzar`. Integrado: referencias solo al final (1–17), discusión por entregable, 4 conclusiones, FURPS+/OWASP con hallazgos y correcciones y Anexos F–H (adaptadores), póster insertado, factores ponderados (Tablas 3.a–3.d, 8.0–8.47), wireframes del Cap. VI y prototipos (`entregables/semana15/wireframes/`, generador `herramientas_IA/exportacion/gen_wireframes.py`), capturas retiradas movidas a VIII.15.a–g.
- Verificación por script (subagente): 119 imágenes existentes, sin numeración duplicada, citas con entrada, aritmética de 55 tablas ponderadas correcta, resumen 236 palabras y abstract 200. **No** se exportó DOCX/PDF ni se ejecutaron pruebas de software. `graphify update` no ejecutado (runtime ausente en este equipo).
- Pendiente: validar puntajes de factores (juicio redactado por Claude); referencias [4], [5], [8], [9] sin citar; huecos de numeración VIII.35–37; Gantt, Tablas 23–24 y plan PMV3 aún dicen «planificado»; Tabla 8 llama alternativa a Go; confirmar que existe el artículo en inglés; evidencia de la corrección de `password`; difuminar correos (VIII.15.c–e) y contraseñas (VIII.13, Anexo B); enlace de la captura 401 solo existe en `test`; retoques menores de rótulos en wireframes; volver a ejecutar el ICACIT.

## 26/11/2026 (noche) — Reporte ICACIT reevaluado
- `entregables/semana15/reporte-icacit.md` (autoevaluación asistida por IA sobre el informe corregido, commit 9e2d172): 1 atributo satisfactorio y 6 parciales. Redactado por subagente (no pudo escribir el archivo; lo guardó Claude).
- Hallazgo crítico: el informe declara 80 640 muestras cada 15 s en `sample_dataset.json`; el repositorio tiene 864 registros de 5 min (3 días, 1 nodo). También: p95 3,5 s frente a RNF-02 < 2 s con HU-03 «Aprobado», H-03/H-04 confundidos, versiones de Spring/Go. El informe **aún no** se corrigió con esta lista (§5 del reporte). Sin exportar ni ejecutar pruebas.

## 26/11/2026 (cierre) — Traspaso a otra PC
- Usuario confirmó que el dataset de 14 días **no existe**; la corrección del informe queda como tarea 1 de `docs/CHECKLIST-OBSERVACIONES-2026-11-26.md` (no aplicada).
- Docente pide una imagen del MVP en el póster (una representativa o una por PMV): anotada como tarea 21, sin implementar.
- Añadidos: checklist, copias de las auditorías en `docs/evidencias/auditoria-20261126/` y `herramientas_IA/exportacion/render_poster.sh` (portable; probado, código 0). Push a `origin/test` autorizado por el usuario.

## 30/11/2026 — Póster: imágenes por PMV (observación del docente)
- `git pull` trajo el póster rehecho en el laboratorio (4b07e5d, 9e2d172, e2485a3). Observación del docente: «coloca una imagen, la más representativa del core del proyecto, o 3 de los PMV».
- Discusión c): la flecha «Ruta de continuidad» se sustituyó por 3 capturas reales recortadas (no wireframes): PMV1 `captura-S40-f01-metricas` (centro de operación, 50 servidores), PMV2 `captura-S48b-u08-paso2-prediccion` (CPU a 15 min, Random Forest), PMV3 `captura-S48c-u08-paso3-recomendacion` (recomendación bajo decisión humana) → `entregables/semana15/poster/img/pmv{1,2,3}-*.png`. El orden de continuidad (1–4) pasó a b), en dos columnas.
- Exportado con `render_poster.sh`: PDF de 1 página y PNG 2384x3370. El primer intento se desbordaba (capturas y referencia [6] cortadas); se corrigió compactando b) y llevando las etiquetas de los PMV al pie de la Fig. 6. Revisado el PNG.
- 30/11: ICACIT reejecutado con el prompt del docente (subagente Sonnet; reporte guardado por Claude porque el subagente no podía escribir): `entregables/semana15/reporte-icacit-2026-11-30.md`. El informe no cambió desde `9e2d172` → dictámenes iguales (6 Parcial, Herramientas Satisfactorio en riesgo). Apuntes del docente: 7 Cumple, 4 Parcial (2, 7, 10, 12), 3 No cumple (5 Gantt/% avance, 6 capturas sin URL, 14 falsos positivos). Plan de acción en §4: acciones 1–8 las puede hacer un agente en el texto; 9–14 requieren al equipo.

## 02/12/2026 — Informe U-IV corregido con el informe de Anemia Junín como modelo
- Modelo: informe de Procesos de Software (mismo docente), convertido con pandoc en el scratchpad; un subagente Sonnet lo comparó con el nuestro (solo lectura).
- Cambios en `entregables/semana15/informe-unidad-IV.md` (editado a mano, no con `construir_informe_iv.py`):
  - Dataset corregido a 864 registros: `sample_dataset.json` tiene 864 registros, 01–03/09/2026 a 5 min, `quality=ok` y `origin=simulated`, 2 con CPU > 80 %. Se reescribió la Tabla 29; se quitaron los inventados 78 059 y 2 581, el 3,2 % de ausentes y las 80 640 muestras (§VIII.1, §VIII.6, §X.1, comparativa).
  - Nueva subsección «Integración de los servicios Python con Supabase» (§VI.3, Tabla 13.a), escrita a partir del código: adaptador httpx→PostgREST, `historical_sources.py`, JWKS del Gateway y `X-Green-Gateway-Secret`.
  - Falsos positivos (§V.2): 1/8 = 12,5 %, con evidencia en `docs/TOOLS_EVALUATION.md` ejecución 03. Método para el modelo: umbral del 80 % y matriz de confusión, no concluyente con 2/864.
  - Tablas ponderadas 8.48 a 8.51 (WhatsApp, Meet, Drive, DevTools+curl) y filas en la Tabla 8.0.
  - Recomendaciones como §X.3, numeradas por prioridad; Tabla 0 «Control de cambios» con las 15 observaciones y su estado honesto (2 pendientes del equipo, 2 parciales y 1 por confirmar).
- Exportación: `md_a_docx.py --toc-antes "RESUMEN EJECUTIVO" --indices`. Luego `actualizar_word.ps1` falló con COMException al ejecutarlo vía bash con rutas relativas (el usuario tenía Word abierto con otro documento); con rutas absolutas desde PowerShell funcionó: 182 páginas. Revisadas con pypdfium2 las págs. 13, 57 y 81.
- El póster NO se modificó; contiene «80 640 muestras» y «nulos 3,2 % → 0,0 %». Queda a decisión del usuario.
- Guion de exposición por roles, solo local (excluido de git).

## 02/12/2026 (2) — Informe limpio, póster corregido y PR a main
- Un subagente Sonnet quitó unos 19 comentarios del informe dirigidos a la revisión («en atención a las observaciones docentes», «según el equipo, sin evidencia adjunta» → «corrección pendiente de evidencia», «Nota aclaratoria», rutas `docs/TOOLS_EVALUATION.md`) y redujo el Anexo C a la Tabla 35. Se conservaron las limitaciones y la honestidad experimental. Claude revisó el diff y quitó el último «3,2 % nulos» de la tabla de entregables; la interpolación existe en `process_metrics.py` y en `prediction/src/preprocessing`.
- Póster: «80 640 muestras» → «864 registros de 1 nodo, cada 5 min»; «nulos 3,2 % → 0,0 %» → «serie de referencia sin nulos». `render_poster.sh` dio un PDF de 1 página.
- Informe reexportado: 180 páginas. pypdfium2 confirma que ya no aparece «80 640»; se revisó a la vista la última página (Anexo H con el póster nuevo).
- Guion de exposición alineado (solo local).
