# Decision log

Registro breve de decisiones importantes. Formato: **qué** · **por qué** · **alternativa descartada**.

Estados: ✅ tomada · 🟡 propuesta, pendiente de validar · 🔁 sustituida · ⏸ aplazada

> Las decisiones sustituidas no se borran: enseñan cómo evolucionó el proyecto, y eso forma parte del caso de estudio.

---

## v2: Conexión socorrista ↔ empresa

### D8 · Cambio de enfoque: de cuaderno personal a herramienta de equipo ✅
*2026-12-02*
- **Qué:** la app conecta a los socorristas de cada piscina con los administradores de la empresa. El MVP cubre fichar, gestionar turnos, solicitar cierres (con aprobación) y pedir material.
- **Por qué:** en la empresa real se implantó una web de fichaje que nadie usa. Es un problema real, con un usuario que paga (la empresa) y una métrica clara: el porcentaje de turnos fichados. Tiene más valor que un cuaderno personal y es un caso de estudio más potente.
- **Descartado:** mantener la v1 (registro personal de agua, incidencias y checklist).

### D9 · Backend con Supabase (sustituye a D5) ✅
*2026-12-02 · confirmada*
- **Qué:** React + Vite + Tailwind en el cliente, y **Supabase** (base de datos Postgres, autenticación, tiempo real y Edge Functions) como backend. La PWA guarda en el móvil lo que haga falta para funcionar sin conexión.
- **Por qué:** con varios usuarios, aprobaciones y notificaciones, localStorage ya no sirve. Supabase usa **SQL relacional**, que encaja con empresa → piscinas → socorristas → turnos. Sus **políticas por fila (RLS)** impiden que un socorrista vea datos de otra piscina. Tiene un plan gratuito y su cliente JavaScript es sencillo.
- **Descartado:** Firebase (base de datos de documentos, peor para relaciones y consultas de informes), un backend propio en Node (más código que mantener) y seguir solo con localStorage (no permite multiusuario).
- **Riesgo:** las **notificaciones push en iPhone** solo funcionan si la PWA está instalada en la pantalla de inicio (iOS 16.4 o posterior). Hay que diseñar el paso de "Instalar app" y tener un plan B (el botón de llamar).

### D10 · Controles de agua fuera del MVP 🔁
*2026-12-02* · **Recuperada en D46** (2026-12-05): la encuesta pide quitar el papel. Sigue pendiente confirmar si el digital vale ante Sanidad.
- **Qué:** el registro de pH, cloro, agua depurada, etc. no entra en el MVP.
- **Por qué:** el socorrista entiende que la normativa obliga a llevarlo en papel. Si es así, digitalizarlo duplica el trabajo en lugar de ahorrarlo.
- **Pendiente:** verificarlo. El RD 742/2013 exige llevar un registro de los controles, pero no está claro si debe ser en papel o si admite uno electrónico. Puede depender de la comunidad autónoma. Preguntarlo en las entrevistas (pregunta 9 del administrador).
- **Descartado:** digitalizarlo de todas formas.

### D11 · Acceso con DNI + PIN, con alta hecha por el administrador 🟡
*2026-12-02*
- **Qué:** el administrador da de alta al socorrista con su DNI y lo asigna a una o varias piscinas. En el primer acceso el socorrista crea un **PIN de 6 dígitos** y la sesión queda abierta en su móvil.
- **Por qué:** el DNI ya lo tiene la empresa, así que no hay que pedir correos. El PIN es rápido de teclear. Con la sesión abierta, fichar no requiere volver a identificarse (es la causa probable del fracaso de la web actual).
- **Ojo:** el DNI **no es un secreto**, así que no puede ser la contraseña. Por eso hace falta el PIN.
- **Descartado:** correo y contraseña (más fricción, y muchos no miran el correo) y SMS con código (cuesta dinero por mensaje).

### D12 · Ubicación al fichar: solo en el momento del fichaje y opcional por empresa ⏸
*2026-12-02*
- **Qué:** si la empresa lo activa, al fichar se guarda la ubicación de ese instante y se comprueba que está cerca de la piscina. No hay seguimiento continuo.
- **Por qué:** da credibilidad al registro sin vigilar a la plantilla. Es un dato personal (RGPD), así que debe informarse y limitarse al mínimo.
- **Descartado:** seguimiento de ubicación durante el turno (desproporcionado) y no usar ubicación nunca. Dejamos la decisión a cada empresa.
- **Aplazado (2026-12-04):** no se hace. Se ve un poco abusivo para el socorrista y la hora del servidor ya da credibilidad al fichaje. Se puede recuperar si una empresa lo pide.

### D13 · Desalojar el agua no se aprueba; cerrar la instalación sí ✅
*2026-12-02*
- **Qué:** la solicitud de cierre recuerda que hay que desalojar el agua de inmediato si hay peligro. La aprobación solo afecta al cierre de la instalación. Junto al estado "esperando respuesta" siempre hay un botón para llamar.
- **Por qué:** una app nunca debe retrasar una acción de seguridad. Si el flujo diera a entender "espera a que te aprueben", sería peligroso.
- **Descartado:** un único botón de "solicitar cierre" sin esa distinción.

### D14 · Fichaje con 1 toque, recordatorio y modo sin conexión ✅
*2026-12-02*
- **Qué:** "Fichar" es el botón principal de Hoy. Hay notificaciones al empezar y al acabar el turno. Sin cobertura, el fichaje se guarda en el móvil y se envía después, marcado como "sin conexión". Las correcciones se piden al administrador y nunca se editan sin dejar rastro.
- **Por qué:** ataca la fricción y el olvido, las dos causas probables (H1, H2) de que nadie fiche en la web actual. Además, el registro de jornada es un documento legal.
- **Descartado:** fichar desde una sección secundaria, o permitir editar fichajes libremente.

### D15 · Encuesta anónima antes de las entrevistas ✅
*2026-12-02*
- **Qué:** un Google Form anónimo para compañeros socorristas (ver `survey.md`), generado con un script para que quede versionado en el repo.
- **Por qué:** la encuesta da **cantidades** (cuántos no fichan y por qué), las entrevistas dan el **porqué**. Además, la última pregunta sirve para reclutar entrevistados. El anonimato es imprescindible para que la gente admita que no ficha.
- **Descartado:** solo entrevistas (pocas voces, sin datos que cuantificar) y una encuesta con nombre (respuestas maquilladas).

### D16 · Prototipo navegable en HTML antes de escribir la app en React ✅
*2026-12-02*
- **Qué:** *(retirado en D21)* un prototipo de un solo archivo (`prototype/index.html`), con datos inventados, que enseña los flujos del socorrista y el panel del administrador.
- **Por qué:** es barato de cambiar, se abre sin instalar nada y se puede **probar con compañeros** (incluso durante las entrevistas) antes de comprometerse con React y Supabase. Además deja en el portfolio un paso intermedio del proceso.
- **Descartado:** Figma (más tiempo para aprenderlo, y el prototipo no se puede abrir en el móvil sin cuenta) y empezar directamente en React (cada cambio de diseño cuesta más y se mezcla con decisiones técnicas).

