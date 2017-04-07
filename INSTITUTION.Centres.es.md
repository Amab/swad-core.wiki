[English](INSTITUTION.Centres.en) | [**Español**](INSTITUTION.Centres.es)

# Listado de centros

La opción **INSTITUCIÓN > Centros** muestra un listado con todos los centros de la institución seleccionada. Un centro es una facultad, escuela, colegio, división o edificio. Por omisión, el listado se ordena por el número de usuarios que dicen pertenecer a cada centro, de mayor a menor, y también puede ordenarse por el nombre del centro.

Cada una de las filas del listado contiene las siguientes columnas:

* **Centro**: logo y nombre del centro. Pulsando en el encabezado de esta columna (_Centro_) el listado se ordena por el nombre del centro.
* **Usuarios del centro**: usuarios que dicen pertenecer al centro. Puede seleccionar su centro en [PERFIL > Ficha > Editar mi institución > Centro](PROFILE.Institution.es). Pulsando en el encabezado de esta columna (_Usuarios del centro_) el listado se ordena por el número de usuarios que dicen pertenecer al centro, de mayor a menor.
* **Lugar**: lugar (normalmente una ciudad) donde se ubica el centro. Los administradores de la institución y los administradores del sistema pueden editar los lugares de la institución en [INSTITUCIÓN > Centros > Lugares](INSTITUTION.Places.es).
* **Titulaciones**: número de titulaciones del centro.
* **Asignaturas**: número de asignaturas del centro (asignaturas en las titulaciones del centro).
* **Profesores + estudiantes**: número de usuarios (profesores o estudiantes) en las asignaturas del centro.
* **Estado**: _Nuevo_ (pendiente de revisión) o _Activo_.

# Editar centros

Cualquier usuario puede añadir un centro pulsando en el icono _Editar_ (lápiz) de la esquina superior izquierda del recuadro o en el botón _Crear otro centro_ del final del listado.

SWAD primero muestra un formulario para **crear un nuevo centro**, con los siguientes campos:

* Lugar: un selector con todos los lugares disponibles en la institución seleccionada. Los administradores de la institución y los administradores del sistema pueden editar los lugares de la institución en [INSTITUCIÓN > Centros > Lugares](INSTITUTION.Places.es).
* Nombre breve del centro.
* Nombre completo del centro.
* WWW: URL completo, incluyendo `http://` o `https://`

Cuando un usuario crea un nuevo centro, se le asigna el estado _Nuevo_, que significa "pendiente de revisión", aunque es completamente utilizable. Los administradores del sistema pueden visitar [PLATAFORMA > Jerarquía > Pendientes](SYSTEM.Hierarchy.es#pendientes) para revisar las instituciones que tienen centros pendientes de revisión.

Debajo del recuadro anterior hay una **lista con todos los centros actuales** en la institución seleccionada. Los administradores de la institución y los administradores del sistema puede editar en ella los campos lugar, nombre y WWW, así como eliminar aquellos centros que no tengan ninguna titulación ni ningún usuario. Un administrador de la institución o un administrador del sistema también puede activar los centros pendientes tras corregir posibles errores. Si el creador del centro no es un administrador de la institución ni administrador del sistema, puede continuar editando el centro mientras se encuentre en el estado _nuevo_.