# SWAD user guide

## Hierarchical organization

SWAD can accommodate in a single platform one, several or even thousands of educational institutions. To do this, it uses the following hierarchical structure:

* Sistema
* Countries
* Institutions (universities, academies, organizations, companies,...)
* Centres (faculties, schools, buildings,...)
* Degrees (degrees, masters,...)
* Courses (subjects)
* Group types (lectures, practicals, seminars,...)
* Groups (A, B, morning, afternoon,...)

The central element of this hierarchy is the course, which can register several teachers and students.

## Roles

Each user has a role of student or teacher at each of the courses in which he/she is enrolled. In addition, some users may be administrators.

These are all available roles:

0. _Unknown_: User not logged in
1. _Guest_: User not belonging to any course
2. _Visitor_: Student or teacher in other courses but not belonging to the current course
3. _Student_: Student in current course
4. _Teacher_: Teacher in current course
5. _Degree admin_: Administrator of the current degree
6. _Centre admin_: Administrator of the current centre
7. _Institution admin_: Administrator of the current institution
8. _System admin_: System administrator (also known as superuser)

## Tabs and options inside tabs

The functionalities of the SWAD platform are organized in several groups or **tabs**.

Each of the tabs contains several functionalities or **options**, described below. The options in a tab are organized as a menu with icons and text, which can be displayed in a row at the top of the tab or in a column on the left side of the tab, depending on your [preferences](PROFILE.Preferences#menu).

To reach an option, you must click on the corresponding tab and then on the option.

* First tab, one of the following 6:
    * [**SYSTEM**](#system): Global configuration and administration of countries
    * [**COUNTRY**](#country): Management of institutions of the selected country
    * [**INSTITUTION**](#institution): Management of centres of the selected institution
    * [**CENTRE**](#centre): Management of degrees of the selected centre
    * [**DEGREE**](#degree): Management of courses of the selected degree
    * [**COURSE**](#course): Information and documentation of the selected course
* Second tab:
    * [**ASSESSMENT**](#assessment): Evaluation of students in the selected course
* Third tab:
    * [**FILES**](#files): Uploading/downloading and management of files
* Fourth tab:
    * [**USERS**](#users): Information and management of groups and users
* Fifth tab:
    * [**SOCIAL**](#social): Social network, forums, chat
* Sixth tab:
    * [**MESSAGES**](#messages): Communication between users
* Seventh tab:
    * [**STATS**](#stats): Statistics and monitoring of visits
* Eighth tab:
    * [**PROFILE**](#profile): Personal information of the user identified

Each of the options in each tab is detailed below.

## SYSTEM

Global configuration and administration of countries:

* [search](Search) institutions, centres, degrees, courses, users and documents
* listing and editing [countries](SYSTEM.Countries)
* list of [pending institutions, centres, degrees and courses](SYSTEM.Hierarchy#pending)
* removing [old unused courses](SYSTEM.Hierarchy#eliminate-old-courses)
* listing and editing [banners](SYSTEM.Banners)
* listing and editing [system links](SYSTEM.Links)
* listing and editing [plugins](http://openswad.org/ws/)
* academic [calendar](Calendar)

## COUNTRY

Management of institutions of the selected country:

* [search](Search) institutions, centres, degrees, courses, users and documents
* [information](COUNTRY.Information) about the selected country
* listing and editing [institutions](COUNTRY.Institutions) of the selected country
* academic [calendar](Calendar)

## INSTITUTION

Management of centres of the selected institution:

* [search](Search) institutions, centres, degrees, courses, users and documents
* [information](INSTITUTION.Information) about the selected institution
* listing and editing [centres](INSTITUTION.Centres) of the selected institution
* listing and editing [departments](INSTITUTION.Departments) of the selected institution
* listing and editing [places](INSTITUTION.Places) (headquarters or campuses) of the selected institution
* listing and editing [holidays](INSTITUTION.Holidays) in the places of the selected institution
* academic [calendar](Calendar)

## CENTRE

Management of degrees of the selected centre:

* [search](Search) institutions, centres, degrees, courses, users and documents
* [information](CENTRE.Information) about the selected centre
* listing and editing [types of degrees](CENTRE.DegreeTypes)
* listing and editing [degrees](CENTRE.Degrees) of the selected centre
* academic [calendar](Calendar)

## DEGREE

Management of courses of the selected degree:

* [search](Search) institutions, centres, degrees, courses, users and documents
* [information](DEGREE.Information) about the selected degree
* listing and editing [courses](DEGREE.Courses) of the selected degree
* academic [calendar](Calendar)

## COURSE

Information and documentation of the selected course:

* [search](Search) institutions, centres, degrees, courses, users and documents
* [information](COURSE.Information) about the selected course
* [teaching guide](COURSE.Guide) of the course
* [syllabus](COURSE.Syllabus) of lectures and practicals
* [bibliography](COURSE.Bibliography)
* [FAQ (Frequently Asked Questions)](COURSE.FAQ)
* [links](COURSE.Links)
* [class timetable](COURSE.Timetable)
* academic [calendar](Calendar)

## ASSESSMENT

Evaluation of students in the selected course:

* information on the [assessment system](ASSESSMENT.System)
* [assignments](ASSESSMENT.Assignments)
* [self-assessment tests](ASSESSMENT.Tests)
* [exam announcements](ASSESSMENT.Announcements)
* [student record card in the course](USERS.Students#course-record-card)

## FILES

Uploading/downloading and management of files:

* [documents](FILES.Documents) (notes, presentations, problems,...)
* [private files](FILES.Private) (only for teachers)
* [shared files](FILES.Shared) between students and teachers
* [uploading assignments and other works](FILES.Homework#for-students)
* [review of assignments and other works](FILES.Homework#for-teachers) submitted by students
* individualized [marks](FILES.Marks)

## USERS

Information and management of groups and users:

* enrolment in [groups](USERS.Groups)
* management of [types of groups and groups](USERS.Groups#create-groups)
* list and record cards of [students](USERS.Students)
    * editing fields of [custom record cards](USERS.Students#record-cards)
* list, record cards and scheduling of office hours of [teachers](USERS.Teachers)
* [others](USERS.Others): administrators and guests
    * list of [administrators](USERS.Administrators)
    * list and record cards of [guests](USERS.Guests)
    * list of [duplicate users](USERS.Duplicates)
* [user administration](USERS.Administration)
* [attendance control](USERS.Attendance)
* enrolment requests
    * [sign up](USERS.SignUp)
    * management of [enrolment requests](USERS.Requests)
* list of [connected users](USERS.Connected)
    * [last clicks in real time](USERS.Connected#last-clicks)

## SOCIAL

Social network, forums, chat:

* [timeline](SOCIAL.Timeline) (social network timeline)
* users' [public profiles](SOCIAL.Profiles)
* [discussion forums](SOCIAL.Forums)
* chat

## MESSAGES

Communication between users:

* event [notifications](MESSAGES.Notifications) to users
* listing and editing [email domains allowed for notifications](MESSAGES.Domains)
* [global announcements](MESSAGES.Announcements)
* course [notices](MESSAGES.Notices)
* internal web messaging between users of the platform
    * [write message](MESSAGES.Write)
    * [messages received](MESSAGES.Received)
    * [messages sent](MESSAGES.Sent)
* [email](MESSAGES.Email) to students

## STATS

Statistics and monitoring of visits:

* [surveys](STATS.Surveys)
* big [figures](STATS.Figures) (system utilization)
* [stats on degrees](STATS.Degrees)
* [course indicators](STATS.Indicators)
* [course access statistics](STATS.Visits#visits-to-course)
    * query by user, date, time, action,...
    * detailed list of access
* [global access statistics](STATS.Visits#global-visits)
    * query by user, date, time, action, degree, course,...
    * [last clicks in real time](USERS.Connected#last-clicks)
* [report of use](STATS.Report)
* [frequent actions](STATS.Frequent)

## PROFILE

Personal information of the user identified:

* [sign up](PROFILE.SignUp)
* [log in](PROFILE.LogIn)
* [changing role and log out](PROFILE.Session)
* [list of courses](PROFILE.Courses) of the user
* [timetable](PROFILE.Timetable)
* [agenda](PROFILE.Agenda)
* [account](PROFILE.Account) data (nickname, email, ID, [password](PROFILE.Password))
* [record card](PROFILE.Record) with personal data
* [institution, centre and department](PROFILE.Institution)
* [webs and social networks](PROFILE.Webs)
* [photo](PROFILE.Photo)
* personal [preferences](PROFILE.Preferences)
* [briefcase](PROFILE.Briefcase) (personal virtual drive)
