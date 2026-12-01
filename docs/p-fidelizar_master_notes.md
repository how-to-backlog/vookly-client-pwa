# 📋 Master Notes: p-fidelizar

> **Proyecto:** p-fidelizar  
> **Fecha de creación:** 2026-10-03 00:37  
> **Repositorio:** https://github.com/jerchufleitas/p-fidelizar  
> **Entorno:** Ubuntu WSL2 (/home/jesus/projects/p-fidelizar)  
> **Gobernanza:** Agente 1 (Arquitecto / Ejecutor) | Agente 2 (Anotador / Escriba)  

---

## 1. 🎯 Visión y Objetivos del Producto
- **Propósito:** Plataforma agnóstica de fidelización y retención de clientes por puntos y recompensas personalizadas para comercios independientes y cadenas pequeñas.
- **Público Objetivo:** Comercios de cercanía y locales independientes (1-5 sucursales) enfocado en 4 nichos clave: Cafeterías (CAF), Panaderías (PAN), Heladerías (HEL) y Barberías (BAR).
- **Valor Principal:** Identificación ultrarrápida en caja (<3 seg) vía número de teléfono (sin DNI ni app obligatoria) y re-engagement automático post-venta por WhatsApp.

---

## 2. 🏗️ Decisiones de Arquitectura, Stack y Convenciones
- **Stack Técnico:** 
- **Patrones de Diseño:** 
- **Reglas Estrictas del Proyecto:** 

---

## 3. 🔐 Credenciales, Endpoints y Variables de Entorno
- **URLs Locales:** 
- **Puertos:** 
- **Variables Críticas:** 

---

## 4. 📌 Estado Actual y Tareas Activas

### 🎯 Foco Activo: Manual de Marca Vookly (`FIDELIZAR-34`)

**Última actualización:** 2026-12-01

| Etapa | Estado | Resultado |
| :--- | :--- | :--- |
| **1. DECIDIR** | ✅ **CERRADA** | Las 4 preguntas respondidas (grill-me, 2 rondas, 13 decisiones) |
| **2. EXPRESAR** | 🟡 **MARCO ARMADO** | 5 decisiones con 41 casilleros esperando respuesta |
| **3. DOCUMENTAR** | ⚪ No iniciada | Depende de la 2 |
| **4. SISTEMATIZAR** | ⚪ No iniciada | Es `FIDELIZAR-35` (Design.md), no este work item |

**Archivo de trabajo:** `docs/manual_marca_decisiones.md` (línea 228 = Etapa 2)

**→ Ver `[NOTA-027]` para el detalle completo.**

---

> *Nota: Al completar una tarea, el agente que la finalice debe firmar la línea con su marca de tiempo.*
### Prioridad Inmediata (Hacia la Reunión del Viernes 23 / Sábado 24 de Octubre):
- [x] [DOCS] **T10: Buyer Persona - Cafeterías (Córdoba Capital)** (Asignado: Jesús / Agente 2) <!-- [agente-2]: finalizado 2026-10-07. Documentado en docs/BUYER_PERSONA_CAFETERIAS_CBA.md y presentación en docs/presentacion_buyer_persona_cafeterias.html -->
- [x] [DOCS] **T11: Propuesta de Preguntas de Nicho - Cafeterías** (Asignado: Jesús / Agente 2) <!-- [agente-2]: finalizado 2026-10-07. Documentado en docs/PROPUESTA_PREGUNTAS_CAFETERIAS_VIERNES.md y presentación rediseñada Obsidian 2026 en docs/presentacion_preguntas_campo.html -->
- [x] [CONFIG] **T17: Curación y Estandarización de Fichas de Investigación en Google Sheets** <!-- finalizado 2026-10-17. 4 fichas depuradas a 5 preguntas, eliminadas hojas duplicadas, fijadas 10 columnas de locales (D a M) y agregada Fila 9 de notas -->
- [x] [DOCS] **T18: Preguntas de Nicho Barbería** <!-- finalizado 2026-10-17. Completadas por Ramiro y curadas a 3 preguntas críticas en el Sheet -->
- [x] [DOCS] **T19: Borrador Oficial Guía de Entrevistas de Campo (Encuesta)** (Asignado: Jesús) <!-- finalizado 2026-10-20. Sincronizado en docs/GUIA_ENTREVISTAS_CAMPO_BORRADOR.md e integrado al documento maestro en Google Docs (sección final borrador guia entrevistas) -->
- [x] [ONBOARDING] **T20: Slides de Onboarding Agnóstico (OpenDesign)** (Asignado: Jesús) <!-- finalizado 2026-10-17. Generado en OpenDesign para inducción de Pedro y futuros integrantes -->
- [x] [DOCS] **T23: Especificación Funcional MVP - User Journeys, Interfaces y Flujos de Mostrador** (Asignado: Jesús / Agente 1) <!-- finalizado 2026-10-21. Formalizado en docs/ESPECIFICACION_MVP_INTERFACES.md: Numpad USB sin hardware extra, bifurcación habitual vs nuevo, cooldown 3h, política de mesas, canje Next-Visit (45 días) y política de WhatsApp cero spam (2 mensajes/ciclo) -->
- [x] [COORDINATION] **T22: Asamblea Plenaria del Equipo Completo (Acuerdos, Roles y Calendario)** (Asignado: Jesús) <!-- finalizado 2026-10-25. Jesús asume liderazgo general unánime, Facundo líder técnico, Pedro PM (Jira), Ramiro técnico/branding y Nahuel dev frontend/mobile. Calendario oficial cerrado a Noviembre -->
- [x] [DEV] **T21: App de Mapa de Locales de Relevamiento (PWA/APK + Baserow)** (Asignado: Nahuel) <!-- finalizado 2026-10-27: demo presentada en vivo con éxito; pendientes menores de UX: exportar a CSV, estados de visita y ruteo óptimo -->
- [x] [DOCS] **T24: Guía de Entrevistas de Campo Completa (Paso a paso, preguntas, objeciones y notas post-visita)** (Asignado: Equipo) <!-- finalizado 2026-10-27: consenso unánime sobre dinámica de campo (registro post-visita, pitch de caja y propuesta de early adopter) -->
- [x] [HANDOFF] **T25: Entrega y Difusión de Especificación Funcional MD a Facundo y Equipo** (Asignado: Jesús) <!-- finalizado 2026-10-25: archivos enviados por WhatsApp y asimilados -->
- [x] [FIELD] **T15: Salida al Campo: Relevamiento de ~40 Locales (CBA, Formosa, CABA/BA)** (Asignado: Equipo) <!-- en curso: 5 locales relevados en CBA por Jesús y Pedro el 31/10-01/11 (ver GRILL-ME.md y NOTA-018); restan 5 en CBA y 10 por nicho en Formosa/BA -->
- [ ] [DOCS] **T27: Revisión de Bases del Programa de Early Adopters (Drive)** (Asignado: Jesús / Equipo) <!-- documento de derechos y responsabilidades de comercios beta testers en revisión -->
- [ ] [COORDINATION] **T28: Asamblea de Feedback de Campo y Consolidación de Datos (Fin de semana)** (Asignado: Equipo)

### Calendario Oficial de Lanzamiento (Hitos Noviembre 2026):
- **Semana del 27 al 31 de Octubre / 1 al 7 de Noviembre:** Salida a campo y ejecución de las ~40 entrevistas (10 por nicho).
- **Fin de semana (Feedback de Campo):** Fichas de campo consolidadas e interpretación de patrones para calibrar MVP.
- **Semana del 9 al 15 de Noviembre:** Inicio de desarrollo de código y sprint de arquitectura multitenant.
- **24 de Noviembre:** MVP funcional listo para despliegue en beta testers comerciales.

### Backlog / Post-Asamblea (En Inbox / Pausadas):
- [ ] [FIELD] **T15: Validación en Terreno: 10 locales por nicho (CBA, Formosa, CABA/BA)** (Asignado: Equipo)
  - *Se activa apenas se formalice la guía con Ramiro y Pedro y esté lista la PWA del mapa.*
- [ ] [FEAT] **T12: Calculadora de Sellos: Especificación Lógica y Guardarraíles**
  - *Pausada: sin asignación de responsable ni cronograma fijado aún.*
- [x] [RESEARCH] **T8: Benchmark Competitivo de Plataformas en Argentina** <!-- [agente-2]: finalizado 2026-10-05 (en review) -->

### Fase 1: Arquitectura y MVP (Post-Validación de Campo)
- [ ] 1.1 Definición de Arquitectura, Modelo de Dominio y Stack <!-- [sistema]: creado 2026-10-03 00:37 -->

---

## 5. 💡 Registro de Notas Técnicas Estructuradas
> *Sección gestionada por `agente-2` a partir de los requerimientos e ideas dictadas por el usuario.*

<!-- Las notas agregadas por agente-2 se listarán aquí en orden cronológico inverso o secuencial -->

### [NOTA-001] Consolidación de Investigación Pre-MVP y Selección de Nichos de Mercado
- **Fecha:** 2026-10-03 00:57
- **Categoría:** Arquitectura
- **Diagnóstico / Contexto:** Se analizaron los archivos de research (FIDELIZ-AR - RESEARCH .csv, minuta reunion primera.txt, posibles preguntas.txt y Fideliz-Ar.md) que relevaban 10 nichos de mercado con datos de campo en Córdoba, CABA/BA y Formosa. Se requería unificar y estructurar la investigación en un documento maestro pre-MVP.
- **Comportamiento Esperado / Solución:** Creación del documento integral `FIDELIZAR_RESEARCH_MASTER.md` y su copia `FIDELIZAR_RESEARCH_MASTER.txt` estructurados con índice general navegable, marco metodológico de entrevistas pre-código, matriz comparativa de nichos, cuestionarios de campo para dueños/clientes y recomendaciones tácticas (cero app obligatoria en caja, interfaz de cajero de 3 segundos, foco V1 en Cafeterías/Panaderías con Barberías como contingencia).
- **Etiquetas:** `#arquitectura #investigacion #pre-mvp #alta`
- **Tópico / Componente Afectado:** Documentación central de investigación (`FIDELIZAR_RESEARCH_MASTER.md`, `FIDELIZAR_RESEARCH_MASTER.txt`).

