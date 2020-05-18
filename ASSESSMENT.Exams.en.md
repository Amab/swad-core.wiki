[**English**](ASSESSMENT.Exams.en) | [Español](ASSESSMENT.Exams.es)

# Exams

The **ASSESSMENT > Exams** option allows face-to-face or remote exams. In one course we can create several exams (ordered sets of questions) and carry out several sessions of each exam.

## New exam

To **create** a new exam and add it to the list of existing exams, click on the _New exam_ icon (plus sign) in the upper left corner of the box where the exams are listed, or on the _New exam_ button at the bottom of that box. A form will appear with the following fields:
* **Title**. A title for the exam (for example _Final exam_).
* **Maximum grade**. A positive real number (for example _10.0_). The score obtained in a session of this exam will be scaled in such a way that the maximum score (which coincides with the number of questions) will correspond to this maximum grade.
* **Visibility of results**. The amount of information offered to students in the results of exam sessions can be set selectively, by activating/deactivating each of the following check boxes:
    * _Text of questions and answers_: The text and optional multimedia elements of both the stem and each of the options (in the case of unique or multiple choice questions) are shown.
    * _Feedback text_: The optional feedback text written by the teachers is shown both in the stem and in each of the options (in the case of unique or multiple choice questions).
    * _Right answers_: It shows which are the correct answers set by the teachers. The answers given by the user are always shown, they cannot be hidden.
    * _Score of each question_: The numerical score of each of the questions is shown.
    * _Total score_: The total numerical score is shown (sum of the scores of all questions).

    This configuration will only be effective for each exam session once the teachers activate the visualization of the results of the session, which is initially deactivated.
* **Description**. Brief optional description of the exam.