### D17 · Tema claro, amarillo solo para fichar y tipografía Atkinson Hyperlegible ✅
*2026-12-02*
- **Qué:** fondo claro con texto casi negro (contraste ≥ 7:1). El amarillo socorrista (`#FFD400`) se reserva para el botón de fichar y el rojo solo significa peligro. La tipografía es Atkinson Hyperlegible, con 18 px como mínimo. Detalle en `design-system.md`.
- **Por qué:** al sol se lee mejor un tema claro con mucho contraste. Un solo color de marca, y en un solo sitio, hace que la acción principal sea imposible de no ver. La tipografía está diseñada para baja visión, y los reflejos producen una "baja visión" temporal.
- **Descartado:** tema oscuro (refleja más y cuesta más leerlo al sol), rojo como color de marca (chocaría con su significado de peligro) e Inter o la fuente del sistema (confunden más `1 l I` y `0 O`).

---

## v3: Base real de la app

### D18 · Producto neutro, sin marca de ninguna empresa ✅
*2026-12-03*
- **Qué:** la app no lleva logos, nombres ni colores de la empresa donde trabaja el autor. Se presenta como un producto neutro ("Vigía").
- **Por qué:** usar la marca de una empresa sin su permiso puede infringir sus derechos de marca. Además, así se le puede ofrecer como producto propio y personalizarlo después (logo y colores de cada cliente, lo que se suele llamar *marca blanca*).
- **Descartado:** diseñar con la marca de la empresa desde el principio.

### D19 · Acceso común con DNI + contraseña; el rol lo decide la base de datos (modifica D11) ✅
*2026-12-03*
- **Qué:** una sola pantalla de acceso (iniciar sesión / crear cuenta) para todos. Se entra con **DNI o NIE + contraseña** (mínimo 8 caracteres). Toda cuenta nueva es **socorrista**. El rol **admin** se asigna desde la base de datos y nunca desde la app.
- **Cómo:** Supabase Auth exige un correo, así que el DNI se convierte en un correo interno que nunca recibe nada (`12345678z@dni.vigia.local`), con la confirmación por correo desactivada. Un trigger crea el perfil (DNI, nombre, rol). El DNI **se saca del correo de acceso**, no de lo que manda el formulario, para que nadie pueda registrarse con el DNI de otra persona (lo detectó la revisión de código). Las políticas RLS impiden que un usuario cambie su propio rol. El DNI se valida (letra de control incluida) en la app **y** en la base de datos.
- **Por qué:** si el rol se eligiera al registrarse, cualquiera podría hacerse administrador. Contraseña en lugar de PIN porque es lo estándar en Supabase Auth y lo que pidió el autor. La sesión sigue abierta en el móvil, así que fichar sigue siendo cosa de 1 toque.
- **Descartado:** PIN de 6 dígitos (D11) y elegir el rol en el registro.
- **Pendiente:** más adelante, que sea el administrador quien dé de alta o invite a sus socorristas (D11 original), y vincular perfiles a empresas y piscinas.

### D20 · Dos interfaces: socorrista para móvil, jefe para ordenador ✅
*2026-12-03*
- **Qué:** después del acceso, la app abre una interfaz u otra según el rol. La del socorrista está pensada para el móvil (una columna, botones grandes) y la del jefe para el monitor (menú lateral, tablas y paneles).
- **Por qué:** sus tareas y su contexto no se parecen. El socorrista está de pie junto al agua y el jefe gestiona varias piscinas desde la oficina. Esto concreta la arquitectura de `information-architecture.md`, que proponía para el admin un panel responsive.
- **Descartado:** una sola interfaz responsive para los dos.

### D21 · Retirar el prototipo HTML y empezar por la base de datos ✅
*2026-12-03*
- **Qué:** se borra `prototype/` (queda en el historial de git, commit `6f8d5d9`) y se empieza la app real con la base de datos y el acceso.
- **Por qué:** el autor prefiere construir sobre la base real. El prototipo ya cumplió su función de concretar flujos y estilo, y lo aprendido sigue en `screens.md` y `design-system.md`.
- **Descartado:** mantener el prototipo en paralelo a la app.

### D22 · Sin registro libre: el jefe da de alta y se activa por correo (sustituye la parte de registro de D19) 🔁
*Sustituida por D23 y D24:* la empresa no tiene los correos de la plantilla, así que la invitación por correo no sirve. Se mantienen el "sin registro libre", la recuperación por correo y la seguridad de los enlaces.
*2026-12-03*
- **Qué:** desaparece "Crear cuenta".
  - El **administrador da de alta** a cada socorrista con su DNI, su nombre y su **correo personal**.
  - El socorrista recibe un **enlace de activación** y elige su contraseña.
  - Se sigue entrando con **DNI + contraseña**.
  - **"He olvidado mi contraseña"** manda un enlace al correo personal.
- **Por qué:** con un registro libre nunca se sabe quién hay detrás: cualquiera podía registrarse con el DNI de un compañero. Ahora la identidad la garantiza la empresa (que ya la comprobó al contratar) y el acceso al correo personal. También responde a la duda legal: el DNI es un dato personal que la empresa ya trata por el contrato y el registro de jornada, no se usa como contraseña y no se muestra a otros trabajadores.
- **Cómo:**
  - **Funciones del servidor** (Supabase Edge Functions): `alta-socorrista`, solo para admins, y `recuperar-contrasena`, que responde siempre lo mismo para no revelar qué DNIs existen y manda como mucho un correo cada 2 minutos por DNI. Usan la clave secreta, que nunca llega al navegador.
  - **Enlaces:** son de un solo uso y caducan.
  - **Correos:** se envían con Resend. Si no hay servicio de correo configurado, el alta devuelve el enlace para que el jefe lo envíe a mano.
  - **Correo de la cuenta:** sigue siendo el interno basado en el DNI. El correo personal se guarda en el perfil.
  - **Primer administrador:** se crea a mano desde Supabase.
- **Descartado:**
  - **Registro libre con correo:** no impide usar el DNI de otro.
  - **Usar el correo personal como correo de la cuenta:** entrar con DNI exigiría buscar el correo a partir del DNI desde el navegador, y eso permitiría averiguar el correo de cualquiera.
  - **Verificar el documento de identidad con fotos:** desproporcionado para este caso.
- **Pendiente legal antes de usarlo con datos reales:**
  - Contrato de encargado del tratamiento con la empresa (art. 28 del RGPD).
  - Información a los trabajadores.
  - Revisión por un profesional.
  - Mientras tanto, solo DNIs de prueba.