### [NOTA-002] Adopción de FIDELIZAR_RESEARCH_MASTER.docx como Documento Cabecera Oficial
- **Fecha:** 2026-10-03 01:13
- **Categoría:** Arquitectura
- **Diagnóstico / Contexto:** El usuario realizó ajustes y precisiones en el documento maestro de investigación desde la versión Word (`FIDELIZAR_RESEARCH_MASTER.docx` en Descargas), refinando el equipo responsable con nombres completos y localidades (Jesus Fleitas - Cba, Ramiro Gonzalez - BA, Facundo Majda - Formosa, Nahuel Gonzalez - Formosa), la lista de fuentes consolidadas y ajustes de redacción.
- **Comportamiento Esperado / Solución:** Se descartó la versión previa autogenerada y se convirtió fielmente el archivo `.docx` a Markdown (`FIDELIZAR_RESEARCH_MASTER.md`) y texto plano (`FIDELIZAR_RESEARCH_MASTER.txt`), preservando índices navegables, tablas comparativas, jerarquías y diagramas ASCII. Se sincronizó también al Desktop del usuario.
- **Etiquetas:** `#arquitectura #investigacion #fuente-de-verdad #alta`
- **Tópico / Componente Afectado:** `FIDELIZAR_RESEARCH_MASTER.md`, `FIDELIZAR_RESEARCH_MASTER.txt`

### [NOTA-003] Inicio de Tarea Prioritaria: Benchmark Competitivo de Plataformas de Fidelización
- **Fecha:** 2026-10-03 01:20
- **Categoría:** Lógica
- **Diagnóstico / Contexto:** De acuerdo con la asignación de roles del equipo (Hito 8.2 del Research Master), a Jesús le corresponde liderar la investigación y auditoría competitiva de 3 a 4 sistemas de fidelización y puntos antes de avanzar en el MVP. Se busca evitar saturación de archivos duplicados y concentrar el trabajo colaborativo entre Jesús, Agente 1 (Arquitecto) y Agente 2 (Escriba).
- **Comportamiento Esperado / Solución:** 
  1. Se eliminaron archivos `.txt` redundantes, conservando únicamente `FIDELIZAR_RESEARCH_MASTER.md` como fuente de verdad canónica.
  2. Se define el marco de trabajo del benchmark en 5 dimensiones por competidor: Onboarding del comercio, Enrolamiento del cliente final, Mecánicas de incentivos/re-engagement, Modelo de monetización y Brechas/Oportunidades frente a Fideliz-Ar.
  3. Coordinación de roles: Jesús dirige el criterio de selección; Agente 1 evalúa aspectos técnicos/arquitectónicos; Agente 2 estructura y documenta los hallazgos en las notas maestras.
- **Etiquetas:** `#benchmark #competencia #investigacion #prioridad #alta`
- **Tópico / Componente Afectado:** Documentación de Benchmark y decisiones pre-MVP.

### [NOTA-004] Acuerdos de Asamblea: Validación de Benchmark, Reducción de Scope y Definición de Modelo
- **Fecha:** 2026-10-04
- **Categoría:** Arquitectura / Negocio
- **Diagnóstico / Contexto:** El equipo evaluó el benchmark competitivo (Puntos App, Novity, Stamp Me) y resolvió las directrices fundacionales de producto, operativa en mostrador y el alcance inicial antes del desarrollo.
- **Comportamiento Esperado / Solución:**
  1. **Identificador Primario:** Sustituir DNI por **número de teléfono** sanitizado con regex (sin 54, sin 9, sin 15, máx 12 dígitos) para habilitar re-engagement directo.
  2. **Canal Oficial:** **WhatsApp** como vía prioritaria para cumpleaños, reactivación de inactivos y promociones.
  3. **Hardware en Mostrador:** Descartar POSNET/NFC; optar por teclado numérico físico (~$11-15k ARS) de cara al cliente o digitación en PC de caja.
  4. **Scope Acotado (4 Nichos):** Cafeterías (`CAF`), Panaderías (`PAN`), Heladerías (`HEL`) y Barberías (`BAR`). Confiterías (`CON`) descartada/absorbida.
  5. **Nomenclatura Oficial:** Estandarización de categorías de leads (locales `L1`-`L10+`, cobertura `LOC-1`/`LOC-M`, presencia `GMB`/`IG`/`WA`, actividad `A0`-`A3`).
  6. **Distribución de Tareas:** Facundo (scoring leads), Ramiro (StampMe y sellos vs precios), Jesús & Agente 1 (sincronización documental).
- **Etiquetas:** `#arquitectura #negocio #scope #nomenclatura #alta`
- **Tópico / Componente Afectado:** `docs/minuta_reunion_segunda.md`, `docs/FIDELIZAR_RESEARCH_MASTER.md`, `docs/p-fidelizar_master_notes.md`

### [NOTA-005] Sesión de Ideación Técnica (Jesús & Facu): Blindaje de Tríada Core y Backlog Exploratorio
- **Fecha:** 2026-10-04 23:30
- **Categoría:** Arquitectura / Exploración
- **Diagnóstico / Contexto:** Charla preliminar entre Jesús y Facundo sobre la proyección del MVP, posibles skins visuales por nicho y la interacción en mostrador. Se requiere blindar el alcance para evitar feature creep antes de la validación en calle.
- **Comportamiento Esperado / Solución:**
  1. **Tríada Core Blindada (MVP de Corto Plazo):**
     - Comerciante: seguimiento de clientes y gestión de 2 a 3 promociones.
     - Cliente: PWA instantánea para consultar promociones activas/próximas a desbloquear.
     - WhatsApp: canal directo de disparo de promociones al cliente.
  2. **Exploración / Backlog Futuro (No Vinculante):** Skins inmersivos SVG por nicho, paquetes freemium prediseñados y mini-CRM multi-servicio quedan en estado de exploración sin comprometer código inicial.
  3. **Pares Prioritarios para Campo:** Barberías (`BAR`) y Cafeterías (`CAF`) seleccionadas para las primeras entrevistas en terreno y prototipado rápido.
- **Etiquetas:** `#idea-futura #exploracion #ui-ux #mvp-scope`
- **Tópico / Componente Afectado:** `docs/minuta_charla_facu.md`, `docs/guion_preguntas_terreno.md`

### [NOTA-006] Benchmark Competitivo en Argentina: Ecosistema de Plataformas de Fidelización (Exa Research)
- **Fecha:** 2026-10-05 00:15
- **Categoría:** Lógica / Investigación
- **Diagnóstico / Contexto:** A pedido de Jesús y Agente 1 ([RESEARCH]), se ejecutó un relevamiento exhaustivo con Exa del mercado argentino para mapear competidores de fidelización activos más allá de Puntos App y Novity, evaluando modelos operativos, canales (DNI, QR, WhatsApp, Wallet, POS), nichos atendidos y esquemas de precios en ARS.
- **Comportamiento Esperado / Solución:**
  1. **Tienda de Puntos (tiendadepuntos.com):** Motor avanzado multi-canal (Web/PWA sin app). Líder en integraciones POS/ERPs locales (Fudo, Maxirest, Dragonfish/Zoo Logic, Odoo, Clover, Tiendanube, Dux, Contabilium, Centum) + API pública. Avisos por WhatsApp Lite y TDP Connect. Pricing: cotización a medida.
  2. **Gastuki (gastuki.ai):** Solución 100% WhatsApp-First (sin web app ni app nativa, todo corre en el chat de WhatsApp del cliente). Mecánica: sellos por visita + cupones + ruleta de premios. Nicho: cafeterías, panaderías, bares, peluquerías. Pricing: $19.999 a $39.999 ARS/mes con clientes ilimitados y 500 mensajes de WhatsApp/mes.
  3. **Fielty (fielty.app):** Puntos por monto gastado ($100 = 1 pt) para comercio físico. QR en mostrador, DNI, tarjeta en Google Wallet y web responsive. Pricing: Free (30 clientes), Pro $20.000 ARS/mes (3 sucursales), Business $35.000 ARS/mes (ilimitado con WhatsApp automatizado).
  4. **Puntito (puntito.app):** Selector dual (Puntos por monto O Sellos por visita) en navegador web. Carga por DNI, nombre o QR personal. Precios fijos en pesos vía suscripción sin comisiones.
  5. **Volvé (volve.app):** Puntos por visita vía QR/links compartibles por WhatsApp. Pricing: Free hasta 25 clientes; Pro $39.999 ARS/mes.
  6. **Suscri (suscri.com.ar) / Loyabit (loyabit.com) / PremiaQR:** Enfoque Wallet-First (Apple Wallet + Google Wallet nativos sin apps descargables). Notificaciones push a pantalla de bloqueo. PremiaQR tarifa anual ~$180.000 ARS/año.
  7. **Sistemas Verticales Integrados:** Pedisy (gastronómico con puntos propios sin comisión) y Lumex (POS comercial con puntos automáticos por DNI).
  8. **Hallazgos Clave para Fideliz-Ar:**
     - La franja de precios de mercado oscila entre $15.000 y $42.000 ARS/mes para PyMEs.
     - La experiencia sin descarga (WhatsApp-first o Wallet/Web) es el consenso unánime de la industria en 2026.
     - La oportunidad competitiva de Fideliz-Ar radica en resolver la fricción de mostrador (<3 seg con teclado numérico/teléfono) combinada con el disparo automatizado por WhatsApp, sin la pesadez de contratar un POS integral como Fudo o Dragonfish.
- **Etiquetas:** `#benchmark #competencia #investigacion #precios #alta`
- **Tópico / Componente Afectado:** `docs/p-fidelizar_master_notes.md`, `docs/FIDELIZAR_RESEARCH_MASTER.md`

### [NOTA-007] Acuerdos de Asamblea Plenaria (Reunión 2 post-Granola): Mecánica de Sellos, Focos Geográficos y Diferenciación vs Gastuki
- **Fecha:** 2026-10-05 01:20
- **Categoría:** Arquitectura / Negocio
- **Diagnóstico / Contexto:** Sincronización oficial de acuerdos de la Reunión 2 del equipo completo (Jesús, Ramiro, Facundo, Nahuel) inyectada por Torre de Control (projects-agent-2). Define prioridades de nichos, mecánica cuantitativa de sellos y contrastes de diseño contra Gastuki.
- **Comportamiento Esperado / Solución:**
  1. **Nichos Definitivos (Prioridad Ordenada):** 1° Cafeterías, 2° Heladerías, 3° Panaderías, 4° Barberías.
  2. **Mecánica Matemática de Sellos (MVP):**
     - Margen de recompensa: 3% a 5% del ticket acumulado total de la tarjeta completa.
     - Umbral óptimo de retención: 4 a 8 sellos por ciclo (menos es regalado, más genera abandono por fatiga).
     - Fórmula canónica: `Visitas = Costo del ítem / (Ticket promedio × % recompensa)`.
     - Feature MVP: Incorporar calculadora interactiva para guiar al comerciante en la configuración del programa.
  3. **Benchmark Crítico Gastuki (gastuki.ai):**
     - Puntos débiles de Gastuki: Interfaz cliente/dueño mezclada en el bot, carga manual de sellos por QR del cliente, y ausencia de campañas salientes proactivas por WhatsApp.
     - Moat de Fideliz-Ar: Carga instantánea por teclado numérico físico/teléfono (<3 seg en mostrador) y campañas proactivas automatizadas.
  4. **Despliegue y Validación en Terreno:**
     - Córdoba Capital: Jesús (Cafeterías y Heladerías).
     - Gral. Rodríguez / BA: Ramiro (Barberías + cafeterías/heladerías).
     - Formosa Capital: Facundo y Nahuel (todos los nichos; mapeo de Luigi, Pan de Casa, Duomo).
     - Protocolo: 2 visitas por local (1° entrevista y detección de fricción; 2° demo del MVP funcional).
