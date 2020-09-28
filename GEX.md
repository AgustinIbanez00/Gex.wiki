# TDS WEBII - Proyecto GEX

## Sistema de gestión examenes y resultados


Desarrollar una plataforma Gex, donde los usuarios (profesores) puedan gestionar los examines correspondientes a sus materias.
Las materias podrán tener 1 o más profesores responsables.

Los profesores responsables podrán cargar las materias, alumnos inscriptos en la material y examenes que considere.

De la materia interesan los datos básicos como nombre, año del dictado, fecha de inicio de cursada, fecha fin de cursada, curso (año, cuatrimestre y comisión)

De los alumnos interesa conocer el nombre, apellido, dni, mail, fecha de nacimiento y observación.

## Actores - Roles

Rol Alumno

> Puede **realizar un examen** y **ver resultados**.

 Rol Profesor

> Puede **gestionar los cursos, alumnos y examenes**.

## Sobre los examenes
##  1
- Cada examen debe tener una fecha de creación, nombre, fecha y hora de toma del examen y el curso al que pertenece.- 
- El examen puede estar activado o desactivado. En el caso de estar desactivado será invisible a los alumnos.

- El examen tendrá una duración. Esa duración es el tiempo máximo permitido entre que el alumno comienza el examen y lo presenta.

- El examen podrá tener opcionalmente un plazo de tardanza (plazo de tiempo en el que el alumno puede comenzar un examen despues de la fecha y hora de inicio).

- Es necesario determiner que professor crea el examen y con que nota en porcentaje se aprueba.

## 2
- El examen puede tener 1 o mas preguntas. Cada pregunta tendra un valor en porcentaje del valor del examen. La suma de los valores de las preguntas debe completer el 100%.

- Las preguntas pueden ser a desarrollar o de opción multiple.

- Las preguntas de opción multiple pueden ser de única respuesta o multiples respuestas. El Sistema debe corregir automáticamente este tipo de respuestas.

- Las preguntas a desarrollar deben ser mostradas al professor al momento de la corrección para su corrección y asignación de valor.

- El professor puede configurar si el Sistema muestra el resultado del examen apenas se termina de realizer o no.

## 3
- En el caso de que el examen tenga preguntas a desarrollar no se podrá dar respuestas inmediatas sino que el professor deberá corregir y luego hacer que los resultados sean mostrados.

- El Sistema debe mostrar una pántalla de estadísticas de examen al profesor. Considere mostrar al menos 3 gráficos útiles para tal propósito.


***
### Algunas reglas de Negocio
- El Sistema debe permitir algún mecanismo para la inscripción masiva de alumnus a un curso.

- El lunes debe poder ver resultados de examenes ya resueltos como tambien la fecha y hora de examenes pendientes.

- El Sistema debe agilizar el diseño de examenes permitiendo generar nuevos examenes a partir de clonar o duplicar uno eistente.

- El mismo mecanismo debe ser permitido para el diseño de las preguntas.

- Toda mejora que consideren agregar será  agradecida.