### D23 · Cada socorrista activa su cuenta con DNI + nº de la Seguridad Social ✅
*2026-12-03*
- **Qué:** el socorrista abre un enlace general (`/?activar`) y escribe su **DNI** y su **NUSS**. Si coinciden con la plantilla que importó la empresa, elige su contraseña y deja su **correo personal**, que solo sirve para recuperar la contraseña. Está dentro en un minuto, sin salir de la app.
- **Por qué el NUSS:** la empresa lo tiene seguro (lo necesita para dar de alta en la Seguridad Social) y viene en cada nómina. Un compañero no lo sabe. El teléfono no serviría porque se ve en cualquier grupo de WhatsApp, y la fecha de nacimiento la saben amigos y compañeros.
- **Por qué no confirmar antes el correo:** en el móvil, cada salto a otra app hace que se pierda gente. La identidad ya la demuestra el NUSS, y el correo solo hace falta para recuperar la contraseña.
- **Seguridad y datos:**
  - **No se guarda el NUSS**, solo su huella: HMAC-SHA256 con una clave secreta del servidor (`NUSS_SECRETO`).
  - **La huella está en una tabla (`activaciones`)** que nadie puede leer desde la app, y se **borra al activar la cuenta**.
  - **5 intentos fallidos** bloquean la activación de ese DNI hasta que el jefe la desbloquee.
  - **El mensaje de error es siempre el mismo**, para no revelar qué DNIs existen.
- **Descartado:**
  - **Invitación por correo (D22):** la empresa no tiene los correos.
  - **Últimos dígitos del teléfono o fecha de nacimiento:** fáciles de conocer.
  - **SMS con código:** cuesta dinero por mensaje.
  - **Que el jefe apruebe cada activación:** demasiado trabajo con cientos de personas.
- **Pendiente legal:** usar el NUSS para verificar la identidad es un uso nuevo de ese dato. Hay que mencionarlo en la información a los trabajadores.

### D24 · La plantilla se importa desde Excel; nadie se borra, se da de baja ✅
*2026-12-03*
- **Qué:** el jefe sube un Excel o CSV (nombre, DNI, NUSS, teléfono). La app reconoce las columnas y enseña una **vista previa editable** que marca errores y avisos: DNI o NUSS mal, repetidos, falta de NUSS o de teléfono. Importa por tandas con una barra de progreso, y las filas que fallan quedan para corregirlas y reintentarlas. Después, todo sigue **editable** desde la tabla de la plantilla. Cada persona tiene un estado: **pendiente** (importada, sin activar), **activo** o **de baja**.
- **Por qué:** con cientos o miles de socorristas, dar de alta uno a uno no lo acepta ninguna empresa. No sabemos cómo es su Excel (si tiene a todos los de siempre o solo a los de esta temporada), así que la vista previa permite filtrar y corregir antes de importar. Al importar la temporada siguiente, quien estaba de baja y vuelve a aparecer se **reactiva** solo.
- **Nunca se borra a nadie:** el registro de jornada se conserva **4 años**. Dar de baja bloquea el acceso, pero mantiene los datos.
- **Técnica:**
  - **Lectura del archivo:** `read-excel-file` para `.xlsx` y `papaparse` para `.csv`. Descartado el paquete `xlsx` de npm, que está desactualizado y tiene vulnerabilidades conocidas.
  - **Guardado:** una función del servidor guarda las filas de 200 en 200.
- **Descartado:** alta una a una como única vía (se mantiene para casos sueltos) y borrar a quien deja de trabajar.

### D25 · El enlace se reparte por WhatsApp: lista de difusión o botón por persona ✅
*2026-12-03*
- **Qué:** la app da al jefe dos opciones:
  1. **Mensaje y enlace general** para pegar en una **lista de difusión** de WhatsApp. A cada uno le llega por privado y nadie ve a los demás.
  2. **Botón "WhatsApp" en cada fila** de la plantilla, que abre el chat con el mensaje ya escrito (enlace `wa.me`), para los rezagados o los nuevos.
- **Por qué:** la empresa no tiene grupo ni correos, pero sí os escribe por WhatsApp desde un móvil. Ninguna de las dos opciones cuesta dinero ni exige configurar nada.
- **Descartado por ahora:** un WhatsApp automático a cada persona con la **API de WhatsApp Business**. Exige verificar la empresa ante Meta, usar plantillas aprobadas y pagar por mensaje. Es un buen extra de pago para más adelante ("subes el Excel y a cada uno le llega su WhatsApp").

---

### D26 · Ajustes tras la revisión de seguridad ✅
*2026-12-03*
- **Qué:**
  - La comprobación del NUSS al activar se hace en **una sola función de la base de datos** (`comprobar_nuss`). Reserva la fila, compara y cuenta el intento fallido a la vez.
  - Al **reimportar** el Excel, el NUSS de quien ya activó su cuenta se ignora (antes daba error en todas esas filas).
  - Los **administradores** no se pueden editar, dar de baja ni reactivar desde la plantilla ni desde una importación.
  - No se puede borrar desde el panel de Supabase la cuenta de alguien con perfil: siempre se usa la baja.
- **Por qué:**
  - Con la comprobación en varios pasos, muchos intentos enviados a la vez se saltaban el límite de 5.
  - Además, el tiempo de respuesta delataba qué DNI estaban pendientes de activar.
  - Una importación podía devolver el acceso a un jefe dado de baja.
- **Descartado:** comprobarlo en la función del servidor con un bloqueo propio. Es más código y más fácil equivocarse que dejar que lo haga Postgres en una transacción.

### D27 · Los administradores se añaden desde la app y se activan como un socorrista ✅
*2026-12-03*
- **Qué:**
  - En la sección "Administradores", un jefe añade a otro con su DNI y su NUSS. Ese jefe activa su cuenta con el mismo enlace que los socorristas.
  - Mientras no la active, se pueden corregir sus datos o anular la invitación.
  - Una vez activa, solo se le puede dar de baja desde Supabase.
  - Solo el primer administrador se crea a mano. Lo ideal es que lo haga la empresa en su propio proyecto de Supabase.
- **Por qué:**
  - Los jefes no tienen por qué darle sus datos a quien desarrolla la app.
  - Bloquear la baja de admins activos desde la app evita que un jefe deje fuera a otro.
- **Descartado:** crear todos los admins a mano en Supabase. Obliga a que alguien con acceso al proyecto vea sus datos y a tocar SQL cada vez.

### D28 · Fichaje: piscinas asignadas, hora del servidor y registros que no se editan ✅
*2026-12-03*
- **Qué:**
  - El jefe da de alta **piscinas** y **asigna** socorristas a cada una. Una persona puede estar en varias.
  - El socorrista ficha la **entrada** en una de sus piscinas y después la **salida**. Como mucho puede tener una entrada abierta.
  - La hora la pone **el servidor** (`now()`), nunca el móvil. Los fichajes solo se crean con las funciones `fichar_entrada` y `fichar_salida`: desde la app no se pueden editar ni borrar.
  - Las piscinas se **archivan**, no se borran, porque sus fichajes deben conservarse 4 años.
  - El jefe ve quién está en turno ahora, consulta por fechas y piscina, y **exporta a CSV** para Excel o Inspección.
