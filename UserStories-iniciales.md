# User Stories iniciales - LTI

## Introducción

Documento derivado del dossier `LTI-MHB.md` para preparar la fase de implementación inicial de Lean Talent Intelligence (LTI). Se recopilan historias de usuario priorizadas, backlog inicial, prompts experimentados, descargas técnicas y estimaciones necesarias para planificar el trabajo del equipo.

## Historias de usuario

### US-001 · Publicación inteligente multicanal

- **Narrativa**: Como recruiter senior quiero configurar y publicar una oferta en múltiples canales desde un único flujo asistido por IA para acelerar la captación y garantizar cumplimiento.
- **Objetivo de negocio**: Reducir el tiempo de publicación inicial a <24 h, asegurar coherencia de marca y cumplimiento normativo.
- **Stakeholders clave**: Recruiter, hiring manager, Talent Ops, job boards integrados.
- **Suposiciones**: Integraciones con job boards activas; plantillas de oferta y políticas de compliance cargadas.
- **Definición de listo (DoR)**: Oferta aprobada por hiring manager; canales priorizados definidos; reglas de etiquetado iniciales acordadas.

**Criterios de aceptación (BDD)**

- [ ] Dado que un recruiter completa los campos obligatorios, cuando solicita validación entonces el copiloto IA corrige tono, lenguaje inclusivo y salarios y propone ajustes.
- [ ] Dado que la oferta está aprobada, cuando selecciona más de un canal entonces LTI publica versiones optimizadas para cada formato y registra la URL.
- [ ] Dado que entran candidaturas, cuando el pipeline se activa entonces las automatizaciones etiquetan y asignan responsables según reglas vigentes.

**Definición de terminado (DoD)**  
APIs versionadas y cubiertas por tests contractuales; publicación auditada en `ActivityLog`; documentación funcional actualizada.

**Métricas de éxito**  
Tiempo medio a publicación, ratio de publicaciones exitosas sin reintentos, satisfacción del recruiter (NPS interno).

**Riesgos y mitigaciones**  
Fallos en APIs externas → reintentos con backoff; incumplimiento legal → regla de bloqueo y workflow con equipo legal.

---

### US-002 · Evaluación colaborativa en tiempo real

- **Narrativa**: Como hiring manager quiero que el panel de entrevistadores comparta feedback y scorecards en tiempo real con @menciones para tomar decisiones rápidas y alineadas.
- **Objetivo de negocio**: Incrementar el Net Collaboration Score y reducir el tiempo de decisión posterior a la entrevista a <48 h.
- **Stakeholders clave**: Hiring manager, recruiters, entrevistadores, IA coproductiva.
- **Suposiciones**: Servicio de colaboración activo; scorecards definidos por etapa; permisos configurados.
- **Definición de listo (DoR)**: Lista de entrevistadores asignada; criterios de evaluación aprobados; expectativas de turnaround comunicadas.

**Criterios de aceptación (BDD)**

- [ ] Dado que la entrevista está en curso, cuando un entrevistador actualiza un campo del scorecard entonces todos los conectados ven el cambio en menos de 300 ms.
- [ ] Dado que se menciona a un stakeholder, cuando se publica el comentario entonces recibe notificación contextual y enlace profundo.
- [ ] Dado que el IA copiloto detecta incoherencias, cuando resume la sesión entonces propone acciones o preguntas adicionales marcadas como sugerencias.

**Definición de terminado (DoD)**  
Persistencia con control de versiones, pruebas de carga ≥200 sesiones concurrentes, monitoreo de latencia y alertas configuradas.

**Métricas de éxito**  
Tiempo medio de decisión, tasa de participación plena en scorecards, porcentaje de comentarios con respuesta en menos de 12 h.

**Riesgos y mitigaciones**  
Latencia elevada → optimizar WebSocket y cache local; feedback sesgado → activar detector de bias y requerir revisión.

---

### US-003 · Automatización end-to-end con guardrails