- **Etiquetas:** `#reunion #mecanica-sellos #fidelizacion #gastuki #alta #scope`
- **Tópico / Componente Afectado:** `docs/p-fidelizar_master_notes.md`, `docs/minuta_reunion_segunda.md`, especificaciones del MVP.

### [NOTA-008] Secuencia Metodológica Pre-Asamblea: Banco de Preguntas por Nicho y Pausa de Validación en Terreno
- **Fecha:** 2026-10-05 01:40
- **Categoría:** Lógica / Metodología
- **Diagnóstico / Contexto:** Directiva expresa de Jesús: Se corrigió el orden de ejecución para evitar saltar prematuramente a guiones de campo o salidas a la calle antes de la asamblea del viernes.
- **Comportamiento Esperado / Solución:**
  1. **Secuencia Obligatoria para la Reunión del Viernes:**
     - Cada integrante del equipo elabora y aporta preguntas específicas de su nicho asignado (Jesús: Cafeterías y Heladerías) más preguntas candidatas generales.
     - En la asamblea plenaria del viernes se consolidan y filtran todas las propuestas en un único banco oficial de no más de 5 a 6 preguntas en total (mayoría de nicho, resto generales).
     - Recién con ese set consensuado se planificará el guión definitivo y la salida a la calle.
  2. **Ajuste de Tareas en Tablero:**
     - **T10:** `[DOCS] Buyer Persona - Cafeterías Cba (Asignado: Jesús / Agente 2)` -> En ON DECK (prioridad inmediata).
     - **T11:** `[DOCS] Preguntas de Nicho - Cafeterías (Reunión Viernes) (Asignado: Jesús / Agente 2)` -> En ON DECK (redefinida: banco previo para el viernes, no guión de campo final).
     - **T15:** `[FIELD] Validación en Terreno` -> Movida a Inbox/Backlog pausado hasta post-asamblea.
     - **T12:** `[FEAT] Calculadora de Sellos` -> Movida a Inbox/Backlog (sin responsable ni fecha fijada aún).
  3. **Gobernanza de Proyectos:** Las tareas deben pertenecer estrictamente al proyecto activo (`p-fidelizar`), garantizando visibilidad en el panel correspondiente.
- **Etiquetas:** `#metodologia #preguntas #cafeterias #scope #alta`
- **Tópico / Componente Afectado:** Tablero `tsk`, `docs/p-fidelizar_master_notes.md`

### [NOTA-009] Minuta Oficial de Asamblea Viernes 16/10: Definición de MVP, Consolidación de Preguntas y Fichas de Terreno
- **Fecha:** 2026-10-17 20:30
- **Categoría:** Metodología / Producto
- **Diagnóstico / Contexto:** Asamblea plenaria del equipo (Jesús, Facundo, Nahuel, Ramiro). Se revisaron las propuestas de preguntas generales y por nicho, se calibraron las características del MVP y se definieron los requerimientos para las fichas de relevamiento de campo en Google Sheets.
- **Comportamiento Esperado / Solución:**
  1. **Acuerdos de MVP:** Panel de comerciante simple, PWA instantánea por QR/link para el cliente (cero instalación en app store), re-engagement por WhatsApp de baja frecuencia (cumpleaños, inactividad +20 días, sellos canjeables), identificación exclusiva por número de celular en mostrador con target <3 seg (descartado hardware posnet o lectores propietarios para V1).
  2. **Preguntas Consolidadas:** Se redujeron las generales a 2 definitivas (Gen 3: Stack/Software/Costo y Gen 4: Activación directa celular). En nichos: Cafeterías consolidadas, Heladerías (Nahuel: estacionalidad, días flojos, sabores), Panaderías (Facundo: tipos de compra, clientes fijos, merma/al cierre) y Barberías (Ramiro: frecuencia corte, reserva de turnos, clientes inactivos).
  3. **Fichas de Terreno en Sheets:** 4 fichas (una por nicho), 10 columnas de locales para volcar texto crudo, sin promedios ni fórmulas de scoring prematuras.
- **Etiquetas:** `#reunion #mvp-scope #preguntas #fichas-sheets #alta`
- **Tópico / Componente Afectado:** `docs/p-fidelizar_master_notes.md`, Google Sheets de relevamiento.

### [NOTA-010] Incorporación del 5to Integrante (Pedro) y Protocolo de Onboarding Agnóstico
- **Fecha:** 2026-10-17 23:45
- **Categoría:** Organización / Onboarding
- **Diagnóstico / Contexto:** El equipo de Fideliz-Ar se amplía a 5 integrantes con la llegada de Pedro. Se requiere una narrativa e inducción estructurada que le transmita el origen del proyecto, la filosofía de Fase 0 (no tirar código sin validar dolores reales en la calle) y los objetivos inmediatos sin atarlo a personas específicas ni generar fricción.
- **Comportamiento Esperado / Solución:**
  1. Se formaliza el onboarding en 3 ejes: 1) Tesis de dolor (abismo post-venta en comercios de barrio vs. tarjetas de cartón y apps pesadas), 2) Solución técnica (PWA liviana + WhatsApp + onboarding <3s en mostrador) y 3) Estado actual de Fase 0 (validación de 10 locales por nicho en Córdoba, Formosa y Buenos Aires).
  2. Creación de presentación en OpenDesign bajo un enfoque impersonal y agnóstico, reutilizable para cualquier futuro colaborador.
- **Etiquetas:** `#organizacion #onboarding #equipo #fase-0 #alta`
- **Tópico / Componente Afectado:** `docs/p-fidelizar_master_notes.md`, OpenDesign slides.

### [NOTA-011] Minuta Oficial Asamblea Martes 20/10: Fila 9 de Notas, Guía de Salida al Campo y PWA de Mapa
- **Fecha:** 2026-10-20 20:45
- **Categoría:** Metodología / Operaciones
- **Diagnóstico / Contexto:** Reunión plenaria de coordinación (Jesús, Facundo, Nahuel; ausentes Pedro y Ramiro). Se consolidó el formato definitivo de las 4 fichas en Google Sheets, se definió la psicología y protocolo de abordaje no-vendedor para entrevistas de campo, y se asignó a Nahuel el desarrollo de la PWA del mapa de locales.
- **Comportamiento Esperado / Solución:**
  1. **Google Sheets Limpio y Operativo:** Fichas consolidadas con 10 locales cada una (Columnas D en adelante). Se agregaron casilleros de notas en la Fila 9 por local para registrar contexto cualitativo y requerimientos out-of-scope (ej. pedidos de CRM o automatizaciones). Protocolo de respuesta ante pedidos externos: confirmar factibilidad técnica, no dar precios/plazos en frío y acordar fecha para volver con respuesta del equipo. Eliminadas todas las hojas redundantes o duplicadas.
  2. **Psicología y Reglas de Abordaje en Terreno:** Enfoque no-vendedor (*The Mom Test*): charlas de 5 minutos orientadas a escuchar dolores de caja y retención, no a convencer. Identidad: "equipo de desarrolladores independientes locales en relevamiento previo". Naming de la app: descripción puramente funcional ("sistema de fidelización por sellos digitales y WhatsApp"). Fidelizar se mantiene como nombre clave de trabajo interno.
  3. **Ventanas Horarias:** Cafeterías y barberías de 11:00 a 14:00 hs; panaderías y heladerías a criterio de cada zona y clima.
  4. **PWA Mapa de Locales:** Nahuel desarrolla app web liviana y compartida para registrar locales con nombre, dirección, teléfono y notas, con perspectiva de agregar optimización de rutas con IA.
  5. **Borrador de Guía de Campo:** Redactado y formalizado en `docs/GUIA_ENTREVISTAS_CAMPO_BORRADOR.md`. Pendiente validación final con Ramiro y Pedro en la próxima reunión (Viernes 23 / Sábado 24 de Octubre).
- **Etiquetas:** `#reunion #guia-campo #sheets #pwa-mapa #alta`
- **Tópico / Componente Afectado:** `docs/p-fidelizar_master_notes.md`, `docs/GUIA_ENTREVISTAS_CAMPO_BORRADOR.md`, Google Sheets.

### [NOTA-014] Asamblea Martes 27/10: PWA Multilocal, Demo App de Mapa y Lanzamiento de Salida a Campo
- **Fecha:** 2026-10-27 22:30
- **Categoría:** Arquitectura / Operaciones / Campo
- **Diagnóstico / Contexto:** Asamblea plenaria de equipo (Jesús, Facundo, Nahuel, Pedro y Ramiro). Se revisaron la demo funcional de la App de Mapa de Nahuel, el protocolo de campo, la guía de entrevistas y el concepto diferenciador de la PWA del cliente.
- **Comportamiento Esperado / Solución:**
  1. **El Moat de la PWA Multilocal (Billetera Universal):**
     - El cliente accede a un único link PWA asociado a su número de teléfono.
     - En una sola pantalla conviven las tarjetas de fidelización de todos los comercios adheridos (la cafetería de la mañana, la heladería de la tarde, la barbería del fin de semana).
     - Diferenciador competitivo radical: cero apps pesadas descargadas y acumulación cruzada. A futuro permite visibilidad cruzada de red y promociones conjuntas.
  2. **App de Mapa de Nahuel Aprobada (Demo en vivo):**
     - Funciona con geolocalización, coordenadas y el formulario oficial de 5 preguntas (2 generales + 3 de nicho).
     - Mejoras solicitadas para UX inmediata: exportación a CSV para análisis rápido en Sheets/Excel, indicadores visuales de estado (Pendiente, Visitado, Descartado, Early Adopter) y ruteo por proximidad.
  3. **Guía de Entrevistas y Psicología de Campo:**
     - Abordaje al cajero/encargado en mostrador ("Formo parte de un equipo local... un par de preguntas"). Cero vendedores.
     - Registro diferido estricto: anotar o grabar audio al salir del local (5 min post-visita), no en la cara del comerciante.
     - Cierre: Invitación al Programa formal de Early Adopters (acceso 100% gratuito al MVP a cambio de feedback semanal y validación) + pregunta abierta de automatización deseada.
  4. **Programa Formal de Early Adopters:**
     - Cupo de hasta 50 locales. Derechos: software sin costo. Obligaciones: feedback semanal estructurado y telemetría de uso en interfaz.
     - Documento de bases en Google Drive para revisión.
  5. **Operativo de Salida a Campo:**
     - Salida inmediata esta semana con corte y reunión de feedback el fin de semana.