- **Por qué:**
  - El registro de jornada es un documento legal. Si la hora la pusiera el móvil, bastaría con cambiar el reloj para falsearla.
  - Que nadie pueda editar un fichaje es lo que le da valor como prueba, tanto para la empresa como para el trabajador.
  - Asignar piscinas limita dónde puede fichar cada uno y es la base de "1/2 ⚠" en el panel del jefe (S-Panel).
- **Aplazado:**
  - **Fichar sin conexión.** Necesita guardar la hora del móvil y marcarla como "sin conexión", tal como pedía D14. Por ahora, sin cobertura no se puede fichar y la app lo dice.
  - **Correcciones de fichaje con aprobación del jefe.** Se harán como una solicitud nueva, sin tocar el fichaje original.
  - **Turnos planificados y recordatorios.**
  - **Ubicación al fichar (D12).**
- **Excepción:** al dar de **baja** a alguien que está en turno, el sistema cierra su fichaje con la hora de la baja. Si no, quedaría abierto para siempre y nadie podría cerrarlo.
- **Limitación conocida:** las horas y los filtros por día usan la zona horaria del dispositivo. Es correcto en la península y en Canarias, pero un jefe que consulte desde otra zona vería los días desplazados.
- **Descartado:** dejar que el jefe edite los fichajes a mano. Es más rápido, pero no deja rastro y quita valor legal al registro.

### D29 · El socorrista solo ficha, y siempre ve dónde está su piscina ✅
*2026-12-03*
- **Qué:** la pantalla del socorrista se queda, de momento, solo con fichar la entrada y la salida, y únicamente si tiene una piscina asignada. Arriba ve su piscina (nombre y dirección) con un botón **"Cómo llegar"** que abre la ruta en Google Maps. La **dirección de la piscina pasa a ser obligatoria** (`003_direccion_obligatoria.sql`). En la plantilla del jefe aparece la columna **Piscina** ("Sin asignar" si aún no tiene).
- **Por qué:** el socorrista usa el móvil al sol y con prisa: cuanto menos haya en pantalla, antes ficha. "Cómo llegar" le resuelve "¿a dónde tengo que ir hoy?" sin preguntar a nadie. Sin dirección no hay ruta, por eso es obligatoria. El jefe necesita ver de un vistazo a quién le falta piscina.
- **Cómo:** un enlace normal de Google Maps con la dirección como destino (sin clave ni coste). No se carga nada de Google hasta que la persona lo pulsa. "Mis fichajes" se guarda en el código para recuperarlo más adelante.
- **Cambio (mismo día):** al principio había un **mapa incrustado** encima. Se quitó porque ocupaba mucho en el móvil y ponía cookies de Google en cada visita.
- **Descartado (por ahora):** una **foto** del sitio (Street View Static API). Necesita una clave de Google Cloud con facturación activada. Es barato, pero es una cuenta más que tendría que pagar la empresa. Se puede añadir más adelante.

### D30 · Diseño profesional: dos públicos, una misma marca blanca ✅
*2026-12-03*
- **Qué:** nueva identidad visual sin nombre de producto: se quita "Vigía" y la app se presenta como "Fichajes y turnos", con un símbolo propio (aro salvavidas sobre olas, en SVG). La paleta es **azul marino + azul agua**, inspirada en el logo de la empresa cliente pero sin usarlo, y se mantiene el **amarillo solo para fichar**. **Ningún emoji**: todos los iconos son SVG (lucide-react).
  - **Socorrista (móvil, al sol):** cabecera azul marino, tarjeta de la piscina con "Cómo llegar", y un botón amarillo de 128 px abajo, al alcance del pulgar. En turno, una tarjeta verde con el tiempo en grande.
  - **Jefe (ordenador, y móvil de piscina en piscina):** barra lateral azul marino con iconos en el ordenador; en el móvil, una barra superior con botón "Menú" que abre las secciones en un panel. Las tablas se convierten en **tarjetas** en el móvil (clase `.tabla-tarjetas` + `data-etiqueta`).
  - **Acceso:** en el ordenador, dos columnas (mensaje de marca a la izquierda, formulario a la derecha); en el móvil, una franja de marca con olas y el formulario en tarjeta.
- **Por qué:** la app se vende a empresas distintas, así que no debe llevar el nombre ni el logo de ninguna. Los emojis se ven distintos en cada móvil y restan seriedad; los SVG son nítidos y coherentes. El azul conecta con el agua y con el cliente actual sin copiarlo.
- **Descartado:** usar el logo de la empresa (rompe la marca blanca) y un modo oscuro para el socorrista (al sol se lee peor que fondo claro con texto oscuro).

### D31 · Nombre: SocoCheck ✅
*2026-12-03*
- **Qué:** el producto se llama **SocoCheck** en el portfolio, en GitHub y en la pantalla de acceso. A cada empresa cliente se le mostrará su propio nombre (marca blanca).
- **Por qué:** "soco" es como se llaman entre ellos los socorristas, y "check" ya es una palabra de uso diario en español que suena a acción rápida, que es lo que hace la app.
- **Descartado:** Vigía (no gustaba), y nombres como Corchera, Relevo o Boya.

### D32 · Lado del jefe cerrado (provisional): Panel de inicio y Turnos planificados ✅
*2026-12-04*
- **Qué:** el jefe entra en un **Panel** que responde "¿está todo bien hoy?": cifras pulsables (en turno ahora, turnos de hoy, sin fichar, pendientes de activar, sin piscina) y los **turnos de hoy cruzados con los fichajes** (En turno, Fichó, Aún no empieza, No ha fichado, No fichó). Nueva sección **Turnos** (`004_turnos.sql`): semana por piscina, añadir, editar y borrar turnos, y copiar la semana anterior. **Solicitudes** sale del menú hasta que exista.
- **Por qué:** fichar solo tiene sentido para el jefe si puede compararlo con lo que planificó; así ve las ausencias sin revisar tablas. Copiar la semana ahorra casi todo el trabajo, porque los turnos se repiten.
- **Cómo:**
  - Un **turno es un plan** (se edita y se borra); un **fichaje es lo que pasó** (no se toca).
  - La base de datos impide que una persona tenga dos turnos que se pisen el mismo día, aunque sean en piscinas distintas (`exclude` con `btree_gist`).
  - Un fichaje solo cuenta para un turno si es de esa persona, en esa piscina y se cruza con su horario. Hay 10 minutos de cortesía antes de avisar.
  - El Panel se actualiza solo cada minuto y recarga los datos cada 5.