- **Narrativa**: Como responsable de Talent Ops quiero diseñar y desplegar workflows no-code con nodos de IA y guardrails para operar procesos de selección completos sin intervención manual innecesaria.
- **Objetivo de negocio**: Aumentar la tasa de adopción de automatizaciones al 60 % y garantizar cumplimiento normativo automatizado.
- **Stakeholders clave**: Talent Ops, equipo legal/compliance, IA propietaria, sistemas externos (HRIS, assessments).
- **Suposiciones**: Acceso al módulo avanzado; políticas de compliance parametrizadas; event bus y conectores operativos.
- **Definición de listo (DoR)**: Casuística y SLA definidos; owners humanos para pasos críticos identificados; métricas requeridas alineadas.

**Criterios de aceptación (BDD)**

- [ ] Dado que Talent Ops diseña un workflow, cuando lo valida entonces el compilador genera grafo ejecutable con pruebas sintéticas exitosas.
- [ ] Dado que el workflow está en canary, cuando ejecuta nodos de IA entonces registra evidencias y fairness score.
- [ ] Dado que ocurre un fallo recurrente, cuando supera el umbral configurado entonces se activa rollback y se notifica al owner.

**Definición de terminado (DoD)**  
Versionado de workflows, dashboards de adopción y fairness publicados, documentación de plantillas disponible.

**Métricas de éxito**  
Tasa de ejecuciones completas sin intervención, número de incidentes mitigados automáticamente, fairness score promedio.

**Riesgos y mitigaciones**  
Automatización mal configurada → validaciones previas y sandbox; dependencia externa caída → rutas alternativas y reintentos.

---

### US-004 · Monitorización de sesgos y compliance en pipelines

- **Narrativa**: Como oficial de cumplimiento quiero visibilidad en tiempo real del fairness y cumplimiento de cada pipeline para intervenir proactivamente.
- **Objetivo de negocio**: Mantener los pipelines dentro de límites regulatorios y reducir incidentes de sesgo detectados ex post.
- **Stakeholders clave**: Compliance, Talent Ops, dirección, IA de monitoreo.
- **Suposiciones**: Políticas y umbrales cargados; datos de diversidad anonimizados disponibles; event bus emite métricas.
- **Definición de listo (DoR)**: Definición de métricas críticas y umbrales aprobados; fuentes de datos catalogadas.

**Criterios de aceptación (BDD)**

- [ ] Dado que se procesa un lote de candidaturas, cuando el fairness se desvía del umbral entonces se genera alerta con recomendaciones.
- [ ] Dado que un auditor requiere evidencia, cuando solicita reporte entonces el sistema genera exportación firmada con trazabilidad.
- [ ] Dado que se actualiza una política, cuando el pipeline se ejecuta entonces aplica la nueva regla sin redeploy manual.

**Definición de terminado (DoD)**  
Alertas automatizadas integradas en SIEM, paneles con histórico mayor a 6 meses, formación a usuarios clave completada.

**Métricas de éxito**  
Número de alertas atendidas en menos de 24 h, incidentes regulatorios, satisfacción del equipo legal.

**Riesgos y mitigaciones**  
Datos incompletos → pipelines de calidad de datos; falsos positivos → ajuste dinámico de umbrales supervisado.

## Backlog priorizado (WSJF)

Metodología: Weighted Shortest Job First (SAFe). Puntajes normalizados (1-25), tamaño estimado en story points (Fibonacci).

| ID | Título | Valor negocio | Urgencia | Reducción riesgo / oportunidad | Tamaño (pts) | WSJF | Prioridad |
| --- | --- | --- | --- | --- | --- | --- | --- |
| US-001 | Publicación inteligente multicanal | 20 | 12 | 8 | 5 | 8.0 | 1 |
| US-002 | Evaluación colaborativa en tiempo real | 18 | 15 | 10 | 8 | 5.4 | 2 |
| US-004 | Monitorización de sesgos y compliance | 15 | 8 | 16 | 8 | 4.9 | 3 |
| US-003 | Automatización end-to-end con guardrails | 22 | 10 | 13 | 13 | 3.5 | 4 |

## Prompts utilizados y conclusiones

### Prompt A · MoSCoW genérico
- **Prompt**: “Actúa como Product Manager de LTI. Con la documentación del archivo LTI-MHB.md, lista las historias de usuario clave y priorízalas usando MoSCoW. Indica para cada historia objetivo, dependencias y riesgos.”
- **Resultado**: Cobertura amplia de funcionalidades pero sin cuantificación; difícil comparar prioridades concretas.

