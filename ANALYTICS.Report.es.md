[English](ANALYTICS.Report.en) | [**Español**](ANALYTICS.Report.es)

# Informe de uso

En **ANÁLISIS > Informe** puede generar un informe sobre el uso que usted ha hecho de la plataforma.

Pulsando en _Generar informe_ conseguirá un informe actualizado del uso que usted ha hecho de SWAD. El informe podría tardar varios segundos en generarse, dependiendo de su grado de uso de la plataforma.

Cuando el informe termina de generarse, se muestra el siguiente mensaje:
```
Informe de uso de SWAD
Usuario: <Su nombre>
Fecha: <fecha> <hora> UTC
report_<fecha>_<hora>.html
Este enlace permanecerá activo mientras exista su cuenta de usuario.
```
donde `report_<fecha>_<hora>.html` (el nombre del archivo con el informe) es un enlace para descargar o imprimir el informe.

Los informes permanecerán almacenados mientras exista su cuenta de usuario. Contienen un enlace permanente ([permalink](https://es.wikipedia.org/wiki/Permalink)) que puede ser accedido por evaluadores externos si necesitan verificar que el contenido del informe no ha sido alterado. Los informes son públicos (el acceso a ellos no está protegido por contraseña), pero parte del permalink está cifrado de modo que nadie puede acceder a un informe si no conoce su permalink.

Por razones de protección de datos personales, sus informes se eliminarán del servidor cuando se elimine su cuenta de usuario.

## Contenido del informe

El informe es un archivo [HTML](https://es.wikipedia.org/wiki/HTML) con la siguiente estructura:

* Título: "Informe de uso de SWAD"
    * Usuario: `<su nombre>`
    * Fecha: `<fecha> <hora> UTC`
    * Permalink: `<URL de este informe>`
* Plataforma docente
    * Nombre: `<nombre de la platforma>`
    * URL: `<URL de la plataforma>`
* Datos personales
    * Nombre: `<su nombre>`
    * Correo: `<su correo electrónico>`
    * País: `<su país>`
    * Institución: `<su institución>`
* Cifras
    * Rango de fechas desde el primer clic hasta hoy
    * Número de clics
    * Número de archivos subidos
    * Número de descargas
    * Número de mensajes en foros
    * Número de mensajes enviados
* Accesos (clics) por año
    * Gráfica con el número de clics distribuido por años
* Accesos (clics) por acción
    * Gráfica con accesos (clics) distribuidos por acción
* Asignaturas actuales
    * Gráfica con el número de clics por año en cada una de sus asignaturas actuales
* Asignaturas (registro histórico)
    * Gráfica con el número de clics por año en cada una de las asignaturas en las que ha estado inscrito alguna vez