- **Etiquetas:** `#reunion #pwa-multilocal #mapa-nahuel #salida-campo #early-adopters #alta`
- **Tópico / Componente Afectado:** `docs/p-fidelizar_master_notes.md`, app de mapa, relevamiento de campo.

---

### [NOTA-013] Asamblea Plenaria Fundacional: Estructura de Roles, Compensación, Cronograma Oficial y Pipeline
- **Fecha:** 2026-10-25 02:00
- **Categoría:** Negocio / Organización
- **Diagnóstico / Contexto:** Asamblea general del equipo completo (Jesús, Facundo, Nahuel, Pedro y Ramiro). Se formalizó la estructura directiva y operativa del equipo de software independiente, el esquema de incentivos, la validación preliminar de campo de Facundo y el cronograma estricto para noviembre.
- **Comportamiento Esperado / Solución:**
  1. **Estructura Orgánica y Roles Formalizados:**
     - **Jesús:** Liderazgo general del equipo con voto de confianza unánime. Dirección estratégica, visión de negocio, toma de decisiones de alto nivel y cumplimiento de entregables (sin control horario). En el plano de código, asume rol de dev junior guiado por Facundo. Identidad visual y branding del equipo.
     - **Facundo:** Líder técnico general. Define arquitectura, stack tecnológico, factibilidad de features y estándares de calidad (QA). Supervisa a Ramiro, Nahuel y Jesús.
     - **Pedro Enriquez:** Project Manager (Jira: epics, stories, milestones, subtareas). Puente de conexión entre liderazgo estratégico y ejecución técnica. Aporte en comunicación, análisis e informes institucionales.
     - **Ramiro:** Perfil técnico (desarrollo) + aporte en fotografía, branding y marketing.
     - **Nahuel:** Desarrollo frontend y mobile. Responsable de la App de Mapa (APK + Supabase).
  2. **Esquema de Trabajo y Compensación:**
     - Sin control de horas: entrega por hitos (clasificados en simple, medio, complejo) con pago acorde al hito.
     - Bonus por originación: 5% a 7% de las ganancias del proyecto para quien traiga el cliente o la oportunidad.
     - Participación optativa: quien no participa en un proyecto no cobra de él.
     - Fondo común: reserva porcentual para costos fijos compartidos (VPS, infraestructura, dominios).
     - Cadencia: 1 reunión general semanal distendida (fines de semana) + reuniones atómicas operativas (~30 min entre semana). Próxima: Martes a las 21:00 hs.
  3. **Validación Preliminar de Campo (Barbería por Facundo):**
     - El barbero no utiliza software (solo WhatsApp directo), trabaja solo y confirmó el dolor de clientes que no vuelven.
     - Receptivo a automatizaciones de recordatorio y dispuesto a probar una solución.
     - Aprendizaje clave: la ficha de campo se completa post-visita, no durante la charla, para no romper la naturalidad. Estrategia comercial: no tomar el "no" como definitivo y ofrecer piloto gratuito de 15 a 30 días.
  4. **Factibilidad y Cuello de Botella Crítico del MVP:**
     - Identificado el costo y facturación de la Meta WhatsApp Business API como el habilitador fundamental del producto. Se valida su viabilidad económica amortizando el costo dentro del abono SaaS (caso testigo del competidor Tuki).
  5. **Cronograma Oficial a Noviembre 2026:**
     - *Martes 21:00 hs:* Guía de entrevistas cerrada + App de mapa de Nahuel lista.
     - *3 al 7 de Noviembre:* Salida a campo y 40 entrevistas (10 por nicho).
     - *7 de Noviembre:* Cierre formal de la Fase 0 (fichas completas).
     - *9 al 15 de Noviembre:* Inicio del desarrollo de software.
     - *24 de Noviembre:* MVP funcional entregado a beta testers.
  6. **Proyecto en Pipeline (Exploratorio):**
     - Software e infraestructura para grabación y entrega automática de partidos en canchas de fútbol y pádel con IA para highlights (referencia: Spot Reel / Open Shorts), evaluando almacenamiento masivo on-premise vs. nube.
- **Etiquetas:** `#organizacion #roles #cronograma #hitos #pipeline #alta`
- **Tópico / Componente Afectado:** `docs/p-fidelizar_master_notes.md`, acuerdos de asamblea.
- **Fecha:** 2026-10-21 04:00
- **Categoría:** Arquitectura / Producto
- **Diagnóstico / Contexto:** Aclaración y diseño integral de la interacción en mostrador y del cliente final antes de salir a campo para fundamentar técnicamente el discurso en entrevistas.
- **Comportamiento Esperado / Solución:**
  1. **Hardware en Mostrador:** Computadora existente del comercio + Numpad USB ($10k ARS) apoyado en el mostrador apuntando al cliente. Cero segundas pantallas ni tablets forzadas.
  2. **Dinámica de Caja y Bifurcación:**
     - *Cliente Habitual:* Tipea número en Numpad + Intro -> confirmación verde en pantalla de cajera con nombre y sellos en <3s (cero clicks de la cajera).
     - *Cliente Nuevo:* Tipea número en Numpad + Intro -> pop-up en pantalla de cajera -> pregunta nombre, tipea en PC y Enter -> alta y disparo de WhatsApp de bienvenida con link PWA. Mecanismo anti-spam: frena errores de tipeo de habituales.
  3. **Cooldown y Política de Mesas:** Ventana estricta de 3 horas entre sellos por número (permite consumo mañana y tarde, bloquea fraude en el momento). Mesas con pago individual suman individual; pago unificado suma un solo sello al pagador.
  4. **Mecánica de Canje "Next-Visit" y Asiento Contable del $0:** El 6° sello desbloquea el voucher en el sistema (vigencia estricta de 15 días) para ser consumido en la 7ma visita. Resuelve la paradoja de canjear un café habiendo terminado de consumir uno en el momento. La visita de canje es de redención pura a costo $0 y **NO suma un nuevo sello** (el ciclo 1/6 arranca en la próxima compra paga). El cliente solo usa su teléfono en el Numpad como llave única (cero códigos dictados). Para el comercio: Modalidad A (descuento del 100% en POS tipo Fudo para bajar stock sin devengar IVA) o Modalidad B (cortesía de la casa y conciliación diaria en el reporte de Fideliz-Ar).
  5. **Política de Integridad y Cero Carga Manual:** Prohibida la edición libre de sellos desde paneles para evitar fraude interno ("sweethearting"). Solo se emiten sellos vía Numpad en caja. Se incorpora botón `Deshacer Sello` (Undo) en mostrador disponible durante **30 minutos** posteriores a la carga. El cooldown de 3 horas actúa como guardarraíl matemático sin convertir al software en policía.
  6. **Política WhatsApp Cero-Spam:** Máximo 2 mensajes por ciclo (Bienvenida en sello 1 + Premio Desbloqueado en sello 6) + 1 mensaje de rescate si transcurren 25 días de inactividad. Sellos intermedios se actualizan silenciosamente en la PWA y de palabra en caja.
- **Fecha:** 2026-10-26 04:00
- **Categoría:** Herramientas / Validación de Campo
- **Diagnóstico / Contexto:** Para la herramienta de mapa interactivo PWA que desarrolla Nahuel para la salida a campo del martes (relevamiento de locales, encargado, teléfono, notas y ruteo óptimo), se identificó la necesidad de persistencia multi-usuario en la nube sin costo ni despliegue de backend propio.
- **Comportamiento Esperado / Solución:**
  1. **Propuesta enviada a Nahuel:** Se le propuso utilizar **Baserow Cloud (`baserow.io`)** como backend headless (PostgreSQL no-código con API REST automática generada).
  2. **Guía Técnica de Implementación:** Se le preparó y dejó en el escritorio la especificación técnica completa `GUIA_BASEROW_PWA_LOCALES.md` (formato para agentes de código: endpoints GET/POST/PATCH con `user_field_names=true`, modelo de datos de locales, y patrón de sincronización en vivo por polling corto).
  3. **Objetivo Dual:** Ahorrarle tiempo de backend a Nahuel para asegurar la entrega del martes y testear la viabilidad de Baserow en combate real para potenciales proyectos futuros del equipo.
- **Etiquetas:** `#arquitectura #herramientas #campo #pwa #baserow #alta`
- **Tópico / Componente Afectado:** Herramienta de campo (mapa de locales), `docs/p-fidelizar_master_notes.md`.

### [NOTA-015] Naming Oficial del Producto y Descarte de Nombres Genéricos: Vookly
- **Fecha:** 2026-10-28 03:00
- **Categoría:** Branding / Producto / Negocio
- **Diagnóstico / Contexto:** Tras constatar la saturación extrema en Google e INPI de marcas y startups con raíces literales (*Fiel, Leal, Loyal, Puntos*), se descartaron los nombres genéricos descriptivos para evitar litigios de marca, confusión de mercado y percepción corporativa pesada.
- **Comportamiento Esperado / Solución:**
  1. **Nombre Oficial Elegido:** **Vookly** (pronunciado *"Vúkli"*).
  2. **Etimología y Arquitectura Semántica:**
     - Nace de la fonética de *bucle* (loop / ciclo continuo de retorno y retención de clientes).
     - Incorpora el sufijo moderno `-ly` propio de herramientas SaaS de clase mundial (Bitly, Calendly, Grammarly).
     - Fonética con fuerza inicial (*V*) y solidez central (*k*), suavizada por la doble *oo*.
  3. **Ventajas Competitivas de Naming:**
     - **Cross-nicho total:** Funciona con naturalidad en cafeterías de especialidad, heladerías, panaderías, barberías y retail de indumentaria.
     - **Cero fricción en mostrador:** Fraseo orgánico para el cajero (*"¿Cargaste en Vookly?"*, *"Poné tu celu en Vookly y te llega el regalo"*).
     - **Limpieza marcaria:** Despejado de competidores directos de fidelización en Argentina y LATAM.
