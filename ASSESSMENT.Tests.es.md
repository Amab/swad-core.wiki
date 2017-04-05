# Hacer un test

La opción **EVALUACIÓN > Tests** genera y evalúa un examen de test con preguntas aleatorias tomadas de un banco de preguntas creado por los profesores de la asignatura. Este es uno de los servicios más valorado por los estudiantes, ya que les permite autoevaluarse y afrontar los exámenes con mayor confianza.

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

Cuando se completa el test, el estudiante puede recibir realimentación sobre sus respuestas y las respuestas correctas. Los profesores pueden elegir entre **cinco grados de realimentación** para el estudiante:
* Ninguna realimentación
* _Poca_: sólo se muestra la puntuación total del test
* _Media_: se muestra la puntuación de cada pregunta, pero no la respuesta correcta
* _Alta_: se muestra la respuesta correcta en cada pregunta
* _Máxima_: se muestra un texto de realimentación escrito por los profesores

## Cálculo de la calificación

Para los tipos de respuestas V / F, elección única y elección múltiple, el cálculo de la puntuación tiene como objetivo que el estudiante obtenga una puntuación igual a 0 cuando escoge respuestas al azar. Para una pregunta dada, si _N_ es el número de respuestas (SWAD obliga a _N_ >= 2), _T_ (por _True_, verdadero) el número de respuestas declaradas como verdaderas por el profesor (SWAD obliga a _T_ >= 1), _F_ el número de respuestas declaradas como falsas (_F_ = _N_ - _T_), _H_ (por _Hits_, aciertos) el número de aciertos o respuestas correctas por parte del estudiante, y _E_ el número de errores (0 <= _H_ + _E_ <= _N_), las expresiones usadas para calcular la puntuación o resultado _R_ de la pregunta son:
* Si 0 < T < N
    * _R_ = _H_/_T_ - _E_/(_N_ - _T_) = _H_/_T_ - _E_/_F_
    * En respuestas verdadero / falso, _T_ = 1 y _N_ = 2, por tanto _R_ = _H_ - _E_
    * En respuestas de elección única, _T_ = 1 y _N_ >= 2, por tanto _R_ = _H_ - _E_/(_N_ - 1) 
* Si T = N (todas las respuestas fueron declaradas como verdaderas, lo que sólo es posible en respuestas de elección múltiple)
    * _R_ = _H_/_N_ = _H_/_T_

## Resultados de tests

Si usted es un estudiante, pulse en el enlace **Resultados de tests**, después escoja el rango de fechas y pulse en el botón **Ver resultados de tests**. Aparecerá un lista con los exámenes que usted hizo en el rango de fechas seleccionado. Puede ver los resultados y los detalles de los exámenes pulsando en el icono **Ver test** (en la parte derecha de la fila).

Si usted es un profesor, pulse en el enlace **Resultados de tests**, después seleccione los estudiantes cuyos tests quiere ver, escoja el rango de fechas, y pulse en el botón **Ver resultados de tests**. Aparecerá una lista con todos los exámenes realizados en el rango de fechas seleccionado. Puede examinar los resultados y los detalles de todos aquellos exámenes en los que los estudiantes activaron _Permitir a los profesores consultar este examen_ pulsando en el icono **Ver test** (en la parte derecha de la fila).

# Editar preguntas de test

## Escribir una nueva pregunta

By clicking on _New question_ icon (plus sign) on the top left corner of the box, a form appears in which teachers can select existing self-assessment test questions.

At the top left you can be select up to 5 **tags** or descriptors for the question from all the tags that have been written previously on other questions. At the top right new tags may be introduced if not written yet.

Underneath these tags, the **stem** or wording of the question is written.

Under the heading you can select one of the following **types of answers**:
* Integer number
* Real number
* True / False
* Unique choice among several options
* Multiple choice among several options
* Text

Finally the **answers** must be written.
* For an integer type answer you must indicate the correct number.
* For a real type answer you must specify the correct closed interval. For example, if you ask for the value of Pi, [3,140 ... 3,142] could be established as valid range interval. The real numbers can be entered with dots or commas and using exponential notation is allowed.
* In the case of a true / false answer, the correct answer must be chosen.
* In the case of unique or multiple choice answer, you can write from 2 to 10 possible answers and indicate which one or ones are right by the markings on the left of the answers, and you can indicate whether the order of the answers will be shuffled.
* If the answer is text, you should write one or more possible correct answers considering that SWAD is not sensitive to the use of upper / lower case. For example, if the question requests the author of the Theory of General Relativity you can provide the answers "Albert Einstein" or "Einstein" as valid.