- **Limitación conocida:** las horas de los turnos se interpretan en la zona horaria del dispositivo, igual que en D28. Es correcto si el jefe está en la misma zona que la piscina.
- **Descartado:** turnos que pasan de medianoche (las piscinas cierran por la noche), y que el socorrista vea sus turnos por ahora (su pantalla solo ficha: D29). La base de datos ya le deja leerlos para cuando se active.

### D33 · Turnos de mañana y tarde que se reparten los socorristas (modifica D32) ✅
*2026-12-04*
- **Qué:**
  - Cada piscina tiene un **horario**: apertura, relevo y cierre. El relevo parte el día en **turno de mañana** y **turno de tarde**. Quien quiera el día entero coge los dos.
  - El horario es **opcional** al crear la piscina (a veces aún no se sabe), pero la app avisa en el Panel, en la tabla de piscinas y en el editor hasta que se rellena.
  - Un turno es ahora **día + piscina + mañana o tarde + persona**, sin horas a mano (migración `005_turnos_manana_tarde.sql`, que sustituye la tabla de 004). Si nadie lo ha cogido, el turno está **libre**.
  - Cada cambio de turno queda en un **historial** (`turnos_cambios`, lo rellena un disparador). El Panel enseña los cambios que hacen los socorristas y marca los nuevos desde la última visita del jefe.
  - Cada socorrista decide si sus compañeros pueden escribirle por WhatsApp (`comparte_telefono`, por defecto no).
- **Por qué:**
  - En la realidad el cuadrante se hace **mes a mes y se lo reparten los propios socorristas** hablando por WhatsApp; el jefe solo dice qué hay que cubrir. Por mensaje se entienden mejor, así que la app no sustituye esa conversación: solo es el sitio donde queda apuntado el resultado y donde todos lo ven igual.
  - Mucha gente se divide el día en mañana y tarde, así que las horas libres complicaban sin aportar nada.
  - Los socorristas se cambian turnos **sin pedir permiso** al jefe, pero el jefe **tiene que enterarse**: por eso el historial y el aviso en el Panel.
  - El teléfono es un dato personal (su móvil, no uno de empresa): solo se enseña con su permiso (RGPD).
- **Siguiente paso:** el lado del socorrista: calendario mensual visual con los días de cada uno, coger un turno libre, soltar el suyo o pasárselo a un compañero (funciones seguras en la base de datos), y "Hoy con: X" con botón de WhatsApp.
- **Más adelante (Solicitudes):** teléfonos de empresa/jefe configurables. Al pedir algo (p. ej. pastillas de pH), se abre el WhatsApp del socorrista con el mensaje ya escrito al teléfono de empresa y solo tiene que darle a enviar.
- **Descartado:**
  - Que la app mande los WhatsApp sola (API de WhatsApp Business): exige verificar la empresa con Meta, un número propio, plantillas aprobadas y se paga por mensaje.
  - Que el jefe apruebe cada cambio de turno: más trabajo para todos y en la realidad no se hace.
  - Resumen diario por correo, y aviso por WhatsApp de los cambios de turno: con verlo en el Panel basta.
  - Grupos de WhatsApp por piscina dentro de la app.
  - No guardar los turnos en la base de datos: sin ellos no habría calendario compartido, ni aviso de "no ha fichado", ni cambios que ver.

### D34 · El socorrista ve su mes y se cambia los turnos desde el móvil (amplía D29 y D33) ✅
*2026-12-04*
- **Qué:**
  - La app del socorrista tiene **dos pestañas abajo**: **Fichar** (lo de siempre) y **Turnos**.
  - **Turnos** es un **calendario mensual** como el del móvil: en cada día, dos barritas (M y T). Azul = tú, gris = un compañero, discontinuo = libre. Arriba, cuántos turnos tienes ese mes y cuál es el próximo.
  - Al tocar un día: quién hace mañana y tarde, y lo que puedes hacer: **"Me lo quedo"** (turno libre), **"Soltar"** o **"Pasar a…"** (turno tuyo, con confirmación) y **"Escribir a…"** por WhatsApp (turno de otro, solo si lo permite).
  - En **Fichar**, debajo de la piscina, **"Hoy con"**: quién más trabaja hoy en tu piscina, su turno y su botón de WhatsApp.
  - Interruptor **"Mis compañeros de piscina pueden escribirme por WhatsApp"** al final de Turnos. Por defecto, apagado.
  - Migración `006_turnos_socorrista.sql`: funciones del servidor `tomar_turno`, `soltar_turno`, `pasar_turno`, `companeros` y `cambiar_comparte_telefono`.
- **Por qué:**
  - Lo que piden es ver **rápido y de un vistazo** qué días hace cada uno. Un mes en cuadrícula se entiende sin leer.
  - Se lo hablan por WhatsApp; la app solo apunta el resultado con un toque. El botón de WhatsApp lleva directo al chat con el compañero y el mensaje ya empezado.
  - Fichar sigue siendo lo primero y lo más grande (D29): la pestaña Turnos no le quita sitio.
- **Cómo (seguridad):**
  - El socorrista **no puede escribir en la tabla de turnos**: solo a través de esas funciones, que comprueban que el turno es suyo, que trabaja en esa piscina (asignado, piscina activa, no de baja), que la otra persona también, y que el día no ha pasado (hora de Madrid).
  - No puede leer otros perfiles: `companeros` solo devuelve nombre e id de la gente de su piscina, y **el móvil solo si esa persona lo ha permitido**.
  - Cada cambio queda en el historial (D33) y el jefe lo ve en su Panel.
  - Un turno **que ya ha empezado** no se coge, suelta ni pasa (si a las 12:00 alguien suelta la mañana, la piscina se quedaría sin socorrista). Eso lo corrige el jefe.
  - Los turnos se cogen **como mucho hasta final del mes que viene**: se reparten mes a mes, y así nadie se queda la temporada siguiente antes de que el jefe la planifique.
  - Solo se le puede pasar un turno a un compañero **que ya haya activado su cuenta**: si no, nunca lo vería y la piscina quedaría sin cubrir.
- **Descartado:**
  - ~~Que el compañero tenga que aceptar un turno que le pasan~~: **cambiado en D35**, ahora sí tiene que aceptarlo.
  - Una vista de semana para el socorrista: piensan y se reparten por meses.
  - Tocar turnos de días pasados: el pasado lo corrige el jefe.

