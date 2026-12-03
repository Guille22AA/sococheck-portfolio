# User flows

**v2:** flujos del nuevo enfoque (socorrista ↔ empresa).

Regla de diseño: **2 toques como máximo para llegar a la acción**, sin contar la introducción de datos. Los flujos del socorrista empiezan en la pantalla **Hoy** (ver `information-architecture.md`).

Notación: `[Pantalla]` · `(toque)` · `{decisión}` · `→ resultado` · `🔔 notificación`

---

## Flujo 1: Fichar entrada y salida

**Quién:** socorrista · **Frecuencia:** 2 veces por turno · **Por qué es el flujo principal:** la web actual falla justo aquí.

```
🔔 5 min antes de empezar el turno: "Tu turno en <Piscina> empieza a las 11:00"
[Hoy]  ← el botón principal, enorme, es "FICHAR ENTRADA"
  (1) Toca "Fichar entrada"
→ Queda registrada la hora (y la ubicación, si se aprueba D12)
→ El botón cambia a "En turno desde 10:58" y aparece "Fichar salida"
   {¿Hay conexión?}
     no → se guarda en el móvil con la etiqueta "pendiente de enviar" y se envía al volver la cobertura

🔔 Al acabar la hora del turno: "¿Fichas la salida?"
  (1) Toca "Fichar salida" (en la notificación o en Hoy)
→ Resumen: "Hoy: 8 h 02 min"
```

**Decisiones de diseño**
- **1 toque, sin login cada vez**: la sesión se queda abierta en el móvil. Si fichar cuesta más, la gente deja de fichar (hipótesis H1).
- **Recordatorio a la hora del turno**: ataca el olvido, la otra causa probable de que nadie fiche.
- **Fichaje sin conexión**: se guarda en el móvil y se envía después, marcado como "sin conexión" para que el administrador lo sepa.
- **El botón cambia de estado** (entrada → en turno → salida): de un vistazo se sabe si ya has fichado.

**Casos límite**
- **Se olvidó de fichar** → en "Mis fichajes" toca "Corregir fichaje": indica la hora y el motivo, y se envía al administrador para aprobar. Nunca se edita sin dejar rastro, porque es un registro legal.
- **Ficha fuera de su turno** → se permite, pero queda marcado para revisión.

---

## Flujo 2: Solicitar el cierre de la piscina

**Quién:** el socorrista lo pide y el administrador lo aprueba · **Frecuencia:** rara pero crítica · **Contexto:** urgencia y posible peligro.

**Principio de seguridad:** la app **nunca retrasa una acción de seguridad**. Desalojar el agua es decisión inmediata del socorrista. Lo que se solicita es **cerrar la instalación**.

```
[Hoy]
  (1) Toca "Solicitar cierre"
[Motivo]  ← iconos grandes: Tormenta · Contaminación del agua (heces, vómito) · Avería · Otro
  (2) Toca el motivo
[Confirmar]
  ⚠ Aviso fijo: "Si hay peligro, desaloja el agua YA. No esperes la respuesta."
  Interruptor: "Agua desalojada" (si está activado, se guarda la hora)
  Nota y foto opcionales
  Toca "Enviar"
→ Estado: "Esperando respuesta…" + botón "Llamar a <administrador>"

🔔 Administrador: "⛈ <Piscina> solicita cierre por tormenta"
  (1) Abre la notificación
[Solicitud]  ← motivo, hora, quién la envía, si el agua está desalojada, foto
  (2) "Aprobar cierre" o "Rechazar"  (comentario opcional, y hasta cuándo si se aprueba)

🔔 Socorrista: "Cierre aprobado hasta las 18:00"
→ Aparece el banner "CERRADO POR TORMENTA" en Hoy para todo el equipo de esa piscina
```

**Decisiones de diseño**
- **Desalojar el agua no se aprueba, cerrar la instalación sí.** La app separa ambas cosas para no dar a entender que hay que esperar.
- **Siempre hay un botón de llamar** junto a "Esperando respuesta": si la respuesta tarda, el teléfono gana.
- **Escalado** si nadie responde en X minutos (por ejemplo, 10): se avisa al siguiente administrador. *Pendiente de las entrevistas.*
- **El administrador responde en 2 toques** desde la notificación.

---

## Flujo 3: Solicitar material

**Quién:** el socorrista lo pide y el administrador lo gestiona · **Frecuencia:** semanal · **Contexto:** sin prisa, normalmente.

```
[Hoy] o [Solicitudes]
  (1) Toca "Pedir material"
[Catálogo]  ← por categorías con iconos: Botiquín · Reactivos (pH/cloro) · Rescate · Limpieza · Otro
  Toca los artículos (chips) y ajusta la cantidad con − / +
  Urgencia: Normal / Urgente
  (2) Toca "Enviar pedido"
→ Estado visible: Pendiente → Aprobado → Enviado → Recibido

🔔 Administrador: "<Piscina> pide: 2× guantes, 1× tiras pH (urgente)"
  Aprueba, rechaza o marca "Enviado"

[Socorrista]  Cuando llega el material, toca "Recibido" → se cierra el pedido
```

**Decisiones de diseño**
- **Catálogo en lugar de texto libre**: es más rápido de pedir y evita que el administrador tenga que interpretar el mensaje.
- **Cuatro estados visibles** (pendiente, aprobado, enviado, recibido): ataca la hipótesis H5, porque se acabó el "¿te llegó lo que pedí?".
- **Lo confirma quien lo recibe**: así se cierra el círculo y el administrador sabe que el material llegó.

---

## Flujo 4: Cambiar un turno

**Quién:** pide un socorrista, acepta un compañero y el administrador valida (o solo se entera) · **Frecuencia:** semanal.

```
[Turnos]  ← "Mis próximos turnos"
  (1) Toca el turno
  (2) Toca "Pedir cambio"
[Pedir cambio]
  Elige: "Lo cedo a cualquiera de mi piscina" o "Cambio con <compañero>"
  Toca "Enviar"
→ Turno marcado como "Cambio pendiente"

🔔 Compañeros: "Ana busca sustituto el sáb. 14, 11:00–19:00"
  Uno toca "Lo cojo"

🔔 Administrador: "Cambio de turno: Ana → Luis, sáb. 14"
  {¿La empresa tiene que aprobarlo?}  ← pendiente de las entrevistas
     sí → Aprobar / Rechazar
     no → solo se le notifica
→ El cuadrante se actualiza y queda el historial: quién pidió, quién aceptó y quién aprobó
```

**Decisiones de diseño**
- **Sustituye al WhatsApp** en lugar de convivir con él: la notificación llega a los compañeros de esa piscina, no a un grupo genérico.
- **Queda constancia** de cada paso (hipótesis H3).
