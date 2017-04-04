# Asignaturas de la titulación actual

## Listado de asignaturas

La opción **TITULACIÓN > Asignaturas** muestra una lista de todas las asignaturas de la titulación seleccionada. Una asignatura es una materia o disciplina. La lista se ordena en primer lugar por año o semestre y en segundo por nombre de la asignatura.

Cada una de las filas del listado contiene la siguiente información:

* **Código institucional**: código alfanumérico de la asignatura en la institución (opcional).
* **Año o semestre**: número de 1 a 12, o N.A. (no aplicable) si no conoce el año o si la asignatura puede cursarse en varios años/semestre.
* **Asignatura**: nombre de la asignatura.
* **Profesores**: número de profesores de la asignatura.
* **Estudiantes**: número de estudiantes de la asignatura.
* **Estado**: _Nueva_ (pendiente de revisión) o _Activa_.

## Editar asignaturas

By clicking on the _Edit_ icon in the upper left corner of the list of courses (**DEGREE > Courses**) or the _Create another course_ button at the end of the list, you can create new courses and edit existing courses.

### Crear una nueva asignatura

SWAD shows a box with a form to **create a new course**, with the following fields:

* Institutional code: alphanumeric code of course in the institution (optional).
* Year or semester: a selector with all years available.
* Short name of the course.
* Full name of the course.

When a user creates a new course, the course goes to status _Pending_, which means "pending review", although it is fully usable. System administrators can visit [SYSTEM > Pending](SYSTEM.Pending) to check for degrees with courses that are pending review.

### Editar las asignaturas existentes

Below the box to create a new course, a second box to **edit courses** is shown.

* If you are logged as degree **administrator**, centre administrator, institution administrator or system administrator, you can:

    * **edit** codes, years and names
    * **eliminate** those courses that do not have any user by clicking on the red cross
    * **activate** pending courses after fixing errors and checking them

* If you are the **creator** of a course and you are not logged as degree administrator, centre administrator, institution administrator or system administrator, and the course is in the _pending_ status, you can:

    * **edit** code, year and names while the course is in the _pending_ status
    * **eliminate** the course (if it do not have any user) by clicking on the red cross

    As a safety measure, in order to eliminate a course it is imperative that no users belong to that course, that is, the course does not have teachers or students. If you are logged in as a teacher or administrator, you can remove users from the course in [USERS > Students](Users.Students) and [USERS > Teachers](Users.Teachers).