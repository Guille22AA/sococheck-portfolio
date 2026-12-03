# Design system

**v0**, pensado para el prototipo. Se ajustará con lo que salga de las pruebas con compañeros.

## Principios

El contexto de uso manda (ver `problem-statement.md`):

1. **Legible a pleno sol.** Contraste muy alto, letra grande y tema claro.
2. **Se toca con los dedos mojados.** Objetivos táctiles enormes y bien separados.
3. **Se entiende de un vistazo.** Cada pantalla tiene una acción principal y el estado se ve antes de leer.
4. **Nunca solo color.** Todo estado lleva icono + texto, además del color (daltonismo y reflejos).
5. **Calma, salvo en lo urgente.** La interfaz es sobria para que el rojo signifique algo cuando aparece.

---

## Color

### Base

| Token | Valor | Uso | Contraste |
|---|---|---|---|
| `ink` | `#0B1220` | Texto principal e iconos | 18,7:1 sobre blanco |
| `ink-soft` | `#475467` | Texto secundario (horas, etiquetas) | 7,7:1 sobre blanco |
| `surface` | `#FFFFFF` | Tarjetas | — |
| `background` | `#F4F6F8` | Fondo de la app | `ink` 17,3:1 |
| `border` | `#D0D5DD` | Bordes de tarjetas y campos | — |

### Marca y estados

| Token | Valor | Uso | Contraste |
|---|---|---|---|
| `brand` (amarillo socorrista) | `#FFD400` | **Solo la acción principal** (Fichar) | `ink` encima: 13,1:1 |
| `primary` (azul piscina) | `#0B4F8A` | Acciones secundarias, enlaces y navegación activa | blanco encima: 8,4:1 |
| `success` | `#0F7B3F` + fondo `#DCFAE6` | En turno, aprobado, recibido | 5,3:1 |
| `warning` | `#8A4B00` + fondo `#FEF0C7` | Pendiente, sin conexión | 6,8:1 |
| `danger` | `#B42318` + fondo `#FEE4E2` | Cierre, urgente, rechazado | 6,6:1 |

**Regla de contraste:** el texto normal debe tener **≥ 7:1** (WCAG AAA). Las etiquetas grandes en negrita de botones y estados, **≥ 4,5:1**.

### Por qué así

- **Tema claro por defecto**: al sol, el texto oscuro sobre fondo claro se lee mejor, y una pantalla oscura refleja más el entorno.
- **El amarillo y el rojo son los colores del socorrismo.** Pero el rojo ya significa *peligro*, así que la marca usa el **amarillo**, y solo en el botón de fichar. Es el objetivo número 1 del proyecto y es imposible no verlo.
- **El azul es lo neutro y "de piscina"**: todo lo que no es ni la acción principal ni un estado.

---

## Tipografía

**[Atkinson Hyperlegible](https://fonts.google.com/specimen/Atkinson+Hyperlegible)**, gratuita y de Google Fonts. La diseñó el Braille Institute para personas con baja visión: diferencia claramente caracteres que se confunden (`1 l I`, `0 O`, `rn m`). A pleno sol, con reflejos, todos tenemos "baja visión" un rato.

| Token | Tamaño / interlineado | Peso | Uso |
|---|---|---|---|
| `display` | 32 / 38 | 700 | Hora en curso o estado principal ("En turno") |
| `title` | 24 / 30 | 700 | Título de pantalla |
| `heading` | 20 / 26 | 700 | Títulos de tarjeta y etiquetas de botón |
| `body` | 18 / 26 | 400 | Texto general (**mínimo de la app**) |
| `small` | 16 / 22 | 400 | Metadatos (hora, autor). Nunca más pequeño |

- Los números usan cifras de ancho fijo (`tabular-nums`) para que las horas no "bailen".
- Mensajes cortos: verbo + objeto ("Fichar entrada", "Pedir material"). Nada de "Haga clic aquí para…".

---

## Espaciado y tamaños

- Escala de **4 px**: 4 · 8 · 12 · 16 · 24 · 32 · 48.
- Margen lateral de pantalla: **16 px**. Separación mínima entre objetivos táctiles: **12 px**.
- **Objetivos táctiles:**
  - Mínimo **56 px** de alto. Las guías dicen 44–48, pero aquí hay dedos mojados.
  - Acciones de pantalla: **72 px**.
  - Acción principal (Fichar): **112 px**, a todo el ancho.
- Radio de esquinas: 12 px en tarjetas y botones, y redondo completo en chips y estados.

---

## Iconos

**[Lucide](https://lucide.dev)** (libre y con versión para React). Trazo de 2 px y tamaño de 24 px (32 px en las tarjetas de acción). **Siempre van acompañados de texto.**

| Concepto | Icono |
|---|---|
| Fichar | `clock` |
| Turnos | `calendar-days` |
| Solicitudes | `inbox` |
| Cierre por tormenta | `cloud-lightning` |
| Contaminación del agua | `droplets` |
| Avería | `wrench` |
| Material | `package` |
| Llamar | `phone` |
| Sin conexión | `wifi-off` |

---

## Componentes

| Componente | Descripción | Reglas |
|---|---|---|
| **BotónFichar** | Botón enorme y amarillo, con 3 estados: *Fichar entrada* → *En turno (desde…)* → *Fichar salida* | Uno por pantalla, solo en Hoy. Al pulsarlo, vibra y muestra un mensaje de confirmación |
| **Botón** | `primario` (azul relleno) · `secundario` (borde) · `peligro` (rojo) | 56 px de alto como mínimo. Texto, y opcionalmente icono |
| **TarjetaAcción** | Cuadrado grande con icono de 32 px y etiqueta | 2 por fila, 72 px de alto como mínimo |
| **Tarjeta** | Contenedor blanco con borde | Un tema por tarjeta |
| **BannerAviso** | Franja a todo el ancho bajo la cabecera ("CERRADO POR TORMENTA") | Siempre visible mientras está activo. No se puede descartar |
| **EtiquetaEstado** | Pastilla con icono + texto: Pendiente · Aprobado · Rechazado · Enviado · Recibido · Sin conexión | Usa los colores de estado |
| **Chip** | Opción seleccionable (artículos de material) | 48 px de alto como mínimo. Si está seleccionado, lleva relleno y ✓ |
| **Contador** | − / valor / + | Botones de 56 × 56 px |
| **SelectorSegmentado** | 2–3 opciones excluyentes (Normal / Urgente) | Toda la fila es pulsable |
| **Interruptor** | Sí/no ("Agua desalojada") | Toda la fila es pulsable, no solo el interruptor |
| **BarraNavegación** | 3 pestañas inferiores con icono + texto | La pestaña activa va en azul `primary` con indicador. 64 px de alto |
| **Aviso (toast)** | Confirmación breve abajo ("Entrada fichada 10:58 ✓") | 3 s. Nunca tapa la barra de navegación |

---

## Movimiento y respuesta

- **Vibración corta** al fichar y al enviar una solicitud (`navigator.vibrate`, si el móvil lo permite). Confirma la acción sin tener que mirar.
- Animaciones de **150–200 ms** como máximo, solo para cambios de estado. Si el usuario lo pide, se respeta `prefers-reduced-motion`.

## Pendiente de probar al sol

- Revisar el prototipo **en una piscina real, a mediodía**, con el brillo automático activado.
- Comprobar si el `ink-soft` aguanta o hay que oscurecerlo.
