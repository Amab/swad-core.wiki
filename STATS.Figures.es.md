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

You can choose the format of listings between:
* Class photo shaped table, choosing the number of columns
* List
    * without icons
    * with icons

## Tipos de titulación

List of [types of degree](SYSTEM.Studies) and number of degrees for each type, ordered according to two criteria:

* by type of degree
* by number of degrees

## Carpetas y archivos

This option displays a table with information about folders and files for each type of file zone. The table contains one row for each of the file zones of the courses:

* [Documents](COURSE.Documents) (courses)
* [Documents](COURSE.Documents) (groups)
* [Private](COURSE.Private) (courses)
* [Private](COURSE.Private) (groups)
* [Shared](COURSE.Shared) (courses)
* [Shared](COURSE.Shared) (groups)
* [Marks](ASSESSMENT.Marks) (courses)
* [Marks](ASSESSMENT.Marks) (groups)
* [Assignments](ASSESSMENT.Homework)
* [Homework](ASSESSMENT.Homework)
* Total size for courses

and finally a row for the areas of private files:

* Maletines

For each of these areas the information is distributed in the following columns:

* Name of the file zone
* Number of courses
* Number of groups
* Number of users
* Maximum number of levels
* Number of folders
* Number of files
* Total size
* Average number of folders per course
* Average number of files per course
* Average size per course
* Average number of folders per user
* Average number of files per user
* Average size per user

## Recursos Educativos Abiertos (OER)

[Open Educational Resources (OER)](https://en.wikipedia.org/wiki/Open_educational_resources) are freely accessible, openly licensed documents. You can store OER files in documents zones and shared files zones. This option displays a table with statistics about OER files. The table contains one row for each license and the following columns:

* License
* Number of private files
* Number of public files

## Actividades

Assignments are tasks and homework assigned by teachers to students in [ASSESSMENT > Assignments](ASSESSMENT.Assignments). This statistic displays the following information about assignments:

* Total number of assignments
* Number of courses with assignments
* Average number of assignments per course
* Number of notifications sent by email

## Tests

This option displays a table with information about [test questions](ASSESSMENT.Tests) for each type of answers. The table contains one row for each type of answers:

* Integer number
* Real number
* T/F
* Unique choice
* Multiple choice
* Text

and a final row with the sum of the preceding rows.

For each type of answers the information is distributed in the following columns:

* Type of answers
* Number of courses with test questions
* Number of courses with exportable test questions
* Number of test questions
* Average number of test questions per course
* Number of times that questions have been responded
* Average number of times that questions have been responded per course
* Average number of times that a question has been responded
* Average score per question (from 0 to 1)

## Timeline

This statistic displays a table with information about [public activity in the timeline of the social network](SOCIAL.Timeline), distributed into the following columns:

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