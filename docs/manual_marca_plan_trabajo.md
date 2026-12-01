# Plan de Trabajo — Manual de Marca Vookly

> **Work item Plane:** `FIDELIZAR-34`
> **Módulo:** Vookly Platform (Frontoffice)
> **Fecha:** 2026-12-01
> **Estado:** Borrador — plan de ejecución, sin ejecutar

---

## 0. Aclaración de términos (leer primero)

En este documento hay **dos ejes distintos** que se cruzan. Es la fuente principal de confusión, así que se separan explícitamente.

| Eje | Qué responde | Cuántos elementos |
| :--- | :--- | :--- |
| **A. Secuencia de trabajo** | ¿En qué orden se hace el trabajo? | 4 etapas |
| **B. Contenido del manual** | ¿De qué está hecho el documento final? | 7 secciones |

**No son lo mismo:**
- El **Eje A** es un *proceso*. Produce decisiones e insumos, no archivos entregables.
- El **Eje B** es el *índice del documento*. Es el entregable final.

La **Etapa 3** del Eje A produce el documento del Eje B. Las demás etapas la alimentan.

---

## 1. Eje A — Secuencia de trabajo (4 etapas)

### Etapa 1 — DECIDIR

Sentarse a responder cuatro preguntas, **sin diseñar nada todavía**. No produce logo, ni color, ni tipografía.

| # | Pregunta | Qué se define |
| :--- | :--- | :--- |
| 1 | ¿A quién le hablamos? | El comercio y la persona concreta a la que se le vende |
| 2 | ¿En qué categoría estamos? | La referencia mental del comerciante al compararnos |
| 3 | ¿Qué nos hace distintos? | Los diferenciadores reales, no promesas |
| 4 | ¿Cómo queremos sonar? | Tono, voz, qué palabras se usan y cuáles se evitan |

**Naturaleza:** insumos. No es un entregable. Se escriben, se aprueban y se consumen en la Etapa 3.

**Principio que justifica arrancar acá:** el error más caro es diseñar la identidad visual antes de que exista la estrategia. El diseño amplifica claridad; no la crea.

---

### Etapa 2 — EXPRESAR

Con las respuestas de la Etapa 1 ya cerradas, se eligen las piezas visuales:

- Logotipo (y sus variantes)
- Paleta de color
- Tipografía
- Estilo de imagen / ilustración

**Naturaleza:** piezas sueltas. Todavía no es el manual; son los materiales que el manual va a documentar.

**Restricción de color:** máximo 2–3 colores de marca más neutros. Más colores generan caos, no identidad.

---

### Etapa 3 — DOCUMENTAR

Se juntan todas las decisiones y piezas anteriores en **el Manual de Marca**. Es el entregable (`FIDELIZAR-34`).

**Naturaleza:** el documento final. Ver Eje B.

---

### Etapa 4 — SISTEMATIZAR

Traducir el Manual de Marca a **tokens utilizables en código** (color, escala tipográfica, espaciados, radios).

**Naturaleza:** **NO es parte de este work item.** Es `FIDELIZAR-35` (`Design.md`).

Por eso en Plane existe la dependencia:
```
FIDELIZAR-34 (Manual de Marca)
   └─ blocking → FIDELIZAR-35 (Design.md)
```

El manual dice *qué es la marca*. `Design.md` dice *cómo se usa en el producto*.

---

## 2. Eje B — Contenido del manual (7 secciones)

Este es el índice del documento entregable. Cada sección indica de qué etapa de trabajo sale su contenido.