- **Etiquetas:** `#branding #naming #producto #vookly #alta`
- **Tópico / Componente Afectado:** Identidad de marca, `docs/p-fidelizar_master_notes.md`, presentaciones y materiales comerciales.

### [NOTA-016] Especificación e Implementación de Pantalla 2 (Roadmap Gamificado Vookly)
- **Fecha:** 2026-10-29 21:00
- **Categoría:** Arquitectura / UI-UX / Frontend
- **Diagnóstico / Contexto:** Construcción modular en Next.js App Router (`web/`) de la pantalla `/local/[id]` de Vookly, garantizando desacoplamiento total de datos mock y renderizado del camino de progreso gamificado vertical estilo Duolingo/Candy Crush.
- **Comportamiento Esperado / Solución:**
  1. **Top Bar Minimalista (`LocalTopBar.tsx`):** Fondo blanco translúcido (`bg-white/60 backdrop-blur-md`) con botón de retorno y flecha negra (`text-black`).
  2. **Franja Horizontal Fija Inferior (`LocalFooterSummary.tsx`):** Barra fija en la base con fondo blanco puro y sombra suave. Muestra nombre del local, dirección, enlace Maps, pastilla de sellos acumulados y texto motivacional a próximo premio.
  3. **Motor Matemático Puro (`roadmapMath.ts` & `docs/roadmap_curve_logic.md`):**
     - Geometría de curvas Bézier cúbicas alternando en zigzag (X=76 izquierda, X=284 derecha).
     - Altura vertical dinámica por segmento (`BASE_SEGMENT_HEIGHT = 60 + stampsInSegment * 44px`) para evitar amontonamiento de sellos.
     - Subdivisión exacta de De Casteljau para corte del trazo en el sello actual (`completedPathD` sólido y `futurePathD` punteado con `strokeDasharray="8 8"`).
     - Orientación centrípeta de etiquetas de premio (siempre orientadas hacia el centro del canvas).
  4. **Nodos Lego y Visuales:**
     - Nodos comunes numerados de 30px (`r=15`) con tipografía `16px font-black` (negro/blanco si completado, blanco/gris si bloqueado).
     - Nodos de premios agrandados (`r=28` y `r=32`) listos para recibir imagen de producto, con títulos duplicados de tamaño.
     - Extensión al horizonte superior (`RoadmapHorizon.tsx`) con niebla radial y badge *"Próximamente más premios"*.
  5. **Base Urbana y Calibración:**
     - Silueta PNG 2D de la ciudad (`city-skyline.png`, 45 KB) apoyada al ras en la base absoluta del camino sin desbordes ni márgenes blancos (`width * 1.04`).
     - Badge de `INICIO` flotando prolijamente por encima de los techos y calibrado milimétricamente en `BOTTOM_PADDING = 115` para máxima cercanía visual sin colisiones.
  6. **Ciclo de Ramas Git:** `etapa-1`, `etapa-2` y `etapa-3` mergeadas formalmente en `main`; apertura de rama limpia `etapa-4`.
- **Etiquetas:** `#ui-ux #frontend #roadmap #arquitectura #lego #alta`
- **Tópico / Componente Afectado:** `web/src/components/roadmap/*`, `web/src/app/local/[id]/*`, `docs/roadmap_curve_logic.md`.

### [NOTA-017] Interacción Táctil Completa, Matriz de 7 Estados, Bottom Sheet Nativo y Protocolo Antifraude de Canje en Pantalla 2
- **Fecha:** 2026-10-30 03:00
- **Categoría:** Arquitectura / Frontend / UI-UX / Seguridad
- **Diagnóstico / Contexto:** Cierre del ciclo interactivo de la Pantalla 2 (`/local/[id]`) de Vookly. Se resolvió la experiencia háptica táctil de los nodos en mobile, la sincronización bidireccional con la barra inferior y el flujo seguro de canje de vouchers en mostrador, previniendo suplantaciones de identidad y colisiones de scroll.
- **Comportamiento Esperado / Solución:**
  1. **Matriz de 7 Estados Interactivos (`loyalty.ts` & `loyaltyRules.ts`):**
     - Sello regular completado previo.
     - Posición actual del cliente ("Estás acá").
     - Sello regular futuro bloqueado (con cuenta regresiva de sellos restantes).
     - Premio desbloqueado pero en cooldown activo (3h desde la última compra).
     - Premio listo para canjear (voucher activo con ventana de 15 días de vigencia).
     - Premio histórico ya canjeado y consumido.
     - Premio futuro bloqueado con umbral de beneficios.
  2. **Ergonomía Táctil y Antirrebote en SVG (`RoadmapNodeItem.tsx` & `RoadmapCanvas.tsx`):**
     - Target táctil accesible mínimo de 48x48px (Apple/Android A11y) con hit area invisible `r=24`.
     - Micro-interacción a 60 FPS (`active:scale-95 duration-150`) con pivote `transformOrigin` calibrado en `cx cy` para evitar oscilaciones de órbita.
     - Discriminación táctil con umbral de 8px: diferencia deslizamiento de scroll de un tap deliberado.
     - Auto-centrado vertical suave (`scrollTo({ behavior: 'smooth' })`) al seleccionar un nodo.
     - Halo pulsante discontinuo de foco sobre el nodo activo en el lienzo.
  3. **Lámina Deslizable a 60 FPS (`BottomSheetNodeDetail.tsx`):**
     - Cero dependencias pesadas: transiciones CSS por GPU nativas.
     - Backdrop con desenfoque (`bg-black/40 backdrop-blur-xs`) y bloqueo de scroll en el `body`.
     - Gesto táctil *drag to dismiss* con umbral de 80px hacia abajo.
  4. **Protocolo Antifraude de Canje y Regla de Upselling (`NodeDetailContent.tsx`):**
     - Advertencia preventiva de abrir el código únicamente frente a la caja.
     - Ficha de canje activa con **token numérico de 4 dígitos** (ej: `4892`), barra de progreso animada y temporizador regresivo de 15 minutos. Si expira, el código se oculta sin destruir el voucher.
     - Leyenda explicativa de upselling: *"Importante: Este producto no suma un nuevo sello, pero si comprás algo más en el acto, ¡sí suma!"*.
  5. **Sincronización con Footer (`LocalFooterSummary.tsx`):**
     - Zona de notificaciones con dimensiones unificadas (`h-8`, texto `13px` y `px-3.5`) que transmuta entre cuenta regresiva de cooldown y botón sobrio de reclamo (`• Reclamar Tostado Especial`), abriendo el mismo Bottom Sheet.
- **Etiquetas:** `#frontend #ui-ux #interactividad #bottom-sheet #antifraude #vookly #alta`
- **Tópico / Componente Afectado:** `web/src/components/local/*`, `web/src/components/roadmap/*`, `web/src/lib/loyaltyRules.ts`, `docs/roadmap_spec_and_redemption_engine.md`.

### [NOTA-018] Validación de Campo Real (5 Locales), Calibración de ICP, Preferencia de Canje y Necesidad de Maqueta Interactiva
- **Fecha:** 2026-11-01 04:00
- **Categoría:** Negocio / Validación / Producto / Estrategia
- **Diagnóstico / Contexto:** Salida a campo presencial de Jesús y Pedro relevando 5 comercios reales (cafeterías y afines) para contrastar las hipótesis del producto. Se identificaron patrones contundentes sobre sistemas existentes, percepción del dolor y barreras de venta.
- **Hallazgos Clave y Decisiones:**
  1. **Perfil de Cliente Ideal (ICP):**
     - Locales gastronómicos independientes y de pequeña escala (1 a 3 sucursales).
     - Las grandes cadenas ya cuentan con sistemas de fidelización in-house o consideran resuelta la retención porque el 80% de su público es habitual cautivo; no sienten urgencia de contratar un producto externo.
  2. **Invisibilidad del Dolor de Fuga de Clientes:**
     - Los comerciantes independientes no cuentan con base de datos de contacto de sus clientes y **no son conscientes de que pierden dinero** por la inactividad de clientes que no vuelven, hasta que se les formula la pregunta explícita.
     - La captura del teléfono y la reactivación automática representan el verdadero valor a educar y vender al dueño.
  3. **Validación de la Propuesta de Valor (Producto Gratis vs. Descuento):**
     - Coincidencia unánime: tanto comerciantes como sus clientes prefieren cambiar sellos/puntos por **productos tangibles gratuitos** antes que por descuentos de dinero. Valida el diseño del Roadmap vertical de productos frente a billeteras de cashback.
  4. **Competencia Detectada:**
     - Coexisten tarjetas analógicas de cartón/sellos de goma, desarrollos propios de cadenas y plataformas como Toki (Tuki con K).
  5. **Estrategia Comercial de Cierre:**
     - Los empleados en mostrador no tienen facultad de decisión para sumarse a un MVP piloto.
     - Se debe coordinar una reunión presencial breve (10 minutos) directamente con dueños o gerentes, llevando una **demo interactiva en mano** en el celular para tangibilizar el concepto y lograr el convencimiento.
  6. **Líneas Estratégicas Pendientes:**
     - Presentación diplomática de la PWA construida al equipo de desarrollo sin generar fricciones de gobernanza en Jira / Fase 0.
     - Definición de reglas de negocio ante cambios dinámicos de premios/sellos por parte del comerciante en pleno trayecto del cliente.
- **Etiquetas:** `#negocio #validacion #campo #icp #estrategia #alta`
- **Tópico / Componente Afectado:** `GRILL-ME.md`, `docs/p-fidelizar_master_notes.md`.

---

