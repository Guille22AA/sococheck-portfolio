# Problem statement

> Nombre de trabajo del proyecto: **Vigía** (provisional).
> **v2 (2026-12-02):** cambio de enfoque. La app pasa de ser un cuaderno personal del socorrista a ser una **herramienta que conecta al equipo de cada piscina con la empresa que la gestiona**. Ver D8 en `decisions.md`.

## El problema en una frase

Las empresas que gestionan piscinas municipales y comunitarias coordinan a sus socorristas, repartidos en muchas instalaciones, con WhatsApp, llamadas y herramientas web que **nadie usa**. Por eso **no hay registro fiable de la jornada**, los turnos se cambian sin dejar constancia y las peticiones urgentes (cerrar por tormenta, reponer el botiquín) se pierden entre mensajes.

## Punto de partida real

En la empresa del autor se implantó una web para fichar y **nadie ficha**. Esto no es un problema de los socorristas: la herramienta no encaja en su contexto. Es el dato más valioso del proyecto, y la primera tarea de la investigación es entender **por qué** falló.

## Quién lo sufre

| Usuario | Qué necesita | Qué le pasa hoy |
|---|---|---|
| **Socorrista** | Fichar, saber sus turnos y pedir cosas sin perder tiempo de vigilancia | La web de fichaje es incómoda y la olvida. Los cambios de turno y las peticiones van por WhatsApp y no sabe si alguien los ha leído |
| **Administrador/a** (jefes y encargados de la empresa) | Saber quién está trabajando en cada piscina y responder rápido a lo urgente | No tiene registro de jornada fiable, persigue a la gente por teléfono y se entera tarde de las incidencias |

## El contexto de uso (lo que condiciona el diseño)

**Socorrista:**
- **De pie y al sol**, a veces **con las manos mojadas**: botones grandes y alto contraste.
- **Atención dividida**: su trabajo es mirar el agua, no el móvil.
- **Mala cobertura** en muchas instalaciones: tiene que poder fichar sin conexión.

**Administrador:**
- **Fuera de la oficina** buena parte del tiempo, yendo de piscina en piscina.
- Lleva **varias piscinas a la vez**.
- Algunas peticiones (por ejemplo, un cierre por tormenta) necesitan **respuesta en minutos**.

## Tareas que cubre el MVP

1. **Fichar** entrada y salida (registro de jornada).
2. **Turnos**: ver el cuadrante y **solicitar cambios** entre compañeros.
3. **Solicitar el cierre** de la piscina (tormenta, contaminación del agua…), con aprobación de la empresa.
4. **Solicitar material** (botiquín, reactivos, material de rescate…).
5. **Administración**: dar de alta piscinas y socorristas, ver el estado de cada piscina en tiempo real y responder a las solicitudes.

## Fuera del MVP (por ahora)

- **Controles de agua (pH, cloro…)**: el socorrista cree que la ley obliga a llevarlos en papel. Queda **pendiente de verificar** y fuera del MVP. Ver D10 en `decisions.md`.
- **Registro de incidencias y primeros auxilios**: se valorará tras las entrevistas.
- Taquilla, abonos y mantenimiento de la instalación.

## Hipótesis a validar en las entrevistas

- **H1.** La web actual de fichaje falla por **fricción** (demasiados pasos, login, no está en el móvil) y por **olvido** (nada te recuerda fichar), no por rechazo al fichaje en sí.
- **H2.** Si fichar cuesta **1 toque** y la app te lo recuerda al empezar el turno, la gente ficha.
- **H3.** Los cambios de turno se negocian por WhatsApp y **no queda constancia** de quién los aceptó ni de si la empresa se enteró.
- **H4.** Ante una tormenta, hoy **no está claro quién decide** el cierre, y la respuesta de la empresa llega tarde.
- **H5.** Las peticiones de material se pierden o se repiten porque **no se ve su estado**.
- **H6.** Lo que más quiere el administrador es una **vista de todas sus piscinas de un vistazo**: quién está, qué está pendiente y qué es urgente.

## Restricciones legales a tener en cuenta (a verificar)

- **Registro de jornada**: es obligatorio en España (art. 34.9 del Estatuto de los Trabajadores, desde 2019). Los registros deben conservarse **4 años** y estar a disposición del trabajador y de la Inspección de Trabajo.
- **Protección de datos (RGPD)**: el DNI y, si se usa, la **ubicación** al fichar son datos personales. Hay que guardar lo mínimo y explicarlo.
- **Calidad del agua**: Real Decreto 742/2013 y normativa autonómica. Hay que confirmar si exige papel o si admite un registro electrónico.

## Cómo sabremos que funciona

- Fichar cuesta **1 toque** desde la pantalla de inicio y funciona **sin cobertura**.
- El **porcentaje de turnos fichados** sube claramente respecto a la web actual. Es la métrica principal.
- Una solicitud de cierre llega al administrador **en segundos** y se aprueba o rechaza en **2 toques**.
- Cada cambio de turno y cada petición de material tiene un **estado visible** para todas las partes.
