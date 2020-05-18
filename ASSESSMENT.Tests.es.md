[English](ASSESSMENT.Tests.en) | [**Español**](ASSESSMENT.Tests.es)

# Hacer un test

La opción **EVALUACIÓN > Test** genera y evalúa un examen de test con preguntas aleatorias tomadas de un banco de preguntas creado por los profesores de la asignatura. Este es uno de los servicios más valorado por los estudiantes, ya que les permite autoevaluarse y afrontar los exámenes con mayor confianza.

Actualmente hay **seis tipos de respuestas**:
* Número entero
* Número real
* Verdadero / Falso
* Elección única entre varias opciones
* Elección múltiple entre varias opciones
* Texto

Inicialmente, el estudiante debe elegir:
* Descriptores (temas) asociados a las preguntas de test
* Tipos de respuestas
* Número de preguntas

SWAD elige preguntas al azar de entre todas aquellas que tienen los descriptores seleccionados y presenta un examen al estudiante. SWAD incorpora un mecanismo para enviar que los estudiantes repitan una y otra vez el mismo examen de test pulsando en el botón _atrás_ del navegador. Una vez que el estudiante ha respondido un examen de test y este ha sido evaluado, si vuelve hacia atrás en el navegador hacia la página anterior e intenta volver a evaluar el mismo test, la acción se deniega.

Cuando el estudiante termina de responder el examen, puede activar opcionalmente el selector o _checkbox_ "Permitir a los profesores consultar este test" (si se selecciona, los profesores podrán ver los resultados y detalles del examen). Por último, el estudiante debe pulsar **He terminado; corregir test** para que el examen se corrija y se guarde.

## Realimentación

Cuando se completa el test, el estudiante puede recibir realimentación sobre sus respuestas y las respuestas correctas. Los profesores pueden elegir la **visibilidad de la realimentación** ofrecida al estudiante.

## Cálculo de la calificación

Para los tipos de respuestas V / F, elección única y elección múltiple, el cálculo de la puntuación tiene como objetivo que el estudiante obtenga una puntuación igual a 0 cuando escoge respuestas al azar. Para una pregunta dada, si _N_ es el número de respuestas (SWAD obliga a _N_ >= 2), _T_ (por _True_, verdadero) el número de respuestas declaradas como verdaderas por el profesor (SWAD obliga a _T_ >= 1), _F_ el número de respuestas declaradas como falsas (_F_ = _N_ - _T_), _H_ (por _Hits_, aciertos) el número de aciertos o respuestas correctas por parte del estudiante, y _E_ el número de errores (0 <= _H_ + _E_ <= _N_), las expresiones usadas para calcular la puntuación o resultado _R_ de la pregunta son:
* Si 0 < T < N
    * _R_ = _H_/_T_ - _E_/(_N_ - _T_) = _H_/_T_ - _E_/_F_
    * En respuestas verdadero / falso, _T_ = 1 y _N_ = 2, por tanto _R_ = _H_ - _E_
    * En respuestas de elección única, _T_ = 1 y _N_ >= 2, por tanto _R_ = _H_ - _E_/(_N_ - 1) 
* Si T = N (todas las respuestas fueron declaradas como verdaderas, lo que sólo es posible en respuestas de elección múltiple)
    * _R_ = _H_/_N_ = _H_/_T_

## Resultados

Si usted es un estudiante, pulse en el icono _Resultados_ (trofeo), después escoja el rango de fechas y pulse en el botón **Ver resultados de test**. Aparecerá un lista con los exámenes que usted hizo en el rango de fechas seleccionado. Puede ver los resultados y los detalles de los exámenes pulsando en el icono **Ver test** (en la parte derecha de la fila).

Si usted es un profesor, pulse en el icono _Resultados_ (trofeo), después seleccione los estudiantes cuyos test quiere ver, escoja el rango de fechas, y pulse en el botón **Ver resultados de test**. Aparecerá una lista con todos los exámenes realizados en el rango de fechas seleccionado. Puede examinar los resultados y los detalles de todos aquellos exámenes en los que los estudiantes activaron _Permitir a los profesores consultar este examen_ pulsando en el icono **Ver test** (en la parte derecha de la fila).

# Configurar test

Si pulsa en el icono _Configurar_ (un engranaje) de la esquina superior izquierda del recuadro, aparece un formulario en el que el profesor puede:

* Elegir la visibilidad de las preguntas en los **complementos**:
    * Banco de preguntas no descargable/visible desde otras aplicaciones (SWADroid, iSWAD, TriSWADos). Recomendado si usa la opción de test para hacer exámenes.
    * Banco de preguntas descargable/visible desde otras aplicaciones (SWADroid, iSWAD, TriSWADos). Recomendado si los test se usan sólo para autoevaluación.
* Fijar el mínimo, por omisión y máximo **número de preguntas** de un test de autoevaluación.
* Fijar el **tiempo** mínimo (en segundos) entre la realización de dos exámenes consecutivos por un mismo estudiante. Este tiempo se define por pregunta, y SWAD lo multiplica por el número de preguntas del último examen. Si no ha transcurrido suficiente tiempo desde el último examen, el estudiante tendrá que esperar para hacer uno nuevo, y será informado de ello.
* Escoger la **visibilidad** de los resultados ofrecidos a los estudiantes en cada uno de los siguientes items, activando la casilla para mostrar el contenido correspondiente o desactivándola para ocultar el contenido:
    * _Texto de preguntas y respuestas_: Se muestran el texto y los elementos multimedia opcionales tanto del enunciado como de cada una de las opciones (en el caso de preguntas de elección única o múltiple).
    * _Texto de realimentación_: Se muestra el texto de realimentación opcional escrito por los profesores tanto en el enunciado como en cada una de las opciones (en el caso de preguntas de elección única o múltiple).
    * _Respuestas correctas_: Se muestra cuáles son las respuestas correctas establecidas por los profesores. Las respuestas dadas por el usuario siempre se muestran, no se pueden ocultar.
    * _Puntuación de cada pregunta_: Se muestra la puntuación numérica de cada una de las preguntas.
    * _Puntuación total_: Se muestra la puntuación numérica total (suma de las puntuaciones de todas las preguntas).