## 6. 🏷️ Índice de Tópicos y Relaciones Cruzadas
| Tag | Descripción | Notas Vinculadas |
| :--- | :--- | :--- |
| `#arquitectura` | Decisiones estructurales y de sistema | [NOTA-001], [NOTA-002] |
| `#ui-ux` | Diseño visual, interfaz y experiencia | [NOTA-005] |
| `#bug` | Correcciones de fallos o comportamientos anómalos | - |
| `#idea-futura` | Propuestas y mejoras para próximas fases | [NOTA-005] |
| `#exploracion` | Ideas preliminares y debates no vinculantes | [NOTA-005] |
| `#mvp-scope` | Blindaje de alcance y objetivos de corto plazo | [NOTA-005] |
| `#alta` | Tareas o notas de máxima prioridad | [NOTA-001], [NOTA-002], [NOTA-003], [NOTA-004], [NOTA-006], [NOTA-007], [NOTA-008] |
| `#negocio` | Definiciones de modelo de negocio y monetización | [NOTA-004] |
| `#scope` | Alcance y nichos priorizados del producto | [NOTA-004], [NOTA-007], [NOTA-008] |
| `#competencia` | Análisis y benchmark de plataformas competidoras | [NOTA-003], [NOTA-006] |
| `#precios` | Esquemas tarifarios y planes de mercado en ARS | [NOTA-006] |
| `#in-flight-rules` | Integridad de reglas ante cambios de sellos y premios en vuelo | [NOTA-019] |

### [NOTA-020] Estabilización Geométrica en Mapas Cortos, Auto-Wrap Tipográfico en SVG y Cierre de Etapa 5 a Main
- **Fecha:** 2026-11-01 02:00
- **Categoría:** Arquitectura / Frontend / Geometría / UI-UX
- **Diagnóstico / Contexto:** Calibración final de la Pantalla 2 (`/local/[id]`) ante configuraciones extremas del Simulador Demo (de 1 a 5 premios, y de 1 a 30 sellos). Se corrigieron huecos blancos inferiores, textos cortados de productos y colisiones táctiles.
- **Solución y Mejoras Implementadas:**
  1. **Altura Mínima Garantizada (`MIN_SCREEN_HEIGHT = 780` en `roadmapMath.ts`):**
     - En mapas cortos (ej: 1 premio con 2 sellos), el SVG medía menos de 450px y se despegaba de la base. Con `MIN_SCREEN_HEIGHT = 780` el fondo cósmico cubre toda la pantalla del móvil, la silueta urbana apoya siempre al ras sobre el pie y la pastilla *"¡Próximamente más premios!"* se proyecta fija en la cima (`y: 35`).
     - Despeje inferior exacto con `pb-[88px]` en el contenedor `main` para que la barra horizontal fija nunca tape los techos ni el botón `INICIO`.
  2. **Auto-Wrap Tipográfico con `<foreignObject>` (`RoadmapNodeItem.tsx`):**
     - Se reemplazó el `<text>` rígido de SVG por `<foreignObject>` con flexbox HTML y `line-clamp-2`, permitiendo que títulos largos de combos gastronómicos fluyan naturalmente en 2 renglones sin desbordar el viewport de 360px.
     - Contraste dinámico: texto blanco con sombra en la zona cósmica alta ($Y < 350$) y texto negro puro (`text-neutral-950`) en la zona media y baja para máxima legibilidad.
  3. **Corrección de Tap en `currentPoint` (`RoadmapPathSvg.tsx`):**
     - Se agregó `pointer-events-none` al indicador de corte actual para evitar que intercepte los clics dirigidos al nodo interactivo subyacente.
  4. **Ciclo Git y Ramas:**
     - `etapa-5` mergeada limpiamente con fast-forward en `main` (commit `ad0459e`).
     - Creación y apertura de rama limpia **`etapa-6`** para el Simulador Demo (`T59`).
- **Etiquetas:** `#frontend #geometria #roadmap #svg #etapa-6 #alta`
- **Tópico / Componente Afectado:** `web/src/components/roadmap/*`, `web/src/app/local/[id]/page.tsx`, `docs/local_demo_simulator_spec.md`.

### [NOTA-022] Refactorización Visual de Pantalla Principal (PWA), Status Island y Acuerdos de Onboarding/MVP
- **Fecha:** 2026-11-06 03:00
- **Categoría:** Frontend / UI-UX / Arquitectura / MVP / Gobernanza
- **Diagnóstico / Contexto:** Sesión de desarrollo y sincronización con Ramiro y Facundo para preparar la demo comercial oficial hacia el fin de semana. Refactorización modular de la Home de la PWA (`/`) sin sobrecarga de peso, y delimitación arquitectónica entre la PWA del cliente y el panel web del comerciante.
- **Implementaciones y Decisiones:**
  1. **Arquitectura Modular "Bloques de Lego" en Pantalla Principal:**
     - `TopBar.tsx`: Logo Vookly a la izquierda y botón de soporte WhatsApp con ícono `Headphones` de Lucide a la derecha.
     - `HomeGreeting.tsx`: Detección de hora local sin red (`new Date().getHours()`) con saludo dinámico (*Buen día / Buenas tardes / Buenas noches*) y copy activador: *"¿Qué premios vas a canjear hoy?"*.
     - `SmartRewardBanner.tsx` (**Status Island**): Píldora oscura flotante inspirada en Kokonut UI / Dynamic Island (`motion/react` ya instalado, 0 KB de librerías extra). Aplica lógica FIFO estricta:
       - Si hay premio desbloqueado: Muestra el más antiguo sin reclamar (*"¡PREMIO LISTO! • Coffee Shop"* -> *Café Clásico* con píldora *Canjear*).
       - Si está a 1 o 2 sellos: Indica proximidad (*"A SOLO 1 SELLO • Coffee Shop"* con píldora *Ver*).
       - Si está a 3+ sellos: Auto-ocultamiento total (desaparece del DOM).
     - `WalletSectionHeader.tsx`: Rótulo *"Tus tarjetas (4)"* con chip indicativo *"Deslizá ↕"*.
     - Preservación íntegra del `ScrollStack` de tarjetas de crédito interactivas desarrollado por Ramiro.
  2. **Estrategia de Onboarding para Demo de Campo (Hito Sábado):**
     - Se acordó separar la experiencia creando una **pantalla previa de Onboarding** con dos opciones: 
       a) Personalizar local en 1 minuto (nombre, color de tarjeta, primer producto y sellos).
       b) Saltar directo a demo precargada (*Coffee Shop*).
     - Incorporación de **Driver.js** (5 KB, MIT, touch nativo) para tour guiado paso a paso, a implementar por Jesús y Ramiro.
  3. **Delimitación Arquitectónica PWA vs. Panel Comercio:**
     - Plataforma 1: PWA Mobile-First para clientes (sin contraseñas, vía WhatsApp, gamificación y canje).
     - Plataforma 2: WebApp Responsive para comercio (operación de caja en <2s, numpad PC o celular táctil, administración y catálogo).
     - Ambas plataformas comparten un único backend y base de datos.
  4. **Antifraude y Modelo de Negocio SaaS:**
     - Planes escalados por cantidad de sucursales físicas y cupo de terminales concurrentes bajo la misma IP local.
     - Próxima sesión técnica de 3 a 4 horas con Facundo y Pedro dedicada al diseño y normalización de la base de datos.
- **Etiquetas:** `#frontend #ui-ux #status-island #pwa #onboarding #driverjs #arquitectura #alta`
- **Tópico / Componente Afectado:** `src/app/page.tsx`, `src/components/home/*`, `docs/refactor_pantalla_principal_pwa.md`, `docs/consideraciones_previas_mvp.md`, `docs/minuta_reunion_maqueta_onboarding_mvp_05_11.md`.

### [NOTA-021] Acuerdos de Asamblea Plenaria: Validación de PWA Demo, Migración a Plane, Reglas en Vuelo y Stack de IA
- **Fecha:** 2026-11-02 23:30
- **Categoría:** Gestión / Arquitectura / MVP / Asamblea
- **Diagnóstico / Contexto:** Asamblea general del equipo (Jesús, Facundo, Pedro, Ramiro). Se presentó la maqueta PWA, se consolidó el feedback de los 5 comercios visitados y se definieron decisiones estructurales para el MVP de Fase 1.
- **Resoluciones Principales:**
  1. **Validación Total de la PWA Demo:** El equipo adoptó la PWA de Jesús en Vercel como herramienta de ventas y demo oficial para las salidas de campo restantes.
  2. **Gobernanza de Diseño (Stitch vs. Lego):** Consenso unánime: Stitch solo para wireframes/inspiración visual y prompts. Cero exportación de código de Stitch a producción; el MVP se construye modularmente bloque a bloque.
  3. **Herramientas de Proyecto:** Migración oficial de Jira a **Plane** (soporta 12 usuarios gratuitos, integración MCP, opción VPS).
  4. **Stack de IA Unificado:** Uso de **CoreWeb** con DeepSeek V4 Flash (baja latencia y bajo costo para WhatsApp y rutinas), GLM (código) y DeepSeek Full (razonamiento pesado).
  5. **Reglas de Integridad en Vuelo:** Aprobado el modelo de versionado por tramo inmediato protegido (`docs/reglas_cambio_dinamico_premios_y_sellos.md`), historial inmutable y sustituto de mostrador por falta de stock.
  6. **Próximos Hitos:** Jesús investiga Meta Business API (WhatsApp oficial); Ramiro diseña audit log append-only; Facundo y Ramiro inician API de back-office interno; Jesús y Pedro completan los 5 locales en Córdoba. Próxima asamblea: Viernes 16:00 hs.
- **Etiquetas:** `#reunion #asamblea #plane #coreweb #pwa #mvp #alta`
- **Tópico / Componente Afectado:** `docs/minuta_reunion_general_lunes_02_11.md`, `p-fidelizar_master_notes.md`.

### [NOTA-022] Copy y Micro-Mensajes de Venta Vookly para Tarjeta Rotativa en Billetera
- **Fecha:** 2026-11-03 14:15
- **Categoría:** UX / Copywriting / Branding / Billetera
- **Diagnóstico / Contexto:** Selección y curación de frases cortas de alto impacto comercial para integrar en una tarjeta apilable o ticker interactivo dentro del mazo principal de la Billetera (PWA). Enfocado en agilidad de caja para el cajero y practicidad absoluta para el cliente, eliminando tecnicismos o palabras complejas.
- **Frases Canónicas Seleccionadas:**
  1. *"Vookly agiliza tu mostrador: fidelizás sin demorar ni un segundo la fila."*
  2. *"Tus clientes llevan tu local en el bolsillo gracias a Vookly."*
  3. *"Vookly convierte compras comunes en premios que dan ganas de volver."*
  4. *"Tus clientes abren Vookly directo desde WhatsApp."*
  5. *"Con Vookly, tus clientes nunca más pierden una tarjeta ni se olvidan de volver."*
  6. *"Vookly une a los mejores comercios de tu zona en una sola experiencia agilizada."*
- **Etiquetas:** `#copywriting #branding #vookly #billetera #ux #microcopy`
- **Tópico / Componente Afectado:** `docs/p-fidelizar_master_notes.md`, `src/components/cards/*`.

