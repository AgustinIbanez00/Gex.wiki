# TDS WEBII - Proyecto GEX

## Sistema de gestión examenes y resultados


Desarrollar una plataforma Gex, donde los **usuarios (profesores)** puedan **gestionar los exámenes** correspondientes a sus **materias**.
## Actores - Roles

Rol Alumno

> Puede **realizar un examen** y **ver resultados**.

 Rol Profesor

> Puede **gestionar los cursos, alumnos y examenes**.

Las **materias** podrán tener **1 o más profesores responsables**.

Los **profesores** responsables podrán **cargar las materias, alumnos inscriptos en la material y exámenes** que considere.

***

### Materias:
- nombre
- año del dictado
- fecha de inicio de cursada
- fecha fin de cursada
-  curso (año, cuatrimestre y comisión)

***

### Alumnos:
- nombre
- apellido
- dni
- mail
- fecha de nacimiento
- observación

***

### Exámenes:
- fecha de creación
- nombre
- fecha y hora de toma del examen 
- curso al que pertenece 
- activado o desactivado (En el caso de estar desactivado será invisible a los alumnos)
- duración (tiempo máximo permitido entre que el alumno comienza el examen y lo presenta)
- plazo de tardanza [Opcional] (plazo de tiempo en el que el alumno puede comenzar un exámen después de la fecha y hora de inicio).
- Professor creador
- Con que nota en porcentaje se aprueba

> ### Preguntas
- El exámen de tener **1 o más preguntas**
- Cada pregunta tendra un **valor en porcentaje del valor del exámen**
- La **suma de los valores** de las preguntas debe completar **el 100%**
- Las preguntas pueden ser **a desarrollar** o de opción **multiple**.
- Las preguntas de **opción multiple** pueden ser de **única respuesta o multiples respuestas**
- El Sistema debe **corregir automáticamente** este tipo de respuestas
- **Las preguntas a desarrollar deben ser mostradas al profesor**  para su corrección y asignación de valor.
- El **profesor** puede **configurar** si el Sistema muestra el resultado del exámen **apenas se termina de realizer** o no
- En el caso de que el exámen tenga **preguntas a desarrollar no se podrá dar respuestas inmediatas** sino que el **profesor deberá corregir** y luego hacer que los resultados sean mostrados
- El Sistema debe **mostrar una pántalla de estadísticas** de exámen **al profesor**
- Considere mostrar al menos **3 gráficos útiles** para tal propósito.

***
### Reglas de Negocio
> - El Sistema debe permitir algún mecanismo para la **inscripción masiva** de alumnos a un curso.

> - El **lunes** debe poder **ver resultados de exámenes ya resueltos** como también la fecha y hora de **examenes pendientes.**

> - El Sistema debe agilizar el diseño de exámenes permitiendo **generar nuevos exámenes** a partir de **clonar o duplicar uno existente**.

> - El **mismo mecanismo** debe ser permitido para el **diseño de las preguntas**.

> - Toda mejora que consideren agregar será  agradecida.