Once filled in these fields, press the _Create exam_ button. A confirmation message, the same title and description edit box, and a second box to [add one or more set of questions](#sets-of-questions) to the newly created exam will be displayed. The new exam will also be displayed in the updated exam list.

To **remove** an exam, click the _Remove_ icon (red trash can). You will be asked for confirmation.

## Sets of questions

Each exam is made up of one or more sets of questions. A set of questions is made up of one or more questions imported from the [question bank](ASSESSMENT.Questions.en).

To **create** a set of questions, fill in the name of the set (for example _Unit 1_) and the number of questions to display _n_, which should be equal to or less than the number of questions _N_ present in the set. The platform will choose _k_ = min (_n_, _N_) randomly chosen and shuffled questions from the _N_ present in the set. To maximize the variability of exams generated and thus minimize the possibility of copying when there are many students in the course or group, it is advisable that _N_ is much greater than _n_.

To **remove** a set of questions, click the _Remove_ icon (red trash). You will be asked for confirmation.

To **move** up or down a set of questions use the _Up_ (up arrow) and _Down_ (down arrow) icons. The sets of questions will appear in the exams that are shown to the students in the order indicated by the teacher.

If the exam already has [sessions](#sessions), it will not be possible to add question sets, edit them, delete them, or move them.

## Questions

The questions of each set of questions are imported from the [bank of questions](ASSESSMENT.Questions.en).

To **add questions** to a set, click on the _Add questions_ icon (plus sign) in the upper left corner of the _Questions_ box or on the _New question_ button at the bottom of the box. A box titled _Select questions_ will appear, similar to the [one for editing the bank of questions](ASSESSMENT.Questions.en#edit-questions). Select one or more tags, one or more types of answers, and a range of dates, and click the _Show questions_ button. If there are questions of the chosen types, that include any of the selected tags, and that have been edited in the indicated date range, they will be listed then. In the list of questions, select one or more questions and click on the _Add questions_ button to add them to the set.

Normally we will not want the questions to be used to be available openly in [ASSESSMENT > Tests](ASSESSMENT.Tests.en). To prevent this, we can add a tag when creating or editing them, for example _Final exam_, and mark that tag as prohibited in [ASSESSMENT > Questions > Tags](ASSESSMENT.Questions.en#edit-tags).

Once the questions have been added, they will appear in the list of questions in the set, arranged alphabetically. The order of the questions in the set is not relevant because they are always chosen randomly in each exam for each student. The answers or options of a question can be shown in a different and random order for each student if this is indicated by activating the _Shuffle_ box when [creating or editing the question] (ASSESSMENT.Questions.es#edit-questions).

If there is no [session](#sessions) for the exam, in each set of questions we can delete a question with the icon _Remove_ (red trash). If the exam already has [sessions](#sessions), it will not be possible to add or delete questions.

The content of each question is copied to the set of questions and even if it is later edited or deleted in [ASSESSMENT > Questions](ASSESSMENT.Questions.en), the question will not change in the exam.

## Edit exam

It is possible to remove, hide/show or edit each of the exams in the course.

To **remove** an existing exam, click on the _Remove_ icon (red trash can). In order to effectively remove the exam you will have to confirm the removal by clicking on the _Remove exam_ button. Removing the exam involves removing all of its question sets, sessions, and results.

To **hide** an existing exam, click on the _Hide_ icon (eye). To **show** a hidden exam, click on the _Show_ icon (strikethrough eye).

To **edit** an existing exam, click on the _Edit_ icon (pencil). A form identical to the one shown to [create a new exam](#new-exam) will appear, allowing you to edit the title, the maximum grade and the description. When editing is complete, click on the _Save changes_ button. If the exam has no [sessions](#sessions), you can also edit its [questions](#questions). If it already has sessions, the question edition will remain locked until all its sessions are deleted.

## Sessions

Once an exam has been created, several sessions can be held, for example one in each [group](USERS.Groups.es) of the course.

### New session

To **create a new session**, the teacher (or non-editing teacher) has to go to the exam by clicking on its title. A _Sessions_ box appears, and you have to click on the _New session_ icon (plus sign) in the upper left corner, or on the _New session_ button. A form appears to give a name to the session, which will be shown later as a title on the session screen shown to the student. The teacher can also select the range of hours in which the session will be open for the student to answer the exam, and if that session is open to the participation of any student in the course or only to students belonging to certain [groups](USERS.Groups.en). Finally, you will have to click on the _Create session_ button.

A non-editing teacher can create sessions, but not exams. And he/she can only delete or edit the sessions he/she had created.

## Answer exam

**Students** can answer an exam by clicking on the session title in the exam session list. A student can only reply in a session if he/she belongs to any of the groups associated with that session.

Within a session, the platform generates a different exam for each student, maintaining the original order of the sets of questions.

Every time a student changes their answer to a question, the answer is saved in the server database. If the network connection is lost or if the student's computer or browser is blocked, everything that has been answered so far is preserved. The student will be able to continue answering the exam from the same device or from another one if he/she connects again, as long as the exam session remains open and on time.

## Results

The results of each student in each session are stored in the database for later use as part of the assessment. Each student can see their results after finishing the session when the teacher decides.

The teacher can activate or deactivate the visibility of the results in the list of sessions in an exam by clicking on the icon _Hidden results_ (crossed out eye) or on the icon _Visible results_ (eye) located to the right of each session. By default the results are hidden until the teacher makes them visible.
* If the results of a session are hidden (crossed out eye), the student will not be able to see any information about his/her outcome in that session, regardless of the current visibility settings of exam results. It is highly recommended to keep the results hidden at least while there is an exam session that has not yet finished.
* If the results of a session are visible (eye), the student will see more or less information according to the current visibility settings of exam results.

If you are a **teacher**, you can see the results of each student by clicking on the icon _Results_ (trophy symbol). Then select the students whose results you want to see, and click on the **See results** button. A first list will appear where you can change the selection of exams, and a second list with all the results for the selected exams. You can see the details of each result by clicking on the icon _Result_ (on the right side of each row).

If you are a **student**, you can see your results by clicking on the icon _Results_ (trophy symbol). A list will appear with the results in the selected exams. You can see the details of each result by clicking on the _Result_ icon (on the right side of each row) if the teacher has allowed it.