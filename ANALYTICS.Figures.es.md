[English](ANALYTICS.Figures.en) | [**Español**](ANALYTICS.Figures.es)

# Cifras (uso de la plataforma)

Esta opción calcula y muestra algunas cifras sobre el uso actual de la plataforma.

Se muestra un formulario con dos menús desplegables:

1. **Ámbito**
    * Plataforma
    * País actual
    * Institución actual
    * Centro actual
    * Titulación actual
    * Asignatura actual
2. **Estadística**
    * [Usuarios](#usuarios)
    * [Ranking](#ranking)
    * [Jerarquía](#jerarqu%C3%ADa)
    * [Instituciones](#instituciones)
    * [Tipos de titulación](#tipos-de-titulaci%C3%B3n)
    * [Carpetas y archivos](#carpetas-y-archivos)
    * [Recursos Educativos Abiertos (OER)](#recursos-educativos-abiertos-oer)
    * [Actividades](#actividades)
    * [Tests](#tests)
    * [Exámenes](#ex%C3%A1menes)
    * [Juegos](#juegos)
    * [Encuestas](#encuestas)
    * [Timeline](#timeline)
    * [Seguidos / Seguidores](#seguidos--seguidores)
    * [Foros](#foros)
    * [Notificaciones](#notificaciones)
    * [Avisos](#avisos)
    * [Mensajes](#mensajes)
    * [Webs / redes sociales](#webs--redes-sociales)
    * [Idioma](#idioma)
    * [Calendario](#calendario)
    * [Formato de fechas](#fechas)
    * [Iconos](#iconos)
    * [Menú](#men%C3%BA)
    * [Tema](#tema)
    * [Columnas](#columnas)
    * [Fotos de usuarios](#fotos-de-usuarios)
    * [Privacidad](#privacidad)

Después de seleccionar el ámbito y el tipo de estadística, pulse el botón _Mostrar estadística_ para calcular y mostrar la estadística seleccionada.

## Usuarios

Esta opción muestra una tabla con las siguientes columnas:

* Usuarios (roles)
* Número de usuarios
* Número medio de asignaturas a las que pertenece cada usuario
* Número medio de usuarios que pertenecen a cada asignatura

y las siguientes filas:

* Estudiantes
* Profesores no editores
* Profesores
* Total	(usuarios únicos inscritos en asignaturas: estudiantes, profesores no editores y profesores)
* Invitados (usuarios no inscritos en ninguna asignatura)

## Ranking

Esta opción muestra una tabla con los 100 primeros usuarios (una fila por usuario) según los siguientes criterios de clasificación (columnas):

* Clics: número total de clics
* Clics por día: número medio de clics por día
* Descargas: número total de descargas de archivos
* [Foros](SOCIAL.Forums.es): número total de mensajes (posts) en foros
* [Mensajes](MESSAGES.Sent.es): número total de mensajes a usuarios
* [Seguidores](SOCIAL.Profiles.es#seguir-usuarios): número de usuarios que siguen a ese usuario

## Jerarquía

Esta opción muestra una tabla con las siguientes filas:

* [Países](SYSTEM.Countries.es)
* [Instituciones](COUNTRY.Institutions.es)
* [Centros](INSTITUTION.Centres.es)
* [Titulaciones](CENTRE.Degrees.es)
* [Asignaturas](DEGREE.Courses.es)

y las siguientes columnas:

* Total: número total de países, instituciones, centros, titulaciones, asignaturas, profesores o estudiantes
* Con instituciones: número de países que tienen al menos una institución
* Con centros: número de países o instituciones que tienen al menos un centro
* Con titulaciones: número de países, instituciones o centros que tienen al menos una titulación
* Con asignaturas: número de países, instituciones, centros o titulaciones que tienen al menos una asignatura
* Con profesores: número de países, instituciones, centros, titulaciones o asignaturas que tienen al menos un profesor
* Con estudiantes: número de países, instituciones, centros, titulaciones o asignaturas que tienen al menos un estudiante

## Instituciones

Listas de [instituciones](COUNTRY.Institutions.es) ordenadas de acuerdo a varios criterios:

* por número de centros
* por número de titulaciones
* por número de asignaturas
* por número de usuarios en asignaturas
* por número de usuarios que dicen pertenecer a ellas

Puede elegir el formato de los listados entre:
* Tabla similar a una orla, en la que puede elegir el número de columnas
* Lista
    * con iconos
    * sin iconos

## Tipos de titulación

[Lista de tipos de titulación](CENTRE.DegreeTypes.es) y número de titulaciones de cada tipo, ordenadas de acuerdo a dos criterios:

* por tipo de titulación
* por número de titulaciones

## Carpetas y archivos

Esta opción muestra una tabla con información sobre carpetas y archivos para cada tipo de zona de archivos. La tabla contiene una fila por cada zona de archivos:

* [Documentos](FILES.Documents.es) (asignaturas)
* [Documentos](FILES.Documents.es) (grupos)
* [Privados](FILES.Private.es) (asignaturas)
* [Privados](FILES.Private.es) (grupos)
* [Compartidos](FILES.Shared.es) (asignaturas)
* [Compartidos](FILES.Shared.es) (grupos)
* [Calificaciones](FILES.Marks.es) (asignaturas)
* [Calificaciones](FILES.Marks.es) (groups)
* [Actividades](FILES.Homework.es)
* [Trabajos](FILES.Homework.es)
* Tamaño total para asignaturas

y finalmente una fila para las zona de archivos privadas:

* Maletines

Para cada una de estas zonas la información se distribuye en las siguientes columnas:

* Nombre de la zona de archivos
* Número de asignaturas
* Número de grupos
* Número de usuarios
* Número máximo de niveles
* Número de carpetas
* Número de archivos
* Tamaño total
* Número medio de carpetas por asignatura
* Número medio de archivos por asignatura
* Tamaño medio por asignatura
* Número medio de carpetas por usuario
* Número medio de archivos por usuario
* Tamaño medio por usuario

## Recursos Educativos Abiertos (OER)

Los [Recursos Educativos Abiertos (OER)](https://es.wikipedia.org/wiki/Recursos_educativos_abiertos) son documentos accesibles gratuitamente bajo licencias abiertas, que en SWAD pueden almacenarse en las zonas de documentos y en las zonas de archivos compartidos. Esta opción muestra una tabla con estadísticas sobre archivos abiertos. La tabla contiene una fila por cada licencia y las siguientes columnas:

* Licencia
* Número de archivos privados
* Número de archivos públicos

## Actividades

Las actividades son tareas y trabajos asignados por los profesores a estudiantes en [EVALUACIÓN > Actividades](ASSESSMENT.Assignments.es). Esta estadística muestra la siguiente información sobre actividades:

* Número total de actividades
* Número de asignaturas con actividades
* Número medio de actividades por asignatura
* Número de notificaciones enviadas por correo electrónico

## Tests

Esta opción muestra una tabla con información sobre [preguntas de test](ASSESSMENT.Tests.es) para cada tipo de respuestas. La tabla contiene una fila por cada tipo de respuestas:

* Número entero
* Número real
* V/F
* Elección única
* Elección múltiple
* Texto

y una fila final con la suma de las filas precedentes.

Para cada tipo de respuestas la información se distribuye en las siguientes columnas:

* Tipo de respuestas
* Número de asignaturas con preguntas de test
* Número de asignaturas con preguntas de test exportables
* Número de preguntas de test
* Número medio de preguntas de test por asignatura
* Número de veces que se han respondido las preguntas
* Número medio de veces que se han respondido las preguntas por asignatura
* Número medio de veces que se ha respondido una pregunta
* Puntuación media por pregunta (de 0 a 1)

## Exámenes

Esta estadística muestra la siguiente información sobre [exámenes](ASSESSMENT.Exams.es):

* Número de exámenes
* Número de asignaturas con exámenes
* Número medio de exámenes por asignatura

## Juegos

Esta estadística muestra la siguiente información sobre [juegos](ASSESSMENT.Games.es):

* Número de juegos
* Número de asignaturas con juegos
* Número medio de juegos por asignatura

## Encuestas

Esta estadística muestra la siguiente información sobre [encuestas](ASSESSMENT.Surveys.es):

* Número de encuestas
* Número de asignaturas con encuestas
* Número medio de encuestas por asignatura
* Número medio de preguntas por encuesta
* Número de notificaciones enviadas por correo

## Timeline

Esta estadística muestra una tabla con información sobre el [_timeline_ de la red social](SOCIAL.Timeline.es), distribuida en las siguientes columnas:

* Tipo de evento
* Número de publicaciones sociales
* Número de usuarios (publicadores)
* Porcentaje de publicadores respecto al número total de usuarios
* Número medio de publicaciones por publicador

y una fila para cada tipo de evento publicado en el timeline social:

* Evento desconocido
* Documento público (institución)
* Archivo compartido público (institución)
* Documento público (centro)
* Archivo compartido público (centro)
* Documento público (titulación)
* Archivo compartido público (titulación)
* Documento público (asignatura)
* Archivo compartido público (asignatura)
* Convocatoria de examen
* Mensaje (post) social
* Mensaje (post) en un foro
* Aviso
* Total (suma de las filas precedentes)

## Seguidos / Seguidores

Esta estadística muestra una tabla con información sobre [usuarios que siguen a otros usuarios](SOCIAL.Profiles.es), distribuida en cuatro filas:

* Seguidos
* Seguidores
* Número medio de seguidos por cada seguidor
* Número medio de seguidores por cada seguido

y tres columnas:

* Usuarios (seguidos / seguidores)
* Número de usuarios
* Porcentaje de usuario respecto al número total de usuarios

## Foros

Esta estadística muestra una tabla con información sobre [foros](SOCIAL.Forums.es), distribuida en las siguientes columnas:

* Foros
* Número de foros
* Número de discusiones
* Número de mensajes (posts)
* Número de notificaciones enviadas por correo
* Número medio de discusiones por foro
* Número medio de mensajes (posts) por discusión
* Número medio de mensajes (posts) por foro

y una fila por cada tipo de foro:

* General
* General, profesores
* SWAD
* SWAD, profesores
* Instituciones
* Instituciones, profesores
* Centros
* Centros, profesores
* Titulaciones
* Titulaciones, profesores
* Asignaturas
* Asignaturas, profesores
* Total (suma de las filas precedentes)

## Notificaciones

Esta opción muestra una tabla con información sobre [notificaciones](MESSAGES.Notifications.es) enviadas por correo. La tabla contiene una fila por cada uno de los tipos de eventos que provocan notificaciones y una última fila para el total de notificaciones.

La información de cada evento se distribuye en las siguientes columnas:

* Tipo de evento
* Número de usuarios [que quieren recibir notificaciones por correo](PROFILE.Settings.es)
* Porcentaje de usuarios que quieren recibir notificaciones por correo
* Número de eventos enviados en notificaciones por correo
* Número de correos enviados

## Avisos

Los [avisos](MESSAGES.Notices.es) son notas públicas que los profesores publican en sus asignaturas con información de interés para estudiantes o para cualquiera que visite la asignatura. Esta estadística muestra la siguiente información sobre los avisos:

* Número de avisos activos
* Número de avisos obsoletos
* Número de avisos eliminados
* Número total de avisos
* Número de notificaciones enviadas por correo

## Mensajes

Esta estadística muestra una tabla con dos filas:

* la primera fila para los [mensajes enviados](MESSAGES.Sent.es)
* la segunda fila para los [mensajes recibidos](MESSAGES.Received.es)

Se muestra la siguiente información en las cinco columnas de la tabla:

* Mensajes (enviados o recibidos)
* Número de mensajes actuales no eliminados
* Número de mensajes eliminados
* Número total de mensajes
* Número de notificaciones enviadas por correo

## Webs / redes sociales

Esta estadística muestra una tabla con una fila por cada web / red social y las siguientes columnas:

* Web / red social
* Número de usuarios
* Porcentaje de usuarios

## Idioma

Para cada [idioma](PROFILE.Settings.es#idioma), esta estadística muestra información sobre:

* Idioma
* Número de usuarios que han elegido ese idioma
* Porcentaje de usuarios que han elegido ese idioma

## Calendario

Para cada una de las dos opciones del [primer día de la semana (lunes o domingo)](PROFILE.Settings.es#calendario), se muestra información sobre:

* Calendario (primer día de la semana: lunes / martes)
* Número de usuarios que han elegido esa opción
* Porcentaje de usuarios que han elegido esa opción

## Fechas

Para cada uno de los [formatos de fechas](PROFILE.Settings.es#fechas), se muestra información sobre:

* Formato de fechas
* Número de usuarios que han elegido esa opción
* Porcentaje de usuarios que han elegido esa opción

## Iconos

Para cada [conjunto de iconos](PROFILE.Settings.es#iconos), esta estadística muestra información sobre:

* Conjunto de iconos
* Número de usuarios que han elegido ese conjunto de iconos
* Porcentaje de usuarios que han elegido ese conjunto de iconos

## Menú

Para cada [diseño de menú](PROFILE.Settings#men%C3%BA), esta estadística muestra información sobre:

* Diseño de menú (horizontal / vertical)
* Número de usuarios que han elegido ese diseño de menú
* Porcentaje de usuarios que han elegido ese diseño de menú

## Tema

Para cada [tema (colores)](PROFILE.Settings.es#tema), esta estadística muestra información sobre:

* Tema
* Número de usuarios que han elegido ese tema
* Porcentaje de usuarios que han elegido ese tema

## Columnas

Para cada uno de los cuatro [diseños de columnas](PROFILE.Settings.es#columnas), esta estadística muestra información sobre:

* Diseño de columnas
* Número de usuarios que han elegido ese diseño de columnas
* Porcentaje de usuarios que han elegido ese diseño de columnas

## Fotos de usuarios

Para cada uno de los cuatro [formatos de fotos de usuarios](PROFILE.Settings.es#fotos-de-usuarios), esta estadística muestra información sobre:

* Formato de fotos
* Número de usuarios que han elegido ese formato de fotos
* Porcentaje de usuarios que han elegido ese formato de fotos

## Privacidad

Esta estadística muestra dos tablas con la privacidad de:

* [Foto del usuario](PROFILE.Photo.es)
* [Perfil público](SOCIAL.Profiles.es)

Para cada una de las [opciones de privacidad](PROFILE.Settings.es#privacidad), cada tabla muestra información sobre:

* Número de usuarios que han elegido esa opción de privacidad
* Porcentaje de usuarios que han elegido esa opción de privacidad