### [NOTA-023] Personalización Completa de Tarjeta en Onboarding (12 Hero Patterns y Cero Colisiones)
- **Fecha:** 2026-11-08 04:55
- **Categoría:** Frontend / UI-UX / Onboarding / PWA
- **Diagnóstico / Contexto:** Cierre de la etapa de bienvenida y personalización de local en la PWA Vookly. Se integró un selector de diseño de tarjeta en el Bottom Sheet de Onboarding (`MerchantOnboardingSheet.tsx`) y se unificó la estética del Aurora claro entre el Home (`/hub`) y la bienvenida (`/`).
- **Implementación Técnica:**
  1. **Catálogo de 12 Hero Patterns:** Integración de los 12 patrones exactos de heropatterns.com (Steve Schoger): *Formal Invitation, Topography, Hideout, Falling Triangles, Hexagons, Autumn, I Like Food, Anchors Away, Bubbles, Glamorous, Skulls, Endless Clouds* en `src/data/cardPatternsRegistry.ts`. Todos operan como data-URIs SVG ultralivianas (<1 KB) con inyección dinámica de color y opacidad calibrada (0.18).
  2. **Garantía Matemática de 0 Colisiones:** Mediante `getUniqueCardPatternAssignment`, si el comerciante elige un patrón, este se reserva para su tarjeta en 1ra fila y los 11 restantes se asignan de forma única a las 7 tarjetas mockeadas restantes del Hub. Si omite el paso, cada una de las 8 tarjetas recibe igualmente un patrón diferente.
  3. **Live Card Preview Reactivo:** Subcomponente `LiveCardPreview.tsx` que refleja en tiempo real el nombre, rubro, sellos, color de fondo y patrón seleccionado.
  4. **Paleta Oficial Estricta:** Subcomponente `CardColorPicker.tsx` limitado a los 8 colores de fondo oficiales del Hub.
  5. **Próximo Paso Inmediato:** Establecer e implementar el tour interactivo guiado con **Driver.js** sobre la PWA.
- **Etiquetas:** `#frontend #ui-ux #onboarding #heropatterns #pwa #livepreview #alta`
- **Tópico / Componente Afectado:** `src/components/landing/*`, `src/components/cards/*`, `src/data/cardPatternsRegistry.ts`.

### [NOTA-024] Tour Guiado Interactivo B2B con Driver.js, Editor de Comercio y Canal Comercial
- **Fecha:** 2026-11-09 21:30
- **Categoría:** Frontend / UI-UX / Driver.js / Ventas / PWA
- **Diagnóstico / Contexto:** Implementación de la Fase 4 de `[FIDELIZAR-4]` en Plane. El objetivo fue diseñar un tour guiado persuasivo de 8 pasos para comerciantes, balanceando la experiencia adictiva del cliente con el control y retorno para el dueño del negocio.
- **Implementación Técnica y Arquitectura:**
  1. **Orquestador Modular Aislado (`DemoTourProvider.tsx`):** Client Component puro protegido con `<React.Suspense>` (Next.js 16) montado en `layout.tsx`. Cero acoplamiento de páginas; ciclo de vida encapsulado y selectores semánticos inmutables `[data-tour="..."]`.
  2. **Persistencia Dual (`tourStorage.ts`):** `localStorage` versionado (`vookly_demo_tour_completed_v1`) para evitar re-aperturas molestas, y `sessionStorage` (`vookly_demo_tour_active_step_v1`) para reanudar el paso activo de forma transparente durante la navegación entre rutas (`/hub` <-> `/local/[id]`).
  3. **Guion de 8 Pasos Validados (`tourSteps.ts`):**
     - Paso 0: Bienvenida modal centrada (billetera digital en 1 min).
     - Paso 1: Cartelera giratoria bajo el saludo (fidelización pasiva y recurrencia sin pauta).
     - Paso 2: Billetera y ecosistema de tráfico cruzado (clientes compartidos entre nichos).
     - Paso 3: Entrada a tu negocio ("Tocá en tu tarjeta").
     - Paso 4: Dinámica del Roadmap y foco en el botón inferior de canje (`claim-reward-cta-btn`).
     - Paso 5: Lámina de canje, ticket rasgable, código de 4 dígitos válido por 15 minutos e ingreso en teclado numérico en mostrador.
     - Paso 6: Botón sintonizador para abrir el Editor de Comercio.
     - Paso 7: Editor de Comercio (mini-tarjeta `LiveCardPreview`, paleta de 8 colores en grilla completa, 12 patrones y botón "Guardar"). Aclara que a futuro se sumarán estilos propios e imágenes.
     - Paso 8 (Fases A y B): Regreso asistido al Hub por flecha superior y cierre comercial iluminando el ícono verde de WhatsApp con micro-shake animado.
  4. **Estética del Spotlight (`driver-theme.css`):** Recorte desenfocado con `filter: blur(8px)`, trazo perimetral grueso `stroke-width: 14px` y sombra ambiental `box-shadow: 0 0 35px 15px rgba(0,0,0,0.45)`, eliminando cualquier borde filoso o recto.
  5. **Botonera de Reinicio Rápido:** Botón visual *"Tour"* en la TopBar del Hub para relanzar la demo con un solo tap sin requerir comandos de consola.
  6. **Garantía en Demo de Roadmap:** `readyVoucher` forzado en modo demo para que el botón "Reclamar premio" esté siempre activo y el paso de canje nunca se trabe sin importar el estado inicial de sellos.
- **Etiquetas:** `#frontend #driverjs #tour-guiado #ventas #b2b #pwa #alta`
- **Tópico / Componente Afectado:** `src/components/tour/*`, `src/components/TopBar.tsx`, `src/components/local/LocalDemoSimulatorModal.tsx`, `src/app/local/[id]/page.tsx`, `docs/TOUR_GUIDE_SPEC.md`.

### [NOTA-025] Acuerdos de Asamblea Semanal: Salidas en Formosa, Protocolo Presencial, Roadmap Infinito y Planes por Feature Flags
- **Fecha:** 2026-11-11 17:15
- **Categoría:** Gestión / Comercial / Modelo de Negocio / PWA / Asamblea
- **Diagnóstico / Contexto:** Asamblea general del equipo (Jesús, Pedro, Facundo, Nahuel, Ramiro). Se contrastaron los resultados de la calle en Formosa (heladerías/panaderías) con Córdoba (cafeterías) y Buenos Aires (barberías). Se consolidó el protocolo comercial para el equipo, se debatió el modelo de precios y la psicología del roadmap infinito frente a las tarjetas tradicionales.
- **Resoluciones Principales:**
  1. **Validación en Formosa (Locales Independientes vs. Franquicias):** Facundo y Nahuel relevaron 3-4 heladerías y 3 panaderías. En franquicias (Duomo, Cremolatti) hay traba burocrática centralizada; en independientes la recepción fue sobresaliente:
     - **Panadería Flora:** El encargado propuso reunión fuera de hora para ver la app en profundidad.
     - **Heladería Artesanal Necochea:** Se gestionan 100% con papel y lápiz (cero Excel), pidieron precio y coordinan reunión con los dueños.
  2. **Protocolo Comercial Presencial Obligatorio (Jesús):**
     - Prioridad presencial: el empleado no es vendedor de apps; no mandar el link solo por WhatsApp sin haberles guiado la demo en persona primero.
     - Efecto memoria: recordar y llamar por su nombre al local y al personal que atendió antes.
     - Manejo de "No soy el dueño": revalorizar la opinión del empleado de mostrador por ser quien mejor conoce al cliente final.
     - Respuesta ante "¿Cuánto cuesta?": no inventar precios fijos en fase 0; ofrecer 2-3 semanas de prueba gratis y anclar el costo a ventas chicas del propio local (*"con vender 3 kg de pan o 4 galletas pagás el servicio del mes"*).
  3. **Psicología de Gamificación (Roadmap Continuo vs. Reseteo a Cero):**
     - Las tarjetas tradicionales que vuelven a cero provocan sensación de pérdida de progreso y abandono.
     - Vookly adopta el modelo Duolingo/Candy Crush: progreso continuo donde los sellos no vuelven a cero al canjear un premio intermedio, reteniendo al cliente durante 4-6 meses.
  4. **Modelo de Planes por Límites de Hitos y Feature Flags:**
     - En vez de limitar qué productos pueden regalar, se restringe la cantidad de premios en el mapa (Plan Básico: 2-3 premios gratis; Plan Pro: 7-8 premios y personalización visual con branding propio).
     - Arquitectura técnica: construir el MVP con todas las features activas y degradar planes mediante flags/switches condicionales limpios.
  5. **Infraestructura, Dominio y Caja:**
     - Nahuel pasará CBU para adquirir el dominio de Vookly (~30k ARS) prorrateado entre todos.
     - Twilio ($10-15 USD/mes) se financiará como inversión inicial del equipo.
     - Pedro creará hoja bloqueada de gastos e inversión inicial en el Excel compartido.
     - Cierre estricto de Fase 0 (10 nichos por ciudad) para esta semana; reunión técnica para Meta Business API con Facundo jueves/viernes.
- **Etiquetas:** `#reunion #asamblea #ventas #gamificacion #modelo-negocio #roadmap #pwa #alta`
- **Tópico / Componente Afectado:** `docs/minuta_reunion_general_miercoles_11_11.md`, `docs/p-fidelizar_master_notes.md`.

### [NOTA-026] Especificación de Fix: Desacople y Sincronización Dinámica de Primer Hito en Driver.js (Roadmap vs Footer)
- **Fecha:** 2026-11-11 18:30
- **Categoría:** Frontend / UI-UX / Driver.js / Roadmap / Bugfix-Spec
- **Diagnóstico / Contexto:** Detección de inconsistencia durante la demostración en vivo de la PWA. En la vista `/local/[id]` (Coffee Shop predeterminado), el footer summary muestra el botón de canje para "Café Clásico" (hito del sello 5) a pesar de que el local inicia con 15 sellos acumulados en el mock. Al mismo tiempo, el Paso 4 del tour de Driver.js asume de forma estática o desalineada la presencia del botón de reclamo, generando una desconexión visual entre la posición del cliente en el Roadmap y lo que ofrece el footer.
- **Análisis de los 2 Escenarios de Entrada:**
  1. **Escenario A (Omitir Onboarding):** El comerciante entra directo por la bienvenida sin configurar nada. Cae en la tarjeta predeterminada (Coffee Shop, 15 sellos). El primer hito de premio histórico es el Sello 5 ("Café Clásico"), pero el progreso real del cliente en el mock es 15, cuyo hito correspondiente es el Sello 15 ("Tostado Especial").
  2. **Escenario B (Onboarding Personalizado):** El comerciante crea su local en la bienvenida (ej: Heladería, 2 sellos para "Helado 2 bochas", o 3 sellos para "Corte clásico"). El primer hito de premio puede ubicarse en **cualquier umbral arbitrario de sellos (N sellos)**.