For the stem and any of the unique choice, multiple choice or text answers, you can add a **feedback text**. 
For the stem and any of the unique choice or multiple choice answers, you can add an **image**. Each image can have an optional title/attribution and an optional link to the source of the image.

When the form is submitted, a confirmation is obtained. In the confirmation screen you can remove or re-edit the newly written question. In the case of unique or multiple choice answer you are also allowed to choose whether you want SWAD shuffle the order of random answers.

## Editar preguntas escritas anteriormente

By clicking on _Edit_ icon on the top left corner of the box, a form appears in which the teacher chooses what questions he/she wants to edit. The form allows you to choose the tags included in the questions, the types of answers and a range of dates in which they were published.

By clicking on "Show questions" button, a list appears. The teacher can **delete** or **re-edit** (change) any of the questions from the list by clicking on the corresponding icons. In the case of unique or multiple choice answer, you are also allowed to choose whether to **shuffle** the order of the answers.

By default, the questions are listed in alphabetical order by the stem. They can also be sorted by the number of times they have been answered, and by the mean score. The latter criterion allows the teacher to identify the difficulty of the questions or possible errors in the wording or the answers. For the average score, SWAD stored for each question the total score and the number of times it has been answered.

## Exportar / importar preguntas de test

When the teacher is editing one or more questions, he/she can export them to an XML file by clicking on "Export questions". To import questions from an XML file, he/she can click on "Import questions". This allows the teacher to copy questions from one course to another.

Important note: In the future SWAD will use UTF-8 encoding, but it currently uses Windows-1252 encoding. If you manually edit the XML file in a text editor, you need to save it in Windows-1252 or ISO-8859-1 format. 

The following is an example of XML file with multiple questions:

