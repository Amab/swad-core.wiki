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
    * [Timeline](#timeline)
    * [Seguidos / Seguidores](#seguidos--seguidores)
    * [Foros](#foros)
    * [Notificaciones](#notificaciones)
    * [Avisos](#avisos)
    * [Mensajes](#mensajes)
    * [Encuestas](#encuestas)
    * [Webs / redes sociales](#webs--redes-sociales)
    * [Lenguaje](#lenguaje)
    * [Iconos](#iconos)
    * [Menu](#menu)
    * [Calendario](#calendario)
    * [Tema](#tema)
    * [Columnas](#columnas)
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
* Profesores
* Total	(estudiantes y profesores)
* Invitados

## Ranking

Esta opción muestra una tabla con los 100 primeros usuarios (una fila por usuario) según los siguientes criterios de clasificación (columnas):

* Clics: número total de clics
* Clics por día: número medio de clics por día
* Descargas: número total de descargas de archivos
* [Foros](SOCIAL.Forums): número total de mensajes (posts) en foros
* [Mensajes](MESSAGES.Sent): número total de mensajes a usuarios
* [Seguidores](SOCIAL.Profiles): número de usuarios que siguen a ese usuario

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

Lista de tipos de titulación](CENTRE.DegreeTypes) y número de titulaciones de cada tipo, ordenadas de acuerdo a dos criterios:

* por tipo de titulación
* por número de titulaciones

## Carpetas y archivos

Esta opción muestra una tabla con información sobre carpetas y archivos para cada tipo de zona de archivos. La tabla contiene una fila por cada zona de archivos:

* [Documentos](COURSE.Documents) (asignaturas)
* [Documentos](COURSE.Documents) (grupos)
* [Privados](COURSE.Private) (asignaturas)
* [Privados](COURSE.Private) (grupos)
* [Compartidos](COURSE.Shared) (asignaturas)
* [Compartidos](COURSE.Shared) (grupos)
* [Calificaciones](ASSESSMENT.Marks) (asignaturas)
* [Calificaciones](ASSESSMENT.Marks) (groups)
* [Actividades](ASSESSMENT.Homework)
* [Trabajos](ASSESSMENT.Homework)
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

Las actividades son tareas y trabajos asignados por los profesores a estudiantes en [EVALUACIÓN > Actividades](ASSESSMENT.Assignments). Esta estadística muestra la siguiente información sobre actividades:

* Número total de actividades
* Número de asignaturas con actividades
* Número medio de actividades por asignatura
* Número de notificaciones enviadas por correo electrónico

## Tests

Esta opción muestra una tabla con información sobre [preguntas de test](ASSESSMENT.Tests) para cada tipo de respuestas. La tabla contiene una fila por cada tipo de respuestas:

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

## Timeline

Esta estadística muestra una tabla con información sobre el [_timeline_ de la red social](SOCIAL.Timeline), distribuida en las siguientes columnas:

* Type of event
* Number of social posts
* Number of users (publishers)
* Percentage of publishers over the total number of users
* Average number of posts per publisher

and a row for each type of event published in the social timeline:

* Unknown event
* Public document file
* Public shared file
* Public document file
* Public shared file
* Public document file
* Public shared file
* Public document file
* Public shared file
* Announcement of exam
* Social post
* Post in a forum
* Notice
* Total (sum of the preceding rows)

## Seguidos / Seguidores

This statistic displays a table with information about [users who follow other users](SOCIAL.Profiles), distributed on four rows:

* Followed
* Followers
* Average followed per follower
* Average followers per followed

and three columns:

* Users (followed / followers)
* Number of users
* Percentage of users over the total number of users

## Foros

This statistic displays a table with information about [forums](SOCIAL.Forums), distributed into the following columns:

* Forums
* Number of forums
* Number of threads
* Number of posts
* Number of notifications sent by email
* Average number of threads per forum
* Average number of posts per thread
* Average number of posts per forum

and a row for each type of forum:

* General
* General, teachers
* SWAD
* SWAD, teachers
* Institutions
* Institutions, teachers
* Centres
* Centres, teachers
* Degrees
* Degrees, teachers
* Courses
* Courses, teachers
* Total (sum of the preceding rows)

## Notificaciones

This option displays a table with information about [notifications](MESSAGES.Notifications) sent by email. The table contains one row for each of the types of events that can cause notifications and a last row for the total of notifications.

The information for each event is distributed into the following columns:

* Type of event
* Number of users [who want to receive notifications by email](PROFILE.Preferences)
* Percentage of users who want to receive notifications by email
* Number of events sent in email notifications
* Number of e-mails sent

## Avisos

[Notices](MESSAGES.Notices) are public yellow notes that teachers publish in their courses with information of interest for students or for anyone visiting the course. This statistic displays the following information about notices:

* Number of active notices
* Number of obsolete notices
* Number of deleted notices
* Total number of notices
* Number of notifications sent by email

## Mensajes

This statistic displays a table with two rows:

* the first row for [sent messages](MESSAGES.Sent)
* the second row for [received messages](MESSAGES.Received)

The following information is shown in the five columns of the table:

* Messages (sent or received)
* Number of current messages not deleted
* Number of messages deleted
* Total number of messages
* Number of notifications sent by email

## Encuestas

This statistic displays the following information about [surveys](STATS.Surveys):

* Number of surveys
* Number of courses with surveys
* Average number of surveys per course
* Average number of questions per survey
* Number of notifications sent by email

## Webs / redes sociales

This statistic shows a table with a row for each web / social network and the following columns:

* Web / social network
* Number of users
* Percentage of users

## Lenguaje

For each [language](PROFILE.Preferences), this statistic displays information about:

* Language
* Number of users who have chosen that language
* Percentage of users who have chosen that language

## Iconos

For each [icon set](PROFILE.Preferences), this statistic displays information about:

* Icon set
* Number of users who have chosen that icon set
* Percentage of users who have chosen that icon set

## Menu

For each [menu layout](PROFILE.Preferences), this statistic displays information about:

* Menu layout (horizontal / vertical)
* Number of users who have chosen that menu layout
* Percentage of users who have chosen that menu layout

## Calendario

For each of the two options on the [first day of the week (Monday or Sunday)](PROFILE.Preferences), information is displayed about:

* Calendar (First day of the week: Monday / Sunday)
* Number of users who have chosen that option
* Percentage of users who have chosen that option

## Tema

For each [theme (colours)](PROFILE.Preferences), this statistic displays information about:

* Theme
* Number of users who have chosen that theme
* Percentage of users who have chosen that theme

## Columnas

For each of the four [layouts of columns](PROFILE.Preferences), this statistic displays information about:

* Layout of columns
* Number of users who have chosen that layout of columns
* Percentage of users who have chosen that layout of columns

## Privacidad

This statistic displays two tables with the privacy for:

* [Users' photos](PROFILE.Photo)
* [Public profile](SOCIAL.Profiles)

For each of [privacy options](PROFILE.Preferences), each table displays information about:

* Number of users who have chosen that privacy
* Percentage of users who have chosen that privacy