# Minuta Reunión General — Viernes 27/11/2026

> **Fase:** 1 — Arranque y Arquitectura
> **Participantes:** Jesús (JP), Facundo, Nahuel, Ramiro, Pedro
> **Fuente:** Dos transcripciones Granola de la misma reunión (usuarios distintos), contrastadas.
> **Documento consolidado:** incluye las diferencias entre ambas fuentes marcadas explícitamente.

---

## 1. Fase 1: Alcance y Enfoque del MVP

- **Fase 1 arranca desde cero:** app real, sin mockups ni placeholders, con base de datos propia.
- Se puede tomar como referencia la demo, pero **todo lo demás se rehace**.
- **Foco exclusivo en gamificación y fidelización.** Sin CRM de contactos ni campañas.
- **Panel del comerciante simplificado:** configuración de tarjeta, cantidad de sellos y productos.
- **Discurso de venta del MVP:** herramienta gamificada de fidelización de clientes.
  - **Se descarta del discurso:** campañas por WhatsApp, base de datos de contactos, CRM avanzado.
  - Todo lo de Meta y campañas queda para una **segunda etapa**.
- **Hito final de Fase 1:** al menos 2–3 beta testers usando la app en producción.
- **Transición a Fase 2:** planes de suscripción listos, tenants configurados, sistema de alta automática operativo.
- **Ventana objetivo:** diciembre–enero.

---

## 2. Canales de Comunicación: WhatsApp y SMS descartados

### WhatsApp / Meta

- **WhatsApp está fuera del MVP** por restricciones de Meta Business (cuenta de negocio no verificada).
- **Se descartan los mensajes automáticos.** El número comercial de soporte/contacto **sigue intacto**.
- **Único bloqueo:** cuenta de negocio verificada en Meta Business.
- **Plan:** contratar línea con plan habilitado y rehacer el proceso de verificación.
  - Costo referenciado: **~$15.000–$24.000 ARS** según fuente.
  - **Facu** recibe un nuevo chip y debe rehacer el proceso con ese número.
- **Referencia de costos:** 2.000+ mensajes en Meta Business ≈ $30.000 ARS total.
- **Contacto clave:** Gaby / Leo — tiene Meta Business activo en su clínica y ofreció guiar el proceso. Facu ya estuvo con él.
- **Objetivo:** retomar Meta en **enero/febrero**. Si no funciona, dar de baja la línea al segundo mes.
- **Acción de resguardo:** mantener los números de teléfono en la base de datos **desde ya**, para facilitar las campañas cuando Meta esté disponible.

### SMS

- **Descartado como canal de campañas** por costo prohibitivo.
  - Referencia: ~$1.500 por mensaje vs. ~$200 en WhatsApp (fuente 2).
  - Proyección: 20 clientes × 3 mensajes × 4 comercios = presupuesto agotado antes de lanzar.
- **Uso permitido: un solo SMS por cliente**, para validar la cuenta en el primer uso de la PWA.
  - El mensaje contiene el link de la PWA. Alternativa: entrega del link por correo.

### Alternativa adoptada: Push de PWA

- **Propuesta:** reemplazar WhatsApp/SMS con notificaciones push vía PWA.
- La PWA es instalable desde Chrome (tres puntos → "Instalar").
- **La interfaz debe mostrar cómo instalarla** para que los clientes lo entiendan.
- Permite avisar al cliente cuando le falta un sello, puede canjear, o hay nuevos locales.
- **Reduce costos drásticamente** vs. SMS o WhatsApp.
- **Caveat:** habilita notificaciones de todo Chrome, no solo de Vookly.
- **Pendiente técnico:** probar rutas únicas por usuario dentro de una PWA multi-tenant.

---

## 3. Arquitectura de la Aplicación

### División en dos planos

| Plano | Alcance |
| :--- | :--- |
| **Control Plane (Back Office)** | Suscripciones, planes, entitlements, tenants, roles, auditoría, Mercado Pago |
| **Data Plane (Front Office)** | Lógica de negocio: roadmaps, puntos, usuarios finales de comercios |

Dos **bases de datos independientes**.

### Tres frontends sobre esta base

1. **Admin panel de Vookly** — super admin, web desktop, interno
2. **Admin panel del comercio** — responsive / mobile-first, acceso por link
3. **PWA del usuario final** — 100% mobile

Todo bajo el mismo dominio, con rutas separadas.

### Punto de entrada

Landing page con CTA que dispara el onboarding del comercio.

### Hitos

- **Hito técnico de Facu:** conectar Mercado Pago al Control Plane y validar que un pago de $1 habilite una suscripción.
- **A futuro:** tercera base de datos consolidada de usuarios de todos los tenants (propuesta de valor para comerciantes).

---

## 4. Autenticación y Seguridad de la PWA

### Debate sobre identificación del cliente

| Opción | Veredicto |
| :--- | :--- |
| URL única por cliente | ❌ **Descartada** — vulnerable si se comparte el link |
| PWA multi-tenant con login propio | ✅ **Acordada** |

### Mecanismo acordado para el MVP

- **Login:** número de teléfono + contraseña generada, con sesión de ~15 días.
- **OTP temporal** como alternativa para acceso sin contraseña fija.
- **Recuperación de contraseña** requiere correo verificado previamente.
  - Implica sistema de envío de mails (SMTP / correo corporativo).
  - **Dominio de Vookly ya comprado**; falta configurar en VPS/host.
  - Costo del correo corporativo: **~$10.000–$15.000 ARS**.