### D35 · Pasar un turno necesita que el compañero lo acepte (cambia D34) ✅
*2026-12-04*
- **Qué:**
  - "Pasar a…" ya no pasa el turno al momento: **se lo propone** al compañero. El turno **sigue siendo de quien lo pasa** hasta que el otro lo acepte.
  - El compañero lo ve **arriba del todo, en las dos pestañas**: "Álvaro te pasa la mañana del sábado 12", con **Aceptar** y **Rechazar**. En su calendario, ese día pone "te quiere pasar este turno".
  - Quien lo propuso ve "Esperando a que Carmen acepte" y puede **cancelarlo**. Al lado, el botón de WhatsApp para avisarle (si Carmen lo permite).
  - Una propuesta como mucho por turno: si se lo propones a otra persona, sustituye a la anterior.
  - El jefe ve el cambio en su Panel **solo cuando se acepta** (antes no ha cambiado nada).
  - Migración `007_pases_con_aceptacion.sql`: tabla `turnos_propuestas` y funciones `proponer_pase`, `aceptar_pase`, `rechazar_pase` (también sirve para cancelar) y `mis_propuestas`. Quita `pasar_turno`.
- **Por qué:**
  - Que alguien se encuentre un turno que no ha pedido es peor que un toque más. Con aceptación, el turno tiene siempre un dueño que sabe que lo tiene.
  - La piscina nunca se queda sin nadie mientras tanto: hasta que se acepta, el turno sigue siendo de quien lo tenía.
- **Cómo (seguridad):**
  - Nadie toca `turnos_propuestas` directamente (RLS sin políticas): solo con las funciones, que comprueban que el turno es tuyo, que el otro trabaja en la piscina y que el turno no ha empezado.
  - Al aceptar se vuelve a comprobar todo: que el turno sigue siendo de quien lo propuso, que no ha empezado y que tú sigues en esa piscina.
  - La propuesta **caduca sola**: si el turno empieza, cambia de dueño (lo suelta o lo reasigna el jefe) o se borra, deja de salir y ya no se puede aceptar.
- **Descartado:**
  - Pasar al momento sin aceptar (lo de D34): más rápido, pero alguien podría encontrarse un turno sin saberlo.
  - Que caduquen a las X horas: con que caduquen al empezar el turno basta.

### D36 · El socorrista consulta sus horas mes a mes ✅
*2026-12-04*
- **Qué:** nueva pestaña **Horas**: total de horas del mes, días trabajados y cada día con sus fichajes (piscina, entrada, salida, duración). Se navega mes a mes (no hacia el futuro) y se puede **descargar el mes en CSV** (el mismo formato que el del jefe). La pantalla pasa a tener **4 pestañas**: Fichar, Turnos, Horas y Pedir.
- **Por qué:** la ley obliga a que el trabajador pueda consultar su registro de jornada (art. 34.9 del Estatuto de los Trabajadores). Además le sirve para comprobar su nómina.
- **Cómo:** recupera el componente "Mis fichajes" que se guardó en D29. Solo lee sus propios fichajes (RLS de 002). No puede corregir nada: si ve un error, se lo dice a su responsable.
- **Descartado:** que el socorrista corrija sus fichajes (quita valor legal, D28). Las correcciones con aprobación del jefe quedan para más adelante.

### D37 · Solicitudes por WhatsApp, a medias a propósito 🟡
*2026-12-04*
- **Qué:** nueva pestaña **Pedir**, con tres secciones:
  - **Pedir material:** pastillas (pH y cloro van en un solo botón porque las traen juntas), material del botiquín y otra cosa.
  - **Cierre de la piscina:** "Solicitar cierre por tormenta", en su propia sección.
  - **Comunicar una incidencia:** avería y accidente o lesión (en accidentes se recuerda usar primero el botón 112, D41).
  - Al elegir, sale el mensaje ya escrito ("Hola, soy Carmen (Piscina Municipal Norte). Necesitamos pastillas de pH y de cloro."), que puede retocar, y el botón "Enviar por WhatsApp".
- **Por qué:** es lo que ya hacen hoy, pero sin tener que escribirlo ni buscar a quién.
- **A medias:** para el prototipo **no hay teléfono de empresa**. Mientras no exista, el botón de enviar sale **bloqueado**, con el icono de prohibido en rojo (y el cursor de prohibido en el ordenador) y la nota "Todavía no disponible". No se guarda nada en la base de datos.
- **Pendiente:** que el jefe configure uno o varios teléfonos de empresa (por empresa, en la base de datos) para que el mensaje vaya directo; y, si interesa, guardar las solicitudes para verlas en el Panel.

### D38 · Recordatorios dentro de la app; notificaciones push más adelante ✅
*2026-12-04*
- **Qué:** arriba de la pestaña Fichar salen avisos según sus turnos y fichajes:
  - 30 min antes de su turno: "empieza a las 11:00, acuérdate de fichar al llegar".
  - Turno empezado y sin fichar: "aún no has fichado la entrada".
  - Sigue en turno 15 min después de que acabe (si hace mañana y tarde, cuenta hasta el cierre): "¿se te olvidó fichar la salida?". Sin turno apuntado, a las 10 h.
  - Desde las 18:00: "mañana tienes turno: tarde (15:30–20:00) en …".
- **Por qué:** lo que más falla es olvidarse de fichar. Funciona en cualquier móvil (también en iPhone sin instalar nada), no necesita servidor y desaparece en cuanto ficha.
- **Limitación:** solo se ve al abrir la app. Para avisar con la app cerrada hacen falta **notificaciones push**: un service worker, una tabla de suscripciones, una función del servidor que se ejecute cada pocos minutos y la app publicada con HTTPS (en iPhone, además, instalada en la pantalla de inicio). Se hará cuando la app esté publicada.
- **Descartado:** notificaciones programadas en el móvil sin servidor: el navegador no lo permite de forma fiable (cierra la app en segundo plano).

### D39 · App instalable en la pantalla de inicio (PWA); Google Play más adelante ✅
*2026-12-04*
- **Qué:** la web lleva manifiesto e iconos para "instalarla": icono en la pantalla de inicio y se abre a pantalla completa. En la pestaña Fichar, **debajo** del botón de fichar, un aviso "Ponla en tu pantalla de inicio": en Android, botón **Instalar** (o los pasos por el menú si el navegador no lo ofrece); en iPhone, los pasos (Compartir → Añadir a pantalla de inicio). "Ahora no" lo esconde una semana.
- **Por qué:** se abre de un toque, como una app, sin pasar por ninguna tienda ni pagar nada, y se actualiza sola.
- **Google Play:** se puede subir esta misma web a Google Play como app (Trusted Web Activity, p. ej. con PWABuilder) sin reescribir nada. Cuesta 25 $ una vez, necesita dominio propio y política de privacidad. Tiene sentido si la empresa lo pide; la App Store de Apple es más complicada y no se plantea.
- **Descartado:** una app nativa (Android/iOS): doble trabajo para lo mismo.

### D40 · Fichar sin conexión: no, de momento ⏸
*2026-12-04*
- **Qué:** sin cobertura no se puede fichar (se avisa arriba).
- **Por qué:** casi todas las piscinas tienen cobertura. Y fichar sin conexión obligaría a fiarse de la hora del móvil, que se puede cambiar: le quitaría valor legal al registro (D28).
- **Si hiciera falta:** guardar el fichaje en el móvil con su hora, mandarlo al volver la cobertura y marcarlo como "hora del móvil" para que el jefe lo revise.

