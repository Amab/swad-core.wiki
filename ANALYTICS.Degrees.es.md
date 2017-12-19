[English](ANALYTICS.Degrees.en) | [**Español**](ANALYTICS.Degrees.es)

# Estadísticas de titulaciones

La opción **ANÁLISIS > Titulaciones** muestra información sobre el número de usuarios en cada una de las [titulaciones](CENTRE.Degrees.es) de la plataforma. En lugar de representar el número de usuarios de cada titulación con una barra en una gráfica, éste se muestra mediante la fotografía promedio de todas las caras de los estudiantes de la titulación, con un tamaño (área) proporcional al número de estudiantes.

En primer lugar se muestra un **enlace para actualizar la fotografía promedio de los estudiantes de una titulación**, seguido de un menú desplegable para elegir la titulación a actualizar. En cada opción del menú, se muestran el nombre de la titulación y el tiempo estimado que se empleará en calcular la fotografía promedio. El tiempo estimado es realmente el tiempo empleado en el cálculo de la fotografía promedio la última vez que se calculó para esa titulación, y normalmente es proporcional al número de estudiantes con fotografía en la titulación. Por omisión, aparece seleccionada la titulación menos recientemente actualizada, pero usted puede seleccionar otra titulación a actualizar. La fotografía promedio de cada titulación se calcula mediante dos módulos externos a SWAD core: [foto_mediana y foto_promedio](https://github.com/dcalandria/foto_promedio), programados por [Daniel Jesús Calandria Hernández](https://es.linkedin.com/in/dcalandria). Cuando la fotografía de una titulación se actualiza, esa titulación queda temporalmente deshabilitada en el menú desplegable. Si todas las fotografías están actualizadas, el enlace y el menú desplegable dejan de mostrarse por un tiempo.

En segundo lugar se muestran tres menús desplegables, en los que puede **seleccionar varias opciones**:

* Tipo de promedio
    * mediana de todas las fotos (opción por omisión)
    * media aritmética de todas las fotos
* Tamaño de las fotos
    * proporcional al número de estudiantes (opción por omisión)
    * proporcional al número de estudiantes con foto
    * proporcional al porcentaje de estudiantes con foto
    * igual para todas las titulaciones
* Ordenar titulaciones por:
    * número de estudiantes (opción por omisión)
    * número de estudiantes con foto
    * porcentaje de estudiantes con foto
    * nombre de la titulación

Finalmente se muestra el **listado de fotografías promedio de las titulaciones**, en el que puede elegir el formato de presentación, al igual que la [lista de estudiantes](USERS.Students.es#listado-de-estudiantes), entre:

* Orla

    * Con un número de columnas configurable

* Lista

    * Con fotos
    * Sin fotos

    En este caso los estudiantes están agrupados por sexo, en las siguientes columnas:

    * Desconocido
    * Mujeres
    * Hombres
    * Todos