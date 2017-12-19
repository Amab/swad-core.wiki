[**English**](ANALYTICS.Degrees.en) | [Español](ANALYTICS.Degrees.es)

# Statistics on degrees

The **ANALYTICS > Degrees** option displays information on the number of users in each of the platform [degrees](CENTRE.Degrees.en). Instead of representing the number of users of each degree with a bar graph, it is shown by an average photograph of all faces of the students of the degree, whose size (area) will be proportional to the number of students.

First, a **link to update the average picture of the students of one degree** is shown, followed by a drop down menu to choose the degree to be updated. In each menu option, the name of the degree and the estimated time that will be used to calculate the average photograph are displayed. The estimated time is actually the time used in the calculation of the average photograph the last time it was calculated for that degree, and is normally proportional to the number of students with photography in that degree. By default, the least recently updated degree is selected, but you can select other degree to be updated. The average photograph of each degree is computed by two modules external to SWAD core: [foto_mediana and foto_promedio](https://github.com/dcalandria/foto_promedio), programmed by [Daniel Jesús Calandria Hernández](https://es.linkedin.com/in/dcalandria). When the photography of a degree is updated, this degree will be temporarily disabled in the drop-down menu. If all the photos are up to date, the link and the drop-down menu will not appear for a while.

Second, three drop-down menus are displayed, in which you can **select several options**:

* Average type
    * median of all the photos (default)
    * arithmetic mean of all the photos
* Size of photos
    * proportional to the number of students (default)
    * proportional to the number of students with photo
    * proportional to the percentage of students with photo
    * same for all degrees
* Sort degrees by:
    * number of students (default)
    * number of students with photo
    * percentage of students with photo
    * degree name

Finally, the **list of average photographs of the degrees** is displayed, where you can choose the format of presentation, just as it is done with the [list of students](USERS.Students.en#list-of-students), between:

* Photo of class

    * With selectable number of columns

* List

    * With photos
    * Without photos

    In this case the students are disaggregated by sex, in the following columns:

    * Unknown
    * Women
    * Men
    * All