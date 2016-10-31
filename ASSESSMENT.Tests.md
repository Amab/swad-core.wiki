# Taking an exam

This feature generates and evaluates a test exam with random questions drawn from the database of questions created by the teachers of the course. This is one of the services most valued by students, allowing them to self-assess and get to exams with more confidence.

There are currently **six types of answers**:
* Integer number
* Real number
* True / False
* Unique choice among several options
* Multiple choice among several options
* Text

Initially, the student must choose:
* Tags (descriptors or subjects) associated to test questions
* Types of answers
* Number of questions

SWAD choose random questions from the chosen tags and presents an exam to the student. SWAD incorporates a mechanism to prevent students repeating again and again the same test by pressing the back button of the browser. Once a student has answered a test and this has been evaluated, if he/she returns back to the previous page in the browser and try to reevaluate the same test, the action is denied.

Once the student have finished answering the exam, he/she can optionally activate "Allow teachers to consult this exam" (if so, teachers can see the results and details of the exam). Finally, the student must click "**Done; assess exam**" for the test to be corrected and stored.

Teachers can see students exams by clicking on "**Results tests**". After selecting students, a list will appear with all exams and the teacher can examine the results and details of only those exams that the student has marked with "Allow teachers to consult this exam".

## Feedback

Once completed the test, the student may receive feedback on his/her answers and the correct answers. Teachers can choose from **five types of feedback** for the student:
* No feedback
* _Little_: only the total score of the test is shown
* _Medium_: the score of each question is shown, but not the correct answer
* _High_: the correct answer is displayed on each question
* _Maximum_: show feedback text

## Grade calculation

For the types of answers T / F, single choice and multiple choice, the rating calculation aims the student to obtain a 0 score when choosing random answers. For a given question, if _N_ is the number of answers (SWAD forces _N_ >= 2), _T_ the number of answers declared as true by the teacher (SWAD forces _T_ >= 1), _F_ the number of answers declared false (_F_ = _N_ - _T_), _H_ the number of hits or correct answers by the student and _E_ the number of errors, the expressions used to calculate the score or result _R_ of the question are:
* If 0 < T < N
    * _R_ = _H_/_T_ - _E_/(_N_ - _T_) = _H_/_T_ - _E_/_F_
    * In true / false answers, _T_ = 1 and _N_ = 2, so _R_ = _H_ - _E_
    * In unique choice answers, _T_ = 1 and _N_ >= 2, so _R_ = _H_ - _E_/(_N_ - 1) 
* If T = N (all answers are true, only possible in multiple choice answers)
    * _R_ = _H_/_N_ = _H_/_T_

# Editing test questions

## Writing a new question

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

## Editing questions previously written

By clicking on _Edit_ icon on the top left corner of the box, a form appears in which the teacher chooses what questions he/she wants to edit. The form allows you to choose the tags included in the questions, the types of answers and a range of dates in which they were published.

By clicking on "Show questions" button, a list appears. The teacher can **delete** or **re-edit** (change) any of the questions from the list by clicking on the corresponding icons. In the case of unique or multiple choice answer, you are also allowed to choose whether to **shuffle** the order of the answers.

By default, the questions are listed in alphabetical order by the stem. They can also be sorted by the number of times they have been answered, and by the mean score. The latter criterion allows the teacher to identify the difficulty of the questions or possible errors in the wording or the answers. For the average score, SWAD stored for each question the total score and the number of times it has been answered.

# Configuring tests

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