### D41 · Botón rojo 112 siempre a la vista 🟡
*2026-12-04*
- **Qué:** en la cabecera, en todas las pestañas, un botón rojo **112**. Al pulsarlo sale una ventana "¿Llamar al 112?" con un botón grande "Sí, llamar al 112" y otro "Cancelar". Al confirmar se abre el teléfono con el 112 marcado.
- **Por qué:** en una emergencia no hay que buscar nada ni marcar. La confirmación evita llamadas sin querer (se toca mucho el móvil con las manos mojadas).
- **Límite técnico:** una web no puede hacer la llamada sola: el móvil la deja marcada y hay que pulsar "Llamar". Ni siquiera una app de Google Play puede llamar sola a emergencias: el propio Android lo impide.
- **Pendiente:** avisar al teléfono del jefe o de la empresa. Necesita el teléfono de empresa (D37) y un servicio de SMS o WhatsApp en el servidor para mandarlo sin que la persona pulse nada. Cuando exista, se le notificará; mientras tanto la ventana no dice nada de esto.
- **Descartado:** llamar directamente sin confirmar (demasiado fácil de pulsar sin querer).

### D42 · Círculo con iniciales y color en vez de fotos de perfil ✅
*2026-12-04*
- **Qué:** cada socorrista se ve como un círculo de color con dos iniciales (nombre + primer apellido), como en WhatsApp. En el calendario del mes cada día lleva dos círculos: arriba la mañana, abajo la tarde; los míos con un anillo. El color sale del id de la persona (siempre el mismo) o lo elige ella en una pantalla nueva, **Mi perfil**, que se abre tocando su círculo en la cabecera. En Mi perfil también están "Tu WhatsApp" (antes en Turnos) y Cerrar sesión (antes en la cabecera).
- **Por qué:** con una sola letra los nombres coinciden enseguida; con dos iniciales y diez colores es muy difícil que dos compañeros de la misma piscina se confundan. En la base de datos solo se guarda el nombre del color (`perfiles.color`, migración 008): unos bytes.
- **Detalles:** los 10 colores llevan letras blancas con contraste ≥ 4,5:1. El rojo no se asigna solo (se confundiría con el botón del 112), pero se puede elegir. Cada uno solo puede cambiar su propio color (`cambiar_mi_color`). Al desplegar, la migración 008 va **antes** que la web: la web nueva pide `perfiles.color` al iniciar sesión.
- **Límite conocido:** el color por defecto sale solo del id, así que en una piscina de 6 es fácil que dos compartan color. Las dos iniciales y el nombre en la leyenda lo resuelven casi siempre; si no, cada uno puede elegir el suyo.
- **Descartado:** fotos de perfil. Ocuparían espacio (unos 15 KB cada una en Supabase Storage) y son un dato personal más que guardar y proteger. Se pueden añadir más adelante sin cambiar el círculo.

### D43 · "Avisar a los que faltan": invitar por WhatsApp de uno en uno, guiado ✅
*2026-12-05*
- **Qué:** en "Invitar por WhatsApp", el jefe ve "Avisados: X de N" y un botón "Abrir WhatsApp con Ana". Cada toque abre WhatsApp con esa persona y el mensaje de activación ya escrito; el jefe pulsa enviar, vuelve y sale la siguiente. Solo salen los socorristas que no han activado su cuenta y tienen móvil. Se puede saltar a alguien o volver a empezar. El botón WhatsApp de cada fila de la tabla también cuenta como avisado.
- **Por qué:** crear la lista de difusión a mano es lento. Con esto son dos toques por persona (unos 10 socorristas en menos de un minuto) y gratis.
- **Dónde se guarda:** en el navegador del jefe (localStorage), no en la base de datos: es solo una ayuda para no repetir. Quien activa su cuenta sale de la lista solo.
- **Descartado:** crear la lista de difusión desde la app (WhatsApp no lo permite desde una web). Envío automático a todos con la API de WhatsApp Business o SMS: necesita cuenta de empresa verificada, plantilla aprobada por Meta, un coste por mensaje y la app publicada. Se valorará junto con los avisos al jefe (D37, D41).

### D44 · Recuento de días del mes en medios días ✅
*2026-12-05*
- **Qué:** bajo el calendario de Turnos, cada compañero (y "Libre") lleva cuántos días tiene ese mes: "Tú 11,5 días". Cada turno de mañana o de tarde cuenta medio día.
- **Por qué:** lo normal es repartirse el mes a medias; con el número se ve de un vistazo si el reparto está equilibrado, sin contar círculos.
- **Descartado:** contar horas (las franjas no siempre duran lo mismo y lo que se habla entre ellos es "días").

### D45 · Corregir fichajes dejando rastro ✅
*2026-12-05*
- **Qué:** en Horas, el socorrista pulsa "Pedir corrección" en un fichaje suyo, pone la hora buena y un motivo. El jefe la ve arriba en Fichajes y la aplica o la rechaza. El jefe también puede corregir directamente desde la tabla (por ejemplo, si la persona no tiene la app). El socorrista ve si está pendiente, aplicada (con la hora de antes y el motivo) o rechazada. El CSV lleva una columna "Corrección".
- **Por qué:** el registro de jornada (art. 34.9 ET) tiene que ser fiable, y el decreto de registro digital que se está tramitando pide que los cambios sean trazables. Antes un error solo se podía arreglar en Supabase, sin dejar rastro.
- **Cómo:** tabla `correcciones_fichaje` (migración 009) con la hora original, la nueva, el motivo, quién la pidió, quién la resolvió y cuándo. Nunca se edita ni se borra. Un administrador no puede corregir ni aprobar un fichaje suyo, y el turno abierto de hoy no se corrige (primero se ficha la salida). El servidor comprueba que la salida va después de la entrada, que no es una hora futura, que no pasa de 16 horas, que es el mismo día y que no pisa otro fichaje de la misma persona.
- **Descartado:** que el socorrista corrija solo sin aprobación (perdería valor como registro) y editar el fichaje sin guardar el original.

### D46 · Controles del agua en la app ✅
*2026-12-05* · Recupera D10, que estaba aplazada.
- **Qué:** pestaña nueva "Agua" en el lado socorrista: pH, cloro libre ("Cl", mg/L) y agua depurada (m³), los tres obligatorios. La hora la pone el servidor. Si un valor sale del rango recomendado del RD 742/2013 (pH 7,2–8,0; cloro libre 0,5–2,0 mg/L), avisa pero se guarda. Debajo salen los controles de hoy de esa piscina. Un control propio se puede borrar en los 15 minutos siguientes: en realidad se anula (queda guardado con la hora de anulación, como un libro tachado). El jefe tiene la sección "Agua" con filtros, los fuera de rango marcados y exportación a CSV.
- **Por qué:** en la encuesta, el papel se moja y se pierde, y se apunta de memoria. Son las tres cosas que se apuntan en el libro.
- **Pendiente:** confirmar con Sanidad Ambiental (Comunidad de Madrid, Decreto 99/2024) si el registro digital sustituye al libro en papel. Los rangos son fijos en el código (D7 pedía que fueran configurables).
- **Descartado:** editar o borrar de verdad los controles (es un registro sanitario) y que la persona ponga la hora a mano.

