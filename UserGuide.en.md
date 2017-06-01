[**English**](UserGuide.en) | [Español](UserGuide.es)

# SWAD user guide

## Hierarchical organization

SWAD can accommodate in a single platform one, several or even thousands of educational institutions. To do this, it uses the following hierarchical structure:

* System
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
4. _Non-editing teacher_: Teacher in current course without permission to edit 
5. _Teacher_: Teacher in current course with permission to edit 
6. _Degree admin_: Administrator of the current degree
7. _Centre admin_: Administrator of the current centre
8. _Institution admin_: Administrator of the current institution
9. _System admin_: System administrator (also known as superuser)

## Tabs and options inside tabs

The functionalities of the SWAD platform are organized in several groups or **tabs**.

Each of the tabs contains several functionalities or **options**, described below. The options in a tab are organized as a menu with icons and text, which can be displayed in a row at the top of the tab or in a column on the left side of the tab, depending on your [preferences](PROFILE.Preferences.en#menu).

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

* [search](Search.en) institutions, centres, degrees, courses, users and documents
* listing and editing [countries](SYSTEM.Countries.en)
* list of [pending institutions, centres, degrees and courses](SYSTEM.Hierarchy.en#pending)
* removing [old unused courses](SYSTEM.Hierarchy.en#eliminate-old-courses)
* listing and editing [banners](SYSTEM.Banners.en)
* listing and editing [system links](SYSTEM.Links.en)
* listing and editing [plugins](http://openswad.org/ws/)
* academic [calendar](Calendar.en)

## COUNTRY

Management of institutions of the selected country:

* [search](Search.en) institutions, centres, degrees, courses, users and documents
* [information](COUNTRY.Information.en) about the selected country
* listing and editing [institutions](COUNTRY.Institutions.en) of the selected country
* academic [calendar](Calendar.en)

## INSTITUTION

Management of centres of the selected institution:

* [search](Search.en) institutions, centres, degrees, courses, users and documents
* [information](INSTITUTION.Information.en) about the selected institution
* listing and editing [centres](INSTITUTION.Centres.en) of the selected institution
* listing and editing [departments](INSTITUTION.Departments.en) of the selected institution
* listing and editing [places](INSTITUTION.Places.en) (headquarters or campuses) of the selected institution
* listing and editing [holidays](INSTITUTION.Holidays.en) in the places of the selected institution
* academic [calendar](Calendar.en)

## CENTRE

Management of degrees of the selected centre:

* [search](Search.en) institutions, centres, degrees, courses, users and documents
* [information](CENTRE.Information.en) about the selected centre
* listing and editing [types of degrees](CENTRE.DegreeTypes.en)
* listing and editing [degrees](CENTRE.Degrees.en) of the selected centre
* academic [calendar](Calendar.en)

## DEGREE

Management of courses of the selected degree:

* [search](Search.en) institutions, centres, degrees, courses, users and documents
* [information](DEGREE.Information.en) about the selected degree
* listing and editing [courses](DEGREE.Courses.en) of the selected degree
* academic [calendar](Calendar.en)

## COURSE

Information and documentation of the selected course:

* [search](Search.en) institutions, centres, degrees, courses, users and documents
* [information](COURSE.Information.en) about the selected course
* [teaching guide](COURSE.Guide.en) of the course
* [syllabus](COURSE.Syllabus.en) of lectures and practicals
* [bibliography](COURSE.Bibliography.en)
* [FAQ (Frequently Asked Questions)](COURSE.FAQ.en)
* [links](COURSE.Links.en)
* [class timetable](COURSE.Timetable.en)
* academic [calendar](Calendar.en)

## ASSESSMENT

Evaluation of students in the selected course:

* information on the [assessment system](ASSESSMENT.System.en)
* [assignments](ASSESSMENT.Assignments.en)
* [self-assessment tests](ASSESSMENT.Tests.en)
* [surveys](ASSESSMENT.Surveys.en)
* [exam announcements](ASSESSMENT.Announcements.en)
* [student record card in the course](USERS.Students.en#course-record-card)

## FILES

Uploading/downloading and management of files:

* [documents](FILES.Documents.en) (notes, presentations, problems,...)
* [private files](FILES.Private.en) (only for teachers)
* [shared files](FILES.Shared.en) between students and teachers
* [uploading assignments and other works](FILES.Homework.en#for-students)
* [review of assignments and other works](FILES.Homework.en#for-teachers) submitted by students
* individualized [marks](FILES.Marks.en)

## USERS

Information and management of groups and users:

* enrolment in [groups](USERS.Groups.en)
* management of [types of groups and groups](USERS.Groups.en#create-groups)
* list and record cards of [students](USERS.Students.en)
    * editing fields of [custom record cards](USERS.Students.en#record-cards)
* list, record cards and scheduling of office hours of [teachers](USERS.Teachers.en)
* [others](USERS.Others.en): administrators and guests
    * list of [administrators](USERS.Administrators.en)
    * list and record cards of [guests](USERS.Guests.en)
    * list of [duplicate users](USERS.Duplicates.en)
* [user administration](USERS.Administration.en)
* [attendance control](USERS.Attendance.en)
* enrolment requests
    * [sign up](USERS.SignUp.en)
    * management of [enrolment requests](USERS.Requests.en)
* list of [connected users](USERS.Connected.en)
    * [last clicks in real time](USERS.Connected.en#last-clicks)

## SOCIAL

Social network, forums, chat:

* [timeline](SOCIAL.Timeline.en) (social network timeline)
* users' [public profiles](SOCIAL.Profiles.en)
* [discussion forums](SOCIAL.Forums.en)
* chat

## MESSAGES

Communication between users:

* event [notifications](MESSAGES.Notifications.en) to users
* listing and editing [email domains allowed for notifications](MESSAGES.Domains.en)
* [global announcements](MESSAGES.Announcements.en)
* course [notices](MESSAGES.Notices.en)
* internal web messaging between users of the platform
    * [write message](MESSAGES.Write.en)
    * [messages received](MESSAGES.Received.en)
    * [messages sent](MESSAGES.Sent.en)
* [email](MESSAGES.Email.en) to students

## STATS

Statistics and monitoring of visits:

* big [figures](STATS.Figures.en) (system utilization)
* [stats on degrees](STATS.Degrees.en)
* [course indicators](STATS.Indicators.en)
* [course access statistics](STATS.Visits.en#visits-to-course)
    * query by user, date, time, action,...
    * detailed list of access
* [global access statistics](STATS.Visits.en#global-visits)
    * query by user, date, time, action, degree, course,...
    * [last clicks in real time](USERS.Connected.en#last-clicks)
* [report of use](STATS.Report.en)
* [frequent actions](STATS.Frequent.en)

## PROFILE

Personal information of the user identified:

* [sign up](PROFILE.SignUp.en)
* [log in](PROFILE.LogIn.en)
* [changing role and log out](PROFILE.Session.en)
* [list of courses](PROFILE.Courses.en) of the user
* [timetable](PROFILE.Timetable.en)
* [agenda](PROFILE.Agenda.en)
* [account](PROFILE.Account.en) data (nickname, email, ID, [password](PROFILE.Password.en))
* [record card](PROFILE.Record.en) with personal data
* [institution, centre and department](PROFILE.Institution.en)
* [webs and social networks](PROFILE.Webs.en)
* [photo](PROFILE.Photo.en)
* personal [preferences](PROFILE.Preferences.en)
* [briefcase](PROFILE.Briefcase.en) (personal virtual drive)