### Prompt B · RICE orientado a métricas
- **Prompt**: “Con base en LTI-MHB.md, genera un backlog priorizado usando RICE. Estima Reach, Impact, Confidence y Effort con supuestos explícitos y ordena de mayor a menor score.”
- **Resultado**: Introduce métricas numéricas, aunque subestima urgencia regulatoria y colaboración; esfuerzo inconsistente entre historias.

### Prompt C · WSJF detallado (mejor desempeño)
- **Prompt**: “Analiza la documentación de LTI-MHB.md y construye un backlog inicial. Para cada historia define: narrativa ‘Como/Quiero/Para’, objetivos medibles, Valor de negocio, Urgencia (time criticality), Reducción de riesgo/Oportunidad, Tamaño (story points) y calcula WSJF. Entrega en tabla ordenada por WSJF y justifica los valores.”
- **Conclusión**: Prompt más efectivo al forzar contextualización con el lenguaje del dossier, equilibrar innovación y cumplimiento y considerar urgencia temporal alineada con el go-to-market ambicioso de LTI.

## Tickets de trabajo para US-002

| Ticket | Entregable | Responsable sugerido | Dependencias | Notas clave |
| --- | --- | --- | --- | --- |
| TK-002-01 · Descubrimiento funcional | Documentación de flujos colaborativos, matriz de permisos y KPIs | Product Manager + UX Research | Ninguna | Entrevistas con recruiters y hiring managers; definir métricas para Net Collaboration Score. |
| TK-002-02 · Diseño técnico colaboración | Especificaciones de eventos, modelo CRDT y contratos GraphQL/WebSocket | Tech Lead `collaborationService` | TK-002-01 | Incluir esquema de presencia, locking optimista y plan de resiliencia. |
| TK-002-03 · Backend real-time | Implementación en `collaborationService`, persistencia incremental y hooks del detector de sesgos | Equipo Backend (Elixir + Go) | TK-002-02 | Pruebas de carga ≥200 sesiones, tracing OpenTelemetry. |
| TK-002-04 · BFF & API | Mutations y subscriptions GraphQL con autorización granular | Equipo BFF | TK-002-02 | Contratos versionados y pruebas contractuales con frontend. |
| TK-002-05 · Frontend experiencia colaborativa | UI React para scorecards en vivo, @menciones y panel IA | Equipo Frontend | TK-002-04 | Uso de CRDT en cliente, estados offline, accesibilidad WCAG. |
| TK-002-06 · Observabilidad y QA | Dashboards, alertas, pruebas end-to-end y plan UAT | QA + SRE | TK-002-03, TK-002-05 | Escenarios de sesgo simulado, monitoreo de latencia WebSocket y tasa de errores. |

## Estimaciones de esfuerzo (Fibonacci)

| Ticket | Estimación (pts) | Justificación |
| --- | --- | --- |
| TK-002-01 | 3 | Descubrimiento acotado con entrevistas y definición de KPIs. |
| TK-002-02 | 5 | Diseño profundo de eventos, CRDT y contratos GraphQL/WebSocket. |
| TK-002-03 | 8 | Implementación concurrente con garantías de rendimiento y auditoría. |
| TK-002-04 | 3 | Ajustes en BFF, seguridad y pruebas contractuales. |
| TK-002-05 | 8 | UI colaborativa compleja con sincronización y accesibilidad. |
| TK-002-06 | 5 | Observabilidad, pruebas automatizadas y coordinación de UAT. |

**Total**: 32 puntos para la US-002, ideal para dividir en dos sprints según la capacidad del equipo.

## Próximos pasos

- Validar las estimaciones WSJF con stakeholders y ajustar supuestos de valor/urgencia.
- Refinar la US-002 en sesión de backlog grooming usando los tickets propuestos.
- Iniciar discovery técnico de la US-001, prioritaria por WSJF.
- Definir métricas y fuentes de datos para los KPIs de cada historia.
- Configurar tablero de trabajo con las historias y tickets priorizados.