- **Consenso:** la capa de seguridad completa se deja para cuando haya más volumen. Para el MVP el riesgo de fraude es bajo y muy situacional.

---

## 5. Hitos por Área

### Back Office (Control Plane)

1. DB admin + procesamiento de suscripción (Mercado Pago) + asignación de entitlements.
2. UI básica + CRUD completo de entidades.
3. Gestión integral de tenants, usuarios, roles y entitlements configurables.

### Front Office (Data Plane / PWA)

1. **Branding, manual de marca, design system + landing page con CTA lista para onboarding.**
2. PWA reconstruida con estándares de producción (basada en la demo).
3. Onboarding del comercio integrado con el back office + admin panel básico del comercio.
4. Mecanismo de canje testeado + auditoría UX + validaciones de seguridad (ej. doble canje simultáneo).

**Los hitos 1 de ambas áreas son independientes y pueden avanzar en paralelo.**

Borrador de planes de suscripción (freemium + 2 planes pago) a definir **entre el hito 1 y el 2**.

---

## 6. Organización del Equipo y Compromisos

- **Trabajo individual:** cada uno responsable de su tarea y sus tiempos.
- **Colaboración en pares** solo cuando tenga sentido.
- **Facu y Pedro** arman el plan y delegan tareas al resto del equipo.
- **Reglas de compromiso:**
  - Solo aceptar tareas que se puedan completar con certeza.
  - No aceptar por acumular remuneración.
  - Avisar con anticipación si no se puede; buscar reemplazo dentro del equipo.
  - **Tareas completadas = certificado para la remuneración futura.**
  - Tareas no completadas se tienen en cuenta negativamente.
- **Remuneración:** desde Fase 1 en adelante se contabiliza participación. **Fase 0 fue período de prueba.**
- **Carta de compromiso formal:** se evalúa solo si la Fase 1 no avanza bien por las buenas.

### Disponibilidad diciembre/enero

| Persona | Disponibilidad |
| :--- | :--- |
| **Jesús (JP)** | ⚠️ Diferencia entre fuentes: "se queda en Córdoba el mayor tiempo posible" (f1) vs. "hasta mediados de diciembre; vuelve lo antes posible en enero" (f2). Sin notebook limita el trabajo en Formosa |
| **Facu** | Disponible hasta ~20 de diciembre. Viaje de una semana a mediados de enero |
| **Nahuel** | En Formosa. Disponible salvo fechas festivas |
| **Ramiro** | ⚠️ Diferencia entre fuentes: "en Buenos Aires, curso presencial una vez por semana en Capital" (f1) vs. "en Córdoba, curso presencial en Capital" (f2) |

---

## 7. Proyecto Paralelo: Landing para Barbero

- **Cliente de Facu:** un barbero que quiere una landing page simple.
- **Propuesta:** $150.000 ARS, dividido en 2–3 cuotas.
- **Ejecutores:** Ramiro y Nahuel (ambos confirmaron interés).
- **Incluir fee de mantenimiento mensual** (cambios de precios, contenido).
- **Nota:** Este proyecto **no es Vookly**. Es trabajo aparte del equipo.

---

## 8. Próximos Pasos

| Acción | Responsable | Nota |
| :--- | :--- | :--- |
| Juntarse con Pedro y **convertir el Excalidraw en tareas del plan** | ⚠️ Facu (f2) / Pedro estudia el Excalidraw (f1) | Foco en hitos 1 de BO y FO, que son independientes |
| **Compartir versión actualizada del Excalidraw al grupo** | Facu | Avisar si se modifica, para que nadie trabaje desactualizado |
| **Contratar línea con plan habilitado para Meta Business** | Facu | Nuevo chip en camino. Target: activo en enero/febrero |
| **Coordinar con Gaby/Leo para configurar Meta Business** | Facu | Leo ya tiene Meta Business activo en su clínica |
| **Configurar dominio en VPS/host y evaluar correo corporativo** | — | Dominio comprado; correo necesario para SMTP de recuperación |
| **Enviar presupuesto de landing al barbero y coordinar ejecución** | Facu | Ramiro y Nahuel ejecutan |

---

## 9. Discrepancias entre las dos fuentes (misma reunión)

Marcadas para que el equipo resuelva, no para asumir:

| Dato | Fuente 1 | Fuente 2 |
| :--- | :--- | :--- |
| **Costo SMS** | "prohibitivo" (sin número) | "$1.500 por mensaje vs. $200 en WhatsApp" |
| **Plan Meta** | "$20.000–$24.000 ARS" | "$15.000–$24.000 ARS" |
| **JP en Córdoba** | "el mayor tiempo posible" | "hasta mediados de diciembre" |
| **Ramiro** | "en Buenos Aires" | "en Córdoba" |
| **Quién convierte el Excalidraw** | Pedro lo estudia | Facu se junta con Pedro |

---

## 10. Estado de la Fase 0

- **Fase 0 cerró al ~70%** (fuente 1). Fase 1 debe cerrar al **100%**.
- Clientes contactados en la Fase 0 **esperan resultados**: hay riesgo real de perderlos si se demora más.

---

**Fuentes:**
- Transcripción 1: `https://notes.granola.ai/t/74421c98-053e-4bff-b6dc-d2d493636716-00demib2`
- Transcripción 2: `https://notes.granola.ai/t/611e7b19-e84e-4fdf-b5f6-6a0efb0cb356`
