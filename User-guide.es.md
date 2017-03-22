# Guía del usuario de SWAD

## Pestañas y opciones dentro de las pestañas

Las funcionalidades de la plataforma SWAD están organizadas en varios grupos o **pestañas**.

Cada una de las pestañas contiene varias funcionalidades u **opciones**, descritas más abajo. Las opciones de una pestaña se organizan como un menú con iconos y texto, que pueden mostrarse en una fila en la parte superior de la pestaña o en una columna en la parte izquierda de la pestaña, dependiendo de sus [preferencias](PROFILE.Preferences#menu).

Para llegar a una opción, debe pulsar en la pestaña correspondiente y después en la opción.

* Primera pestaña, una de las 6 siguientes:
    * [**PLATAFORMA**](#plataforma): Configuración global y administración de países
    * [**PAÍS**](#país): Gestión de instituciones del país seleccionado
    * [**INSTITUCIÓN**](#institución): Gestión de centros de la institución seleccionada
    * [**CENTRO**](#centro): Gestión de titulaciones del centro seleccionado
    * [**TITULACIÓN**](#titulación): Gestión de asignaturas de la titulación seleccionada
    * [**ASIGNATURA**](#asignatura): Información y documentación de la asignatura seleccionada
* Segunda pestaña:
    * [**EVALUACIÓN**](#evaluación): Evaluación de estudiantes de la asignatura seleccionada
* Tercera pestaña:
    * [**ARCHIVOS**](#archivos): Subida/descarga y gestión de archivos
* Cuarta pestaña:
    * [**USUARIOS**](#usuarios): Información y gestión de grupos y usuarios
* Quinta pestaña:
    * [**SOCIAL**](#social): Red social, foros, chat
* Sexta pestaña:
    * [**MENSAJES**](#mensajes): Comunicación entre usuarios
* Séptima pestaña:
    * [**ESTADÍSTICAS**](#estadísticas): Estadísticas y monitorización de accesos
* Octava pestaña:
    * [**PERFIL**](#PERFIL): Información personal del usuario identificado

Cada una de las opciones en cada pestaña se detalla a continuación.

## PLATAFORMA

Configuración global y administración de países:

* [búsqueda](Search) instituciones, centros, titulaciones, asignaturas, usuarios y documentos
* listing and editing [countries](SYSTEM.Countries)
* list of [pending institutions, centres, degrees and courses](SYSTEM.Pending)
* removing [old unused courses](SYSTEM.Old)
* listing and editing [types of degrees](SYSTEM.Studies)
* listing and editing [email domains allowed for notifications](SYSTEM.Domains)
* listing and editing [banners](SYSTEM.Banners)
* listing and editing [system links](SYSTEM.Links)
* listing and editing [plugins](http://openswad.org/ws/)
* academic [calendar](Calendar)

## PAÍS

Gestión de instituciones del país seleccionado:

* [búsqueda](Search) instituciones, centros, titulaciones, asignaturas, usuarios y documentos
* [information](COUNTRY.Information) about the selected country
* listing and editing [institutions](COUNTRY.Institutions) of the selected country
* academic [calendar](Calendar)

## INSTITUCIÓN

Gestión de centros de la institución seleccionada:

* [búsqueda](Search) instituciones, centros, titulaciones, asignaturas, usuarios y documentos
* [information](INSTITUTION.Information) about the selected institution
* listing and editing [centres](INSTITUTION.Centres) of the selected institution
* listing and editing [departments](INSTITUTION.Departments) of the selected institution
* listing and editing [places](INSTITUTION.Places) (headquarters or campuses) of the selected institution
* listing and editing [holidays](INSTITUTION.Holidays) in the places of the selected institution
* academic [calendar](Calendar)

## CENTRO

Gestión de titulaciones del centro seleccionado:

* [búsqueda](Search) instituciones, centros, titulaciones, asignaturas, usuarios y documentos
* [information](CENTRE.Information) about the selected centre
* listing and editing [degrees](CENTRE.Degrees) of the selected centre
* academic [calendar](Calendar)

## TITULACIÓN

Gestión de asignaturas de la titulación seleccionada:

* [búsqueda](Search) instituciones, centros, titulaciones, asignaturas, usuarios y documentos
* [information](DEGREE.Information) about the selected degree
* listing and editing [courses](DEGREE.Courses) of the selected degree
* academic [calendar](Calendar)

## ASIGNATURA

Información y documentación de la asignatura seleccionada:

* [búsqueda](Search) instituciones, centros, titulaciones, asignaturas, usuarios y documentos
* [information](COURSE.Information) about the selected course
* [teaching guide](COURSE.Guide) of the course
* [syllabus](COURSE.Syllabus) of lectures and practicals
* [bibliography](COURSE.Bibliography)
* [FAQ (Frequently Asked Questions)](COURSE.FAQ)
* [links](COURSE.Links)
* [class timetable](COURSE.Timetable)
* academic [calendar](Calendar)

## EVALUACIÓN

Evaluación de estudiantes de la asignatura seleccionada:

* information on the [assessment system](ASSESSMENT.System)
* [assignments](ASSESSMENT.Assignments)
* [self-assessment tests](ASSESSMENT.Tests)
* [exam announcements](ASSESSMENT.Announcements)
* student record card in the course

## ARCHIVOS

Subida/descarga y gestión de archivos:

* [documents](FILES.Documents) (notes, presentations, problems,...)
* [private files](FILES.Private) (only for teachers)
* [shared files](FILES.Shared) between students and teachers
* [uploading assignments and other works](FILES.Homework#for-students)
* [review of assignments and other works](FILES.Homework#for-teachers) submitted by students
* individualized [marks](FILES.Marks)

## USUARIOS

Información y gestión de grupos y usuarios:

* enrolment in [groups](USERS.Groups)
* management of [types of groups and groups](USERS.Groups)
* list and record cards of [students](USERS.Students)
    * editing fields of [custom record cards](USERS.Students#record-cards)
* list, record cards, and scheduling of tutorials of [teachers](USERS.Teachers)
* [others](USERS.Others): administrators and guests
    * list of [administrators](USERS.Administrators)
    * list and record cards of [guests](USERS.Guests)
    * list of [duplicates](USERS.Duplicates)
* [user administration](USERS.Administration)
* [attendance control](USERS.Attendance)
* enrolment requests
    * [sign up](USERS.SignUp)
    * management of [enrolment requests](USERS.Requests)
* list of [connected users](USERS.Connected)
    * [last clicks in real time](USERS.Connected#last-clicks)

## SOCIAL

Red social, foros, chat:

* [timeline](SOCIAL.Timeline) (social network timeline)
* users' [public profiles](SOCIAL.Profiles)
* [discussion forums](SOCIAL.Forums)
* chat

## MENSAJES

Comunicación entre usuarios:

* event [notifications](MESSAGES.Notifications) to users
* [global announcements](MESSAGES.Announcements)
* [course notices](MESSAGES.Notices)
* internal web messaging between users of the platform
    * [write message](MESSAGES.Write)
    * [messages received](MESSAGES.Received)
    * [messages sent](MESSAGES.Sent)
* [email](MESSAGES.Email) to students

## ESTADÍSTICAS

Estadísticas y monitorización de accesos:

* [surveys](STATS.Surveys)
* big [figures](STATS.Figures) (system utilization)
* [stats on degrees](STATS.Degrees)
* [course indicators](STATS.Indicators)
* [course access statistics](STATS.Visits#visits-to-course)
    * query by user, date, time, action,...
    * detailed list of access
* [global access statistics](STATS.Visits#global-visits)
    * query by user, date, time, action, degree, course,...
    * clicks in real time
* [report of use](STATS.Report)
* [frequent actions](STATS.Frequent)

## PERFIL

Información personal del usuario identificado:

* [sign up](PROFILE.SignUp)
* [log in](PROFILE.LogIn)
* [changing role and log out](PROFILE.Session)
* [list of courses](PROFILE.Courses)
* [timetable](PROFILE.Timetable)
* [agenda](PROFILE.Agenda)
* [account](PROFILE.Account) data (nickname, email, ID, [password](PROFILE.Password))
* [record card](PROFILE.Record) with personal data
* [institution, centre and department](PROFILE.Institution)
* [webs and social networks](PROFILE.Webs)
* [photo](PROFILE.Photo)
* personal [preferences](PROFILE.Preferences)
* [briefcase](PROFILE.Briefcase) (personal virtual drive)