```
<?xml version="1.0" encoding="windows-1252"?>
<test>

<question type="uniqueChoice">
<tags>
<tag>Viajes espaciales</tag>
</tags>
<stem>&#191;Cuál de los siguientes módulos lunares no alunizó?</stem>
<feedback>Todas las respuestas corresponden a módulos que alunizaron en las misiones Apolo 11 a Apolo 17, excepto el módulo Aquarius, de la misión Apolo 13, que no alunizó.</feedback>
<answer shuffle="yes">
<option correct="no">
<text>Eagle</text>
<feedback>Incorrecto. El Eagle alunizó en la misión Apolo 11.</feedback>
</option>
<option correct="no">
<text>Intrepid</text>
<feedback>Incorrecto. El Intrepid alunizó en la misión Apolo 12.</feedback>
</option>
<option correct="yes">
<text>Aquarius</text>
<feedback>Correcto. El Aquarius era el módulo de mando de la misión Apolo 13, que no alunizó.</feedback>
</option>
<option correct="no">
<text>Antares</text>
<feedback>Incorrecto. El Antares alunizó en la misión Apolo 14.</feedback>
</option>
<option correct="no">
<text>Falcon</text>
<feedback>Incorrecto. El Falcon alunizó en la misión Apolo 15.</feedback>
</option>
<option correct="no">
<text>Orion</text>
<feedback>Incorrecto. El Orion alunizó en la misión Apolo 16.</feedback>
</option>
<option correct="no">
<text>Challenger</text>
<feedback>Incorrecto. El Challenger alunizó en la misión Apolo 17.</feedback>
</option>
</answer>
</question>

<question type="text">
<tags>
<tag>Cultura general sobre astronomía</tag>
<tag>Viajes espaciales</tag>
</tags>
<stem>&#191;Cuál es el nombre de la primera misión espacial tripulada que alunizó con éxito?</stem>
<feedback>El Apolo 11 fue la primera misión tripulada en llegar a la superficie de la Luna. La tripulación del Apolo 11 estaba compuesta por el comandante de la misión Neil A. Armstrong; Edwin E. Aldrin Jr., piloto del LEM, apodado Buzz; y Michael Collins, piloto del módulo de mando. El comandante Neil Armstrong fue el primer ser humano que pisó la superficie de la Luna el 21 de julio de 1969 a las 2:56 &#40;hora internacional UTC&#41; al sur del Mar de la Tranquilidad, seis horas y media después de haber alunizado.</feedback>
<answer>
<option>
<text>Apolo 11</text>
<feedback>En español y números arábigos</feedback>
</option>
<option>
<text>Apolo XI</text>
<feedback>En español y números romanos</feedback>
</option>
<option>
<text>Apollo 11</text>
<feedback>En inglés y números arábigos</feedback>
</option>
<option>
<text>Apollo XI</text>
<feedback>En inglés y números romanos</feedback>
</option>
</answer>
</question>

<question type="multipleChoice">
<tags>
<tag>Viajes espaciales</tag>
</tags>
<stem>&#191;Cuáles de los siguientes astronautas pisaron la Luna?</stem>
<feedback>De los cuatro, Armstrong y Aldrin pisaron la Luna en la misión Apolo 11.
Collins se quedó en el módulo de mando de la misma misión Apolo 11, orbitando la Luna. Lovell fue el comandante de la misión Apolo 13, que no llegó a alunizar.</feedback>
<answer shuffle="yes">
<option correct="yes">
<text>Neil A. Armstrong</text>
<feedback>Neil Alden Armstrong fue el primer ser humano en pisar la Luna el 21 de julio de 1969, en la misión Apolo 11.</feedback>
</option>
<option correct="yes">
<text>Edwin E. Aldrin</text>
<feedback>Buzz Aldrin fue la segunda persona en pisar la Luna en la misión Apolo 11.</feedback>
</option>
<option correct="no">
<text>Michael Collins</text>
<feedback>En julio de 1969, Collins, como miembro de la misión lunar Apolo 11, pilotó el módulo de mando &#34;Columbia&#34;, mientras Neil Armstrong y Edwin E. Aldrin realizaban el primer alunizaje.</feedback>
</option>
<option correct="no">
<text>James A. Lovell</text>
<feedback>James Arthur Lovell fue el comandante que trajo de vuelta a salvo a la averiada nave Apolo 13.</feedback>
</option>
</answer>
</question>

<question type="int">
<tags>
<tag>Cultura general sobre astronomía</tag>
<tag>Viajes espaciales</tag>
</tags>
<stem>&#191;Cuántos hombres han pisado la Luna?</stem>
<feedback>12 hombres han pisado la Luna, 2 en cada una de las 6 misiones Apolo de la NASA que alunizaron con éxito:
Apolo 11: Neil Armstrong &#40;1&#186;&#41; y Edwin E. Aldrin &#40;2&#186;&#41;
Apolo 12: Charles Conrad &#40;3&#186;&#41; y Alan L. Bean &#40;4&#186;&#41;
Apolo 14: Alan B. Shephard &#40;4&#186;&#41; y Edgar Mitchell &#40;6&#186;&#41;
Apolo 15: David Scott &#40;7&#186;&#41; y James B. Irwin &#40;8&#186;&#41;
Apolo 16: John Young &#40;9&#186;&#41; y Charles Duke &#40;10&#186;&#41;
Apolo 17: Eugene Cernan &#40;11&#186;&#41; y Harrison Schmitt &#40;12&#186;&#41;</feedback>
<answer>12</answer>
</question>

<question type="float">
<tags>
<tag>Cultura general sobre astronomía</tag>
</tags>
<stem>&#191;Qué distancia aproximada, en km, hay entre la Tierra y la Luna?</stem>
<feedback>La distancia entre la Tierra y la Luna varia desde 356400 km a 406700 km, aproximadamente.</feedback>
<answer>
<lower>356400</lower>
<upper>406700</upper>
</answer>
</question>

<question type="TF">
<tags>
<tag>Cultura general sobre astronomía</tag>
<tag>Viajes espaciales</tag>
</tags>
<stem>El hombre llegó a la Luna por primera vez en el año 1969.</stem>
<feedback>El enunciado es verdadero. El comandante Neil Armstrong, en la misión Apolo 11, fue el primer ser humano que pisó la superficie de la Luna el 21 de julio de 1969 a las 2:56 &#40;hora internacional UTC&#41; al sur del Mar de la Tranquilidad, seis horas y media después de haber alunizado.</feedback>
<answer>true</answer>
</question>

</test>
```

# Configurar tests

By clicking the _Configure_ icon (a gear) at top left of the box, a form appears in which the teacher can:

* **Disable** or **allow** each of the **tags**. In a self-assessment test, questions having any tag disabled will not appear.
* **Rename** any of the **tags**. Just edit its name and press Enter or click outside the editing area.
* Set the minimum, default and maximum **number of questions** in a self-assessment test.
* Set the minimum **time** (in seconds) between performing two consecutive examinations by a student. This time is defined by question, and SWAD multiplies it by the number of questions of the last examination. If the elapsed time since the last examination is insufficient, the student will have to wait to make a new one, and will be informed about this.
* Choose **feedback** for students between the following options:
    * No feedback
    * _Little_: only the total score of the test is shown
    * _Medium_: the score of each question is shown, but not the correct answer
    * _High_: the correct answer is displayed on each question
    * _Maximum_: show feedback text