| # | Sección | Qué incluye | Sale de |
| :--- | :--- | :--- | :--- |
| 1 | **Brand Overview** | Misión, valores, personalidad, audiencia | Etapa 1 (DECIDIR) |
| 2 | **Logo System** | Logo principal, ícono, espacio de respeto, tamaño mínimo, variantes de color, y la página de *Don'ts* | Etapa 2 (EXPRESAR) |
| 3 | **Color System** | Paleta primaria (HEX/RGB/CMYK), secundaria, funcionales, ratios de uso, notas de accesibilidad | Etapa 2 (EXPRESAR) |
| 4 | **Typography** | Tipografías, escala tipográfica con valores exactos, pesos, licencias | Etapa 2 (EXPRESAR) |
| 5 | **Imagery** | Estilo de fotografía/ilustración, formato "esto sí / esto no" | Etapa 2 (EXPRESAR) |
| 6 | **Voice & Tone** | 3–4 atributos de voz, tabla "somos / no somos", ejemplos antes/después, palabras a usar y evitar | Etapa 1 (DECIDIR) |
| 7 | **Application Examples** | Tarjeta de presentación, firma de email, plantilla de presentación, redes | Etapa 3 (DOCUMENTAR) |

### El cruce entre ejes (punto clave)

La **Etapa 1 (DECIDIR) no es un capítulo del manual.** Alimenta **dos** capítulos:

- Sección 1 — *Brand Overview*
- Sección 6 — *Voice & Tone*

Por eso las respuestas de la Etapa 1 no pueden ser subtareas del manual: su contenido termina **dentro** del manual, en dos secciones distintas.

---

## 3. Profundidad esperada del manual

Para una startup en etapa temprana, **no se necesita un manual de 100 páginas**. La extensión objetivo es de **10 a 15 páginas**: cubre la mayoría de las preguntas de uso y escala sin romperse.

**La sección más importante para prevenir errores es la página de *Don'ts* del logo.**

---

## 4. Criterio de subtareas en Plane

**Regla:** una subtarea solo se justifica si **sobrevive por sí sola** — es decir, si tiene sentido como tarjeta aparte, con su propio estado, su propio dueño y su propio cierre.

| Elemento | ¿Va como subtarea? | Por qué |
| :--- | :--- | :--- |
| Las 4 preguntas de la Etapa 1 | ❌ No | Son insumos, no entregables. Terminan dentro de las secciones 1 y 6 |
| Las piezas de la Etapa 2 (logo, color, tipografía) | ❌ No | Son partes del documento, no documentos aparte |
| Las 7 secciones del manual | ❌ No | Son el manual mismo; no pueden ser hijas de sí mismas |
| La Etapa 4 (tokens) | ❌ No | Es `FIDELIZAR-35`, otro work item |
| Una investigación que la Etapa 1 revele (ej: entrevistar comercios) | ✅ Sí | Entregable con vida propia, revisable y cerrable aparte |

**Conclusión operativa:** `FIDELIZAR-34` arranca **sin subtareas**. La descripción del work item lleva el mapa completo (los dos ejes), y las subtareas se crean **solo si la Etapa 1 revela** una investigación con entregable propio.

---

## 5. Qué se cargará en `FIDELIZAR-34` cuando la Etapa 1 esté cerrada

1. **Descripción HTML** con:
   - El plan de las 4 etapas (Eje A)
   - El índice de las 7 secciones (Eje B)
   - La tabla de traducción de las 4 respuestas a las secciones 1 y 6
2. **Subtareas** únicamente si la Etapa 1 reveló investigaciones con entregable propio.

---

## 6. Test de cierre del manual (Day-One Test)

Aplicar al finalizar la Etapa 3. Cuatro verificaciones:

| Verificación | Pregunta |
| :--- | :--- |
| **Encontrable** | ¿Una regla se encuentra en menos de 2 minutos? |
| **Específica** | ¿Cada regla tiene un valor (HEX, px, cantidad de palabras) o un ejemplo, en vez de adjetivos como "moderno"? |
| **Aplicada** | ¿Hay plantillas listas para usar, o solo reglas? |
| **Vigente** | ¿Coincide con lo que está vivo en la PWA hoy? |

**Test integral:** ¿Podría alguien nuevo, con solo el manual y las plantillas, producir una sección de landing, un anuncio y una slide de venta **sin preguntar nada**?

---

## 7. Resumen en una línea

> **DECIDIR** (4 respuestas) → **EXPRESAR** (logo, color, tipo) → **DOCUMENTAR** (el manual de 7 secciones) → y eso desbloquea **`FIDELIZAR-35` Design.md** (los tokens).
