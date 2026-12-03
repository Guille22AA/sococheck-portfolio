# Information architecture

**v2.** Propuesta previa a las entrevistas. Hay **dos roles con dos navegaciones** sobre los mismos datos.

## Modelo de datos (cómo se relaciona todo)

```
Empresa
 ├── Administradores
 └── Piscinas
      ├── Socorristas asignados  (alta por DNI)
      ├── Turnos ── Fichajes
      ├── Solicitudes de cierre
      ├── Pedidos de material
      └── Avisos activos
```

- Un **socorrista** puede estar asignado a varias piscinas.
- Un **administrador** ve todas las piscinas de la empresa, o solo las que tenga asignadas.

---

## App del socorrista (móvil, uso de pie)

### Principio
Organizada por **momento del turno**. Al llegar a la piscina las preguntas son "¿he fichado?", "¿qué turno tengo?" y "¿hay algo pendiente?".

```
Socorrista
├── Hoy  (inicio)
│   ├── Banner de avisos de la piscina (CERRADO POR TORMENTA…)    [si hay]
│   ├── Botón principal de estado: FICHAR ENTRADA / En turno / FICHAR SALIDA   ← 1 toque
│   ├── Mi turno de hoy: piscina, horario, compañeros
│   ├── Acciones: [Solicitar cierre]  [Pedir material]
│   └── Mis solicitudes abiertas y su estado
│
├── Turnos
│   ├── Mis próximos turnos → Detalle → Pedir cambio
│   ├── Turnos que buscan sustituto (de mis piscinas)
│   └── Cuadrante de la piscina
│
├── Solicitudes
│   ├── Abiertas / Historial
│   ├── → Nueva solicitud de cierre
│   └── → Nuevo pedido de material
│
└── Perfil  (icono en la cabecera)
    ├── Mis fichajes (horas por día y mes) → Corregir fichaje
    ├── Mis piscinas
    └── Notificaciones · Cerrar sesión
```

**Barra inferior con 3 pestañas: Hoy · Turnos · Solicitudes.** Con 3 pestañas cada objetivo es todavía más grande. El perfil se usa poco y va en la cabecera.

---

## Panel del administrador (responsive)

### Principio
Organizado por **lo que requiere su atención**. En el móvil, el administrador resuelve lo urgente desde la notificación. En el ordenador, gestiona la plantilla y los cuadrantes.

```
Administrador
├── Panel  (inicio)
│   ├── Urgente: solicitudes de cierre sin responder        ← arriba siempre
│   ├── Piscinas: tarjeta por piscina → abierta/cerrada · quién ha fichado · pendientes
│   └── Alertas: turnos sin fichar, cambios por aprobar, pedidos urgentes
│
├── Solicitudes  (bandeja única, con filtros)
│   ├── Cierres · Material · Cambios de turno · Correcciones de fichaje
│   └── → Detalle → Aprobar / Rechazar
│
├── Turnos
│   ├── Cuadrante por piscina (semana)
│   └── Crear y editar turnos
│
├── Fichajes
│   ├── Registro por persona, piscina y fecha
│   └── Exportar (CSV/PDF) para la Inspección de Trabajo
│
└── Gestión
    ├── Piscinas: alta y datos
    ├── Socorristas: alta por DNI y asignación a piscinas
    └── Catálogo de material
```

- **En el móvil**: barra inferior con Panel · Solicitudes · Turnos · Más.
- **En el ordenador**: menú lateral con las 5 secciones.

---

## Por qué así

| Decisión | Por qué | Alternativa descartada |
|---|---|---|
| **Dos navegaciones, no una con permisos** | Las tareas de cada rol no se parecen: fichar y pedir frente a supervisar y aprobar. Forzar una sola navegación empeora ambas | Una sola app con secciones ocultas según el rol |
| **"Fichar" es el botón principal de Hoy** | Es el objetivo número 1 del proyecto (que la gente fiche). No puede estar a más de 1 toque | Fichar dentro de una sección de Turnos |
| **Bandeja única de solicitudes** para el admin | Todo lo que espera su decisión, en un solo sitio | Una pantalla por cada tipo de solicitud |
| **Lo urgente arriba del Panel** | Un cierre por tormenta no puede quedar debajo del resumen de turnos | Ordenar por piscina |
| **Tarjeta por piscina** | Responde a "¿cómo está cada piscina?" sin entrar en ninguna (hipótesis H6) | Una tabla de datos |

## Conteo de toques

| Acción | Rol | Toques hasta la acción |
|---|---|---|
| Fichar entrada o salida | Socorrista | **1** |
| Solicitar cierre | Socorrista | 2 (Solicitar cierre → motivo) + Enviar |
| Pedir material | Socorrista | 1 + artículos + Enviar |
| Pedir cambio de turno | Socorrista | 2 (Turnos → turno → Pedir cambio) |
| Aprobar un cierre | Admin | 2 (notificación → Aprobar) |

## Preguntas abiertas para las entrevistas

- ¿Los cambios de turno los **aprueba** la empresa o solo se le comunican?
- ¿Quién responde a un cierre si el administrador **no contesta**? ¿Hay un orden de escalado?
- ¿Hay **encargados por piscina** (un rol intermedio) o solo socorristas y jefes?
- ¿Se puede **verificar la ubicación** al fichar? ¿Lo aceptaría la plantilla? (Ver D12.)
