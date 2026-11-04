# 🛠️ Manual del administrador

El administrador gestiona la institución desde el **panel**: el menú de la izquierda (o el botón **Menú** en el celular) lleva a cada sección.

## Secciones

| Sección | Para qué sirve |
|---|---|
| **Sedes** | Sede central y anexos, con su ubicación en el mapa |
| **Planes de estudio** | Formación profesional, capacitación laboral y terminalidad, con sus materias, la nota de aprobación y la asistencia mínima |
| **Cursos** | Cada plan en una sede, con turno, horario y **cupo** |
| **Profesores** | Alta y baja de profesores y asignación de materias |
| **Preinscripciones** | Revisar, aprobar o rechazar, lista de espera y alta de alumnos |
| **Alumnos** | Inscriptos por curso y baja con motivo |
| **Noticias · Contenidos · Calendario** | Lo que se ve en el sitio público |

## 📝 De la preinscripción al alumno

```mermaid
flowchart LR
    A([Preinscripción<br>en línea]) --> B{¿Hay cupo?}
    B -- Sí --> C[Pendiente]
    B -- No --> D[En espera]
    C --> E{Revisión}
    D -- se libera un lugar<br>y se le avisa --> E
    E -- Aprobar --> F[Aprobada<br>📧 correo]
    E -- Rechazar con motivo --> G[Rechazada<br>📧 correo con el motivo]
    F --> H[Dar de alta<br>🎓 usuario alumno<br>📧 «Creá tu contraseña»]
```

<img src="https://raw.githubusercontent.com/wiki/grupo15-tfi/portal-nep30/images/admin-preinscripciones.png" alt="Revisión de preinscripciones">

- **Aprobar** pide confirmación. **Rechazar** abre una ventana para escribir el **motivo**, que le llega al aspirante por correo.
- Cada cambio guarda **quién** lo hizo y **cuándo**.
- **Dar de alta** crea el usuario Alumno (o reutiliza el que ya existe por DNI), lo inscribe en todas las materias del plan y descuenta un lugar del cupo.

### Lista de espera

<img src="https://raw.githubusercontent.com/wiki/grupo15-tfi/portal-nep30/images/admin-lista-de-espera.png" alt="Lista de espera de un curso">

Al elegir un curso aparece su lista de espera **por orden de llegada**, con el teléfono. Cuando hay lugar, se avisa por teléfono y se toca **Registrar aviso**.

## 🎓 Alumnos

<img src="https://raw.githubusercontent.com/wiki/grupo15-tfi/portal-nep30/images/admin-alumnos.png" alt="Listado de alumnos inscriptos">

Buscá por DNI o apellido y filtrá por curso y estado. **Dar de baja** pide un motivo y libera el lugar. Si el alumno no tiene otra inscripción activa, **ya no puede ingresar al campus**.

## 🏫 Cursos y profesores

<table><tr>
<td><img src="https://raw.githubusercontent.com/wiki/grupo15-tfi/portal-nep30/images/admin-cursos.png" alt="Gestión de cursos"></td>
<td><img src="https://raw.githubusercontent.com/wiki/grupo15-tfi/portal-nep30/images/admin-profesores.png" alt="Gestión de profesores"></td>
</tr></table>

## 📰 Noticias y calendario

<table><tr>
<td><img src="https://raw.githubusercontent.com/wiki/grupo15-tfi/portal-nep30/images/admin-noticias.png" alt="Gestión de noticias"></td>
<td><img src="https://raw.githubusercontent.com/wiki/grupo15-tfi/portal-nep30/images/admin-calendario.png" alt="Calendario académico"></td>
</tr></table>

- Una noticia puede quedar como **borrador** o **publicada**, con imagen o video de YouTube.
- Para publicar con imagen o video hay que confirmar el **consentimiento** de las personas que aparecen.