- **Invariante Universal Identificado por Jesús:**
  - Lo único común e inmutable entre el Escenario A y el Escenario B es que **ambos productos representan el primer hito de entrega del roadmap (`rewardMilestones[0]`)** configurado para ese local.
- **Lineamientos de Corrección Técnica (Para Próxima Sesión - Cero Código Hoy):**
  1. **Sincronización de Coherencia en Footer (`LocalFooterSummary`):**
     - Si el cliente tiene 15 sellos y el hito de 15 es "Tostado Especial", el footer no puede decir "Café Clásico". Debe reflejar con total fidelidad el premio que realmente corresponde al estado de sellos actual (`currentStamps`), o sincronizar el estado demo para que coincida exactamente con el hito en foco.
  2. **Driver.js Dinámico y Desacoplado (Paso 4):**
     - El selector de Driver.js debe estar preparado para identificar y enfocar con total precisión el **primer producto a reclamar** de forma agnóstica:
       - Si enfoca el Roadmap: debe apuntar dinámicamente al primer nodo de premio del mapa (`[data-tour="first-reward-node"]` o el nodo que represente `rewardMilestones[0]`), sin importar si está ubicado en el sello 2, 5 o 10.
       - Si enfoca el footer inferior: el botón `[data-tour="claim-reward-cta-btn"]` debe contener el nombre y los sellos exactamente vinculados a ese primer hito o al hito alcanzado, garantizando que el usuario entienda qué está canjeando y por qué.
- **Etiquetas:** `#driverjs #roadmap #bugfix-spec #onboarding #sync #alta`
- **Tópico / Componente Afectado:** `src/components/tour/tourSteps.ts`, `src/components/tour/DemoTourProvider.tsx`, `src/app/local/[id]/page.tsx`, `src/components/local/LocalFooterSummary.tsx`, `src/components/roadmap/RoadmapCanvas.tsx`.

---

### [NOTA-027] Manual de Marca Vookly (`FIDELIZAR-34`): Etapa DECIDIR Cerrada y Marco de la Etapa EXPRESAR Armado
- **Fecha:** 2026-12-01 04:00
- **Categoría:** Branding / Documentación / Plane / Estrategia de Marca
- **Diagnóstico / Contexto:** El Manual de Marca (work item `FIDELIZAR-34`) se trabaja en dos ejes ortogonales que antes se confundían bajo la palabra "fase": **Eje A - secuencia de trabajo** (4 etapas: DECIDIR → EXPRESAR → DOCUMENTAR → SISTEMATIZAR) y **Eje B - contenido del manual** (7 secciones: Brand Overview, Logo System, Color System, Typography, Imagery, Voice & Tone, Application Examples). El cruce clave: la Etapa 1 (DECIDIR) **no es un capítulo del manual**, alimenta las secciones 1 y 6. Por eso sus respuestas no son subtareas.

- **Cierre de la Etapa 1 (DECIDIR):** Las 4 preguntas se respondieron mediante **grill-me en dos rondas** (13 decisiones registradas en `GRILL-ME.md`). El usuario tomó **4 decisiones que se apartan de las recomendaciones de la investigación** y confirmó explícitamente que son **apuestas conscientes, no errores**:
  1. **¿A quién le hablamos?** Al **comerciante** de barrio independiente (1 a 3 locales, sin área de marketing ni sistemas). 4 nichos relevados en Fase 0: cafeterías, heladerías, panaderías y barberías, en Córdoba, Formosa y Buenos Aires. El **consumidor final queda FUERA del manual** en esta etapa.
     - *Advertencia de alcance:* el único consumidor final investigado es el de **Cafeterías-Córdoba** (Buyer Persona). Los otros 3 nichos relevaron al comerciante, no a su cliente. **No existe perfil de consumidor común a los 4 nichos**; si algún día se escribe lenguaje para el consumidor, será **por nicho**.
  2. **¿En qué categoría estamos?** *"Un software de fidelización para comercios"*. **Desvío consciente** de la recomendación. Consecuencia asumida: el comerciante **compara opciones** y el precio entra en la comparación. El manual deberá dar razones de elección que no sean precio.
  3. **¿Qué nos hace distintos?** *"Los sellos no se reinician y el premio lo elige el comercio"* (roadmap infinito). Es el único diferencial que un competidor **no copia sin cambiar su modelo de sellos**. La **razón de elección** frente a otro software es *"el cliente nunca pierde lo que acumuló"*: **es el mismo mensaje central**, uno desde el mecanismo y otro desde el beneficio.
  4. **¿Cómo queremos sonar?** Arquetipo *"El Compañero de barrio"* (**desvío consciente**), tono *"aspiracional"* (**desvío consciente**) que **MANDA sobre la sobriedad**. Calidez **en el contenido, no en la forma de escribir** (el lenguaje coloquial no se usa como recurso). Voseo rioplatense. Vocabulario del comerciante. Una sola voz, con ejemplos por superficie.
     - **Límites duros:** (1) nunca prometer números ni plazos concretos; (2) nunca usar urgencia falsa ni atacar competidores por nombre.
     - **Claims prohibidos (3 bloques):** lo que el MVP descartó (campañas WhatsApp, base de contactos, CRM), promesas técnicas que no existen (IA, predicción, automatización total), y jerga de consultoría (ROI, sinergia, escalabilidad).

- **⚠️ CONSECUENCIA CRÍTICA PARA EL CÓDIGO:** El tono *"aspiracional manda sobre la sobriedad"* **reemplaza formalmente** la instrucción previa dada para el tour de Driver.js (*"comunicación B2B madura, sobria"*). **El tour ya implementado está escrito en el tono viejo y requerirá revisión** cuando se aplique el manual.

- **Marco de la Etapa 2 (EXPRESAR) — armado, sin respuestas:** Se reemplazó una versión mínima previa que tenía 2 defectos: (a) empezaba por Color, cuando el Color no se puede elegir antes que el Concepto; (b) **no tenía la página de Don'ts del logo**, que el propio plan de trabajo llama *"la sección más importante del manual"*. Quedaron **5 decisiones ordenadas con 41 casilleros**:
  1. **Concepto de marca** (1) — el puente entre la estrategia y lo visual. **Desbloquea todas las demás.**
  2. **Logotipo** (12) — construcción, 6 variantes, reglas de uso, y **10 Don'ts ya redactados con su porqué** (incluido el más útil en la práctica: *"si tenés que achicar el logo para que se lea, el fondo está mal"*).
  3. **Color** (10) — paleta de marca, 3 funcionales, 3 pares de contraste WCAG. **Límite duro: máximo 2-3 colores de marca más neutros.**
  4. **Tipografía** (14) — 2 familias máximo con **licencia verificada antes de adoptar**, escala de 5 niveles, composición.
  5. **Estilo de imagen** (4, **opcional**) — si no hay presupuesto de producción fotográfica, queda como reglas de descarte sin banco propio.

- **Restricciones heredadas de la Etapa 1 que limitan el concepto de marca:** no infantil ni caricaturesco (el comerciante maneja datos y paga suscripción); no frío ni corporativo-genérico (arquetipo cálido); **no depender de un nicho** (4 nichos, 3 provincias); **no ser cliché del rubro** (corazones, estrellas y tarjetas de cartón "son de todos").

- **⚡ Tensión central de la Etapa 2:** *"El Compañero de barrio"* empuja naturalmente hacia lo cálido-informal (corazones, estrellas, tipografía redondeada), pero el tono aspiracional manda y el comerciante maneja datos de clientes y paga una suscripción. **La restricción "no ser cliché del rubro" es la más filosa del marco.**

- **Arquitectura de dos lugares (texto vs. binarios):** Drive (`Branding/`) guarda archivos fuente, SVG, PNG y fuentes licenciadas. Git (`docs/`) guarda valores (HEX, medidas), texto y punteros a Drive. Un archivo puente: `docs/manual_marca_decisiones.md`.

- **Etiquetas:** `#branding #manual-marca #fidelizar-34 #plane #estrategia #fundamentos #alta`
- **Tópico / Componente Afectado:** `docs/manual_marca_decisiones.md`, `docs/manual_marca_plan_trabajo.md`, `GRILL-ME.md`, `docs/minuta_reunion_general_viernes_27_11.md`, Plane `FIDELIZAR-34`, y (por la revisión de tono pendiente) `src/components/tour/tourSteps.ts` y `src/data/landingContent.ts`.

---
- **Fecha:** 2026-11-01 05:00
- **Categoría:** Arquitectura / Negocio / Backend / Gamificación
- **Diagnóstico / Contexto:** Definición de reglas de negocio y modelo de base de datos para resolver el dilema de comerciantes que modifican umbrales de sellos o productos mientras los clientes ya tienen progreso acumulado en la PWA.
- **Solución y Reglas de Negocio:**
  1. **Si aumentan los sellos (ej: de 6 a 8):** Rige la protección del tramo en vuelo. A los clientes que ya están en ese tramo se les respeta el umbral original mediante el campo `premio_asegurado` (`in_flight_milestone`).
  2. **Si bajan los sellos (ej: de 6 a 4):** Rige el principio de favorabilidad automática. Si el cliente ya tenía 4 o más sellos, el premio se desbloquea en el acto (`reward_ready`).
  3. **Ciclo del Interruptor:** Al canjear en caja, `premio_asegurado` pasa a `null`. Con el primer sello que sume en el siguiente tramo, se vincula automáticamente a la versión oficial vigente del local.
  4. **Inmutabilidad del Pasado:** Los premios históricos ya canjeados permanecen intocables en la base de datos como asiento contable.
- **Etiquetas:** `#arquitectura #negocio #in-flight-rules #gamificacion #backend #alta`
- **Tópico / Componente Afectado:** `docs/reglas_cambio_dinamico_premios_y_sellos.md`.

---
| `#mecanica-sellos` | Reglas matemáticas, cálculo de ROI y umbrales de sellos | [NOTA-007] |
| `#reunion` | Minutas y resoluciones oficiales de asamblea de equipo | [NOTA-004], [NOTA-007] |
| `#metodologia` | Metodología de validación, filtros de preguntas y secuencia | [NOTA-008] |