### D47 · Recordatorio del control del agua en cada turno ✅
*2026-12-05*
- **Qué:** es obligatorio apuntar como mínimo un control en el turno de mañana y otro en el de tarde (normalmente al abrir y al cerrar). Si falta, a quien tiene ese turno le sale un aviso en la pestaña Fichar: "Falta el control del agua de la mañana (se suele hacer al abrir)…".
- **Cuándo avisa:** mañana, desde 15 min después de abrir hasta 30 min después del relevo; tarde, desde 30 min antes del cierre hasta 30 min después. Vale el control de cualquier compañero en esa piscina dentro del turno (por la mañana, también hasta 1 h antes de abrir; por la tarde, hasta 30 min después de cerrar).
- **Por qué:** al hacerse siempre en el mismo momento (abrir y cerrar), un aviso justo entonces es útil; uno durante toda la tarde molestaría.
- **Descartado:** notificaciones push (esperan a que la app esté publicada con HTTPS, D38).

### D48 · Quien no quiera usar su móvil, sigue fichando en papel ✅
*2026-12-05*
- **Qué:** la alternativa a fichar con el móvil personal son las hojas de papel de siempre. Quien lo prefiera puede seguir usándolas; la app no es obligatoria para nadie.
- **Por qué:** la empresa no puede obligar a usar el móvil personal para trabajar (TS 21/09/2015, AN 28/01/2014). El papel ya existe y no cuesta nada; un móvil o tablet por piscina sería caro.
- **Consecuencia:** el registro de esas personas queda fuera de la app y lo guarda la empresa como hasta ahora. Si algún día hace falta tenerlo todo junto, el jefe podría pasarlo a mano (no está hecho).
- **Descartado:** un móvil o tablet compartido en cada piscina.

### D49 · Copias de seguridad propias, cifradas, en Backblaze B2 (UE) ⏸
*2026-12-05* · **Aplazada** hasta saber si la empresa está interesada. Mientras solo exista vigia-dev (datos inventados) no hay nada que proteger. El plan queda decidido para montarlo antes de meter datos reales.
- **Qué:** cada noche, en temporada, una GitHub Action saca la base de datos (`supabase db dump`: roles, esquema y datos), la cifra con `age` y la sube a Backblaze B2 en la región UE. Se guardan las diarias 30 días, la del día 1 de cada mes durante 12 meses y una copia completa al cerrar cada temporada durante 4 años. Si falla, avisa por correo.
- **Por qué:** el plan gratuito de Supabase no hace copias, y los registros de jornada son obligatorios para la empresa. Se cifra con la clave pública: la Action no puede descifrar nada y la clave privada solo la tiene el responsable. B2 da 10 GB gratis sin tarjeta, tiene servidores en Ámsterdam y borra solo las copias viejas con reglas por carpeta. Los plazos son cortos porque el RGPD pide no guardar datos personales más de lo necesario; los 4 años los cubren la base de datos y la exportación de fin de temporada.
- **Descartado:** artefactos de GitHub (duran como mucho 90 días), Cloudflare R2 (pide tarjeta), guardar copias cifradas en un repositorio (crece sin parar y no se puede borrar una copia sin reescribir el historial), copia mensual durante 4 años (demasiadas copias con datos personales).

### D50 · Importar piscinas desde un Excel ✅
*2026-12-06*
- **Qué:** en Piscinas, botón **Importar desde Excel** con los mismos tres pasos que la plantilla: elegir archivo (.xlsx o .csv), comprobar las columnas (nombre y dirección obligatorias; apertura, relevo y cierre opcionales) y revisar en una tabla editable antes de importar. Las horas se entienden escritas de muchas formas ("11:00", "11h", "15.30", "21" o una celda de hora de Excel). Si ya hay una piscina con el mismo nombre (sin mirar mayúsculas ni acentos) se actualiza, y si la fila no trae horario se le deja el que tenía. Si esa piscina estaba archivada, se avisa en la tabla y se recupera al importar. Si hay dos piscinas cuyo nombre se confunde (p. ej. "Pinar" y "Piñar"), la fila da error y se edita a mano, para no tocar la que no es.
- **Por qué:** una empresa con muchas piscinas tardaría demasiado en darlas de alta una a una antes de la temporada.
- **Cómo:** las reglas de una piscina (nombre, dirección, horario completo y en orden) están en `validarPiscina` (`lib/piscinas.js`) y las usan la ventana de añadir y la importación, para que nunca digan cosas distintas. Se guardan una a una con la misma función que la ventana, así que las protege la misma política RLS (solo administradores).
- **Descartado:** asignar los socorristas a cada piscina en el mismo Excel (mezcla dos listas y complica el archivo; se asignan después con un par de clics) y borrar o archivar piscinas desde el Excel (una importación solo añade o actualiza).

## v1: Cuaderno personal (histórico)

### D1 · Organizar la app por momento del turno (pantalla "Hoy") ✅
*2026-12-02* · Se mantiene en la v2 para la app del socorrista.
- **Qué:** la pantalla de inicio es un panel del momento actual.
- **Por qué:** al entrar a turno las preguntas son "¿qué hago ahora?" y "¿está todo bien?".
- **Descartado:** inicio con un menú por tipo de dato.

### D2 · Barra inferior de 4 pestañas 🔁
*2026-12-02* · **Sustituida en la v2** por 3 pestañas en la app del socorrista (Hoy · Turnos · Solicitudes) y una navegación propia para el administrador.
- **Por qué sigue valiendo la idea:** alcance del pulgar con una mano, opciones siempre visibles y objetivos grandes.

### D3 · Incidencias en dos tiempos: hora primero, detalles después ⏸
*2026-12-02* · **Aplazada:** las incidencias salen del MVP de la v2. La idea se reutilizará si vuelven.

### D4 · Controles de agua precargados con botones −/+ ⏸
*2026-12-02* · **Aplazada** junto con los controles de agua (D10).

### D5 · v1 sin backend, solo localStorage 🔁
*2026-12-02* · **Sustituida por D9:** el enfoque multiusuario necesita backend.

### D6 · Datos personales mínimos en incidencias ⏸
*2026-12-02* · **Aplazada** con las incidencias. El principio de guardar lo mínimo se aplica en la v2 a D11 y D12.

### D7 · Rangos de agua configurables (RD 742/2013) ⏸
*2026-12-02* · **Aplazada** con los controles de agua (D10).
