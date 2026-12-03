# Screens

Decisiones de diseño de cada pantalla **antes de implementarla**. El prototipo HTML que las ilustraba se retiró (ver D21); sigue en el historial de git (commit `6f8d5d9`).

Formato: **objetivo** · **qué se ve (por orden de importancia)** · **decisiones**.

---

## Socorrista

### S1 · Hoy (sin fichar)
- **Objetivo:** que fichar sea lo primero y lo más fácil.
- **Qué se ve:**
  1. Cabecera: piscina, fecha y acceso al perfil.
  2. **BotónFichar**: "Fichar entrada", con el horario del turno debajo.
  3. Tarjeta "Tu turno de hoy": horario y compañeros.
  4. Dos TarjetasAcción: **Solicitar cierre** y **Pedir material**.
  5. "Mis solicitudes": las abiertas, con su estado.
- **Decisiones:**
  - El botón de fichar está **arriba**: es lo primero que se ve al abrir la app.
  - Solicitar cierre va con **borde rojo pero sin rellenar**. Se ve, pero no compite con fichar ni asusta cuando no hay tormenta.
  - Lo que no es urgente va al final: se ve haciendo scroll.

### S2 · Hoy (en turno)
- **Objetivo:** confirmar que ya has fichado sin tener que leer.
- **Qué cambia:**
  - El botón pasa a **verde**: "En turno desde 10:58 · 2 h 14 min".
  - Debajo aparece un botón secundario: **Fichar salida**.
  - Si no hay conexión, se ve la etiqueta *Sin conexión · se enviará al recuperarla*.
- **Decisiones:**
  - **Fichar salida no es el botón grande** mientras dura el turno: evita fichar la salida sin querer. Pasa a ser el botón principal a la hora de salida.
  - El **tiempo en turno** se ve siempre. Responde a "¿cuánto llevo?" y refuerza que el fichaje ha funcionado.

### S3 · Solicitar cierre → Motivo
- **Objetivo:** elegir el motivo con un solo toque.
- **Qué se ve:**
  - Arriba, un **aviso fijo**: "Si hay peligro, desaloja el agua YA. No esperes la respuesta."
  - 4 tarjetas grandes (2 × 2): Tormenta · Contaminación del agua · Avería · Otro.
- **Decisiones:**
  - El aviso de seguridad va **antes** de las opciones: se lee aunque no se lea nada más (D13).
  - **Iconos grandes**: se reconocen antes de leer.

### S4 · Solicitar cierre → Confirmar
- **Qué se ve:** el motivo elegido, el interruptor **Agua desalojada** (si se activa, se guarda la hora), una nota opcional y el botón **Enviar solicitud** en rojo.
- **Decisiones:**
  - El interruptor usa **toda la fila** como objetivo táctil.
  - La nota es opcional: en una tormenta nadie escribe.

### S5 · Solicitar cierre → Esperando respuesta
- **Objetivo:** saber que la solicitud ha llegado y tener un plan B.
- **Qué se ve:** "Solicitud enviada 16:42", el estado *Esperando respuesta*, el nombre del administrador y un botón grande **Llamar**.
- **Decisiones:**
  - **Llamar** es el botón principal de esta pantalla: si la respuesta tarda, el teléfono gana.
  - En el prototipo, la respuesta del administrador se simula con un botón.

### S6 · Pedir material
- **Objetivo:** pedir varias cosas sin escribir.
- **Qué se ve:**
  - Pestañas de categoría (Botiquín · Reactivos · Rescate · Otro).
  - Una lista de artículos con **Contador −/+**.
  - El selector **Normal / Urgente**.
  - Abajo, siempre visible, **Enviar pedido (3 artículos)**.
- **Decisiones:**
  - **El contador está en la propia fila.** Pulsar `+` ya añade el artículo, sin pasos intermedios.
  - El botón de enviar dice **cuántos artículos** llevas: confirma sin abrir un resumen.

### S7 · Turnos
- **Qué se ve:**
  - "Mis próximos turnos": fecha, horario, piscina y estado.
  - Debajo, "Buscan sustituto": turnos de compañeros con un botón **Lo cojo**.
- **Decisiones:**
  - Cada turno es una fila grande. Al tocarla se abre la hoja **Pedir cambio**.
  - Un turno con cambio pendiente lleva la etiqueta *Cambio pendiente*.

### S8 · Solicitudes
- **Qué se ve:** "Abiertas" arriba e "Historial" debajo. Cada fila lleva icono del tipo, resumen, hora y estado.
- **Decisión:** es la misma información que el final de Hoy, pero completa. Hoy solo enseña las abiertas.

---

## Administrador

### A1 · Panel (móvil)
- **Objetivo:** ver lo urgente y resolverlo sin salir de la pantalla.
- **Qué se ve:**
  1. **Urgente**: la tarjeta roja del cierre pendiente, con **Aprobar** y **Rechazar** en la propia tarjeta.
  2. **Piscinas**: una tarjeta por piscina con *Abierta / Cerrada*, cuántos han fichado (por ejemplo, 2/2 ✓ o 1/2 ⚠) y las solicitudes pendientes.
  3. **Otras solicitudes**: material y cambios de turno.
- **Decisiones:**
  - Se puede aprobar **desde la tarjeta**: 2 toques desde la notificación (D13 y user-flows, flujo 2).
  - "1/2 ⚠" en una piscina indica que a alguien le toca y no ha fichado. Es la alerta que hoy no existe.

---

## Sobre el prototipo

- Es **HTML + CSS + un poco de JavaScript**, en un solo archivo y sin instalar nada. Se abre con doble clic.
- Los datos son inventados y no se guarda nada.
- Un selector arriba cambia entre **Socorrista** y **Administrador**, para enseñar ambos lados en una prueba o en el portfolio.
- Sirve para **probarlo con compañeros** ("intenta fichar", "pide guantes") antes de escribir la app de verdad. Ver D16.
