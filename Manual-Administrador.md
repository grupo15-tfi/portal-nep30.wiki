# 6. Administrador

El Administrador gestiona todo el sistema. El menú se divide en tres grupos: «Gestión académica» (sedes, planes, cursos, profesores, preinscripciones y alumnos), «Sitio web» (noticias, contenidos y calendario) y «Control» (auditoría).

## 6.1. Inicio y estadísticas de alumnos

El inicio muestra el estado general y el panel **Estadísticas de alumnos**, por carrera (plan de estudio). Elegí el período lectivo y, si querés, una sede. Vas a ver:

- Cuatro indicadores: total de alumnos, porcentaje de aprobados, promedio de notas finales y asistencia sobre clases dictadas.
- Un gráfico por carrera: la barra gruesa muestra el estado académico (aprobados, cursando, desaprobados, abandono y de baja) y la barra fina el género (mujeres, varones y sin dato).
- Una tabla con los números de cada carrera.

Con «Descargar PDF» bajás el informe con los filtros elegidos (la tabla en la primera hoja y el gráfico en la segunda).

![Figura 27. Panel de estadísticas de alumnos.](https://raw.githubusercontent.com/wiki/grupo15-tfi/portal-nep30/imagenes/manual/adm-estadisticas.png)

*Figura 27. Panel de estadísticas de alumnos.*

![Figura 28. Gráfico y tabla por carrera.](https://raw.githubusercontent.com/wiki/grupo15-tfi/portal-nep30/imagenes/manual/adm-estadisticas-tabla.png)

*Figura 28. Gráfico y tabla por carrera.*

*Tabla 3. Cómo se calcula cada estado en las estadísticas.*

| Estado | Criterio |
|---|---|
| Aprobado | Tiene acreditadas todas las materias del plan. |
| Desaprobado | Tiene alguna materia con nota final menor a la de aprobación del plan, o quedó libre. |
| Abandono | Su inscripción sigue activa pero faltó (ausente) a las últimas 5 clases dictadas seguidas. Las llegadas tarde y las faltas justificadas cortan la racha. |
| De baja | Su inscripción fue dada de baja. |
| Cursando | Todos los demás. |

## 6.2. Sedes

Lista de la sede central y los anexos. Con «+ Nueva sede» o «Editar» cargás el nombre, el tipo (Central, Sede o Anexo), la dirección, la localidad, el teléfono y la ubicación en el mapa (la posición se usa para la búsqueda de la sede más cercana). Una sede se puede desactivar sin borrar su historia.

![Figura 29. Sedes.](https://raw.githubusercontent.com/wiki/grupo15-tfi/portal-nep30/imagenes/manual/adm-sedes.png)

*Figura 29. Sedes.*

![Figura 30. Edición de una sede.](https://raw.githubusercontent.com/wiki/grupo15-tfi/portal-nep30/imagenes/manual/adm-sede-editar.png)

*Figura 30. Edición de una sede.*

## 6.3. Planes de estudio y materias

Un plan de estudio es la carrera o el curso (por ejemplo, Peluquería). Para cada plan se define el tipo, la edad mínima, la nota de aprobación y el porcentaje mínimo de asistencia. Con «Materias» se cargan los módulos del plan, con su ciclo y carga horaria.

![Figura 31. Planes de estudio.](https://raw.githubusercontent.com/wiki/grupo15-tfi/portal-nep30/imagenes/manual/adm-planes.png)

*Figura 31. Planes de estudio.*

![Figura 32. Materias de un plan.](https://raw.githubusercontent.com/wiki/grupo15-tfi/portal-nep30/imagenes/manual/adm-plan-materias.png)

*Figura 32. Materias de un plan.*

## 6.4. Cursos

Un curso es un plan que se dicta en una sede, en un período, en un turno y con un cupo. Con «+ Nuevo curso» elegís plan, sede, período, turno, días, horario y cupo (de 1 a 500). La lista muestra cuántos inscriptos y lugares disponibles tiene cada curso.

![Figura 33. Cursos con cupos e inscriptos.](https://raw.githubusercontent.com/wiki/grupo15-tfi/portal-nep30/imagenes/manual/adm-cursos.png)

*Figura 33. Cursos con cupos e inscriptos.*

![Figura 34. Ventana «Nuevo curso».](https://raw.githubusercontent.com/wiki/grupo15-tfi/portal-nep30/imagenes/manual/adm-curso-nuevo.png)

*Figura 34. Ventana «Nuevo curso».*

## 6.5. Profesores

Con «+ Nuevo profesor» se carga el DNI, el nombre, el correo y la sede de referencia; el profesor recibe el correo para crear su contraseña. Con «Materias» se le asignan las materias que dicta (solo las del plan de cada curso). «Dar de baja» le quita el acceso sin borrar lo que cargó.

![Figura 35. Profesores.](https://raw.githubusercontent.com/wiki/grupo15-tfi/portal-nep30/imagenes/manual/adm-profesores.png)

*Figura 35. Profesores.*

## 6.6. Preinscripciones

Acá llegan las preinscripciones del sitio. Se pueden filtrar por estado, curso, DNI o apellido. El circuito completo es:

1. Tocá «Ver» para revisar los datos del aspirante.
2. Tocá «Aprobar» o «Rechazar». Si rechazás, escribí el motivo: le llega por correo al aspirante.
3. Cuando el aspirante lleva los papeles a la escuela, tocá «Registrar documentación», marcá «Documentación presentada» y, si hace falta, una observación. El sistema no guarda copias de los documentos.
4. Aparece el botón «Dar de alta». Al confirmarlo se crea su usuario de alumno, ocupa un lugar del cupo y le llega el correo para crear su contraseña.

![Figura 36. Preinscripciones pendientes.](https://raw.githubusercontent.com/wiki/grupo15-tfi/portal-nep30/imagenes/manual/adm-preinscripciones.png)

*Figura 36. Preinscripciones pendientes.*

![Figura 37. Detalle de una preinscripción.](https://raw.githubusercontent.com/wiki/grupo15-tfi/portal-nep30/imagenes/manual/adm-preinscripcion-ver.png)

*Figura 37. Detalle de una preinscripción.*

**Lista de espera.** Si elegís un curso en el filtro, debajo aparece su lista de espera en orden de llegada y cuántos lugares hay libres. Cuando se libera un lugar, llamá al primero de la lista y tocá «Registrar aviso» para dejar constancia.

## 6.7. Alumnos

Lista de los alumnos inscriptos en cada curso, con filtros por DNI o apellido, curso y estado. Las altas se hacen desde Preinscripciones. Desde acá podés descargar el «Historial (PDF)» de un alumno o «Dar de baja» su inscripción indicando el motivo. La baja no borra notas ni asistencias.

![Figura 38. Alumnos.](https://raw.githubusercontent.com/wiki/grupo15-tfi/portal-nep30/imagenes/manual/adm-alumnos.png)

*Figura 38. Alumnos.*

## 6.8. Noticias

Con «+ Nueva noticia» se carga el título, un resumen, el texto, una imagen (JPG, PNG o WEBP, hasta 2 MB) y, si se quiere, un video de YouTube. Una noticia puede quedar como borrador o publicarse; después se puede editar, despublicar o eliminar.

![Figura 39. Noticias.](https://raw.githubusercontent.com/wiki/grupo15-tfi/portal-nep30/imagenes/manual/adm-noticias.png)

*Figura 39. Noticias.*

> **Importante:** Publicá solo fotos con autorización de las personas que aparecen (Ley 25.326 de Protección de Datos Personales). Con menores de edad, hace falta la autorización de un adulto responsable.

## 6.9. Contenidos del sitio

Son los textos fijos del sitio público: el texto de la portada, la historia, el contacto, los servicios y la política de privacidad. Elegí el texto a la izquierda, editalo y guardalo; el cambio se ve enseguida en el sitio.

![Figura 40. Contenidos del sitio.](https://raw.githubusercontent.com/wiki/grupo15-tfi/portal-nep30/imagenes/manual/adm-contenidos.png)

*Figura 40. Contenidos del sitio.*

## 6.10. Calendario académico

Para agregar una fecha, completá «Nuevo evento»: título, tipo (Institucional, Feriado u Otro; los recesos se cargan como «Otro»), desde, hasta (si dura varios días) y una descripción. Marcá «Mostrar en el calendario del sitio público» para que aparezca en la oferta educativa. Las evaluaciones y entregas de cada curso las cargan los profesores y nunca son públicas.

![Figura 41. Calendario académico.](https://raw.githubusercontent.com/wiki/grupo15-tfi/portal-nep30/imagenes/manual/adm-calendario.png)

*Figura 41. Calendario académico.*

## 6.11. Auditoría

Registra quién cambió qué y cuándo en usuarios, notas, asistencias, preinscripciones e inscripciones. Se puede filtrar por tabla, acción (alta, modificación o baja), usuario y fechas. Con «Ver detalle» se ve el valor anterior y el nuevo de cada campo. Los registros no se pueden editar ni borrar.

![Figura 42. Auditoría.](https://raw.githubusercontent.com/wiki/grupo15-tfi/portal-nep30/imagenes/manual/adm-auditoria.png)

*Figura 42. Auditoría.*

---
[← 5. Profesor](Manual-Profesor) · [Índice del manual](Manual-de-usuario) · [7. Auditor →](Manual-Auditor)
