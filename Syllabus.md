<dl class="dl-horizontal">
  <dt>Course</dt>          <dd>CSE 441 Game Programming</dd>
  <dt>School</dt>          <dd>CSUSB</dd>
  <dt>Quarter</dt>         <dd>Spring 2015</dd>
  <dt>Prerequisites</dt>   <dd>CSE 420 or instructor permission</dd>
  <dt>Class meetings</dt>  <dd>Tue/Thur 12:00 - 1:15 JB 146 (Lec)<br>Thu 1:30 - 3:20 JB 360 (Lab)</dd>
  <dt>Textbook</dt>        <dd>Various readings available for free on the Web</dd>
  <dt>Instructor</dt>      <dd>Dr. David Turner</dd>
  <dt>Email</dt>           <dd>dturner@csusb.edu</dd>
  <dt>Office hours</dt>    <dd>Mon 3:30 - 4:30, Tue 1:30 - 4:30 (JB 340)</dd>
  <dt>Course website</dt>  <dd><a href="http://github.com/csusbdt/441-2015/wiki">http://github.com/csusbdt/441-2015/wiki</a><dd>
  <dt>Grade Sheet</dt>     <dd><a href="https://docs.google.com/spreadsheets/d/1Elu48efkfB8ynfJH0bJeuqpydCIMs5-_rRqjdAU26h4/pubhtml?gid=1&single=true">grade sheet</a></dd>
</dl>

## Course Format

I will present course topics in lecture.  I will give quizzes and a final exam to assess your learning on course topics.  The lab periods will be used for activities that strengthen your understanding of the topics presented in lecture.

All required work is detailed in the course schedule, published on the Web. I will announced in class any changes to required work, points, deadlines and quiz dates.

You will maintain your work on assignments in a remote Git repository that I will set up for you. Only you and I will have access to your repository. I will evaluate your work by looking at your source code, building it and testing it.

All reading material is freely available on the Web. Your grade is based on the timely completion of a sequence of assignments, which is maintained on [the course website](http://github.com/csusbdt/441-2015/wiki).

You will maintain your work in a remote Git repository that I will set up for you. Only you and I will have access to your repository. I will evaluate your work by looking at your source code in addition to accessing your deployed application code from a browser.

## System Requirements

You can do all required work in this course using any of the three common operating systems: Windows, Mac OS X and Linux. All required software can be downloaded and installed for free.

## Course Goals

* Students will learn how to develop games for both desktop and mobile operating systems.
* Students will improve their programming abilities.
* Students will progress with one or more projects in their career portfolios.

## Learning Objectives

* Learn to use ajax and DOM manipulation to create single-page Web apps.
* Learn to develop Web-based mobile applications.
* Learn to develop server-side logic in Javascript using Node.js.
* Learn to use both documented-oriented and relational databases for server-side persistence.
* Learn to deploy mobile and desktop applications using scalable cloud computing services.
* Learn to code defensively to avoid common security problems.

## Rationale

This course teaches you how to create HTML5 games.
I chose this focus for the following reasons:

* HTML5 games is a niche market that is just starting to open up.
* Learning Javascript will increase student employability because it is a language widely used throughout the tech industry.

Here are two recent business articles that discuss HTML5 games.

* [Article on marketing HTML5 games](http://www.photonstorm.com/game-development/business/insert-coin-to-continue-the-html5-game-sponsorship-market)
* [Buy and sell HTML5 game licenses](http://www.marketjs.com/)

This course covers the use of the [Phaser](https://github.com/photonstorm/phaser) library.
I chose Phaser for the following reasons.

* The developers of Phaser are focused on mobile browser support as their priority target platform.
* Phaser is being actively developed.
* The documentation and example code are good.
* It's under the MIT open source license.

## Desktop version

It is possible to wrap an HTML5 game into a desktop application.
One approach is to use the open source project [node-webkit](https://github.com/rogerwang/node-webkit).
But we will not cover this in this course.

## How to submit work

In general, each assignment in the course will correspond to a folder in your git repository.
You submit work by pushing this assignment folder into your remote Git repository
and then sending me an email to let me know you are submitting the assignment.

I will keep track of your progress in this course with a 
[grade sheet](https://docs.google.com/spreadsheet/pub?key=0Aq3la2PXzB0YdE1jZWVPNVVSQWlQdzhwdHUxaGlOVUE&single=true&gid=1&output=html),
which has a public view that you can check to see your progress.


## Labs/Assignments

In this course, you will complete a sequence of assignments. The assignments involve research, programming and problem solving.

Programs that are incorrect or do not solve the stated problem will lose some or all points.

Work that is submitted late will lose some or all points.

Source code that is copied from outside sources without mention of its source will be considered plagiarism.
Source code taken from outside sources needs to be commented to show from where the code was obtained.
Not all source code taken from outside sources -- even when described as such -- will be accepted
as fulfilling the requirements of an assignment because it may defeat the purpose of the assignment,
which is to develop programming skills.  If in doubt, check with the instructor
whether using an particular outside piece of code is acceptable for the assignment. 

Writing a program to produce required behavior is not good enough for a full score in this class; you must also write code that is readable by humans.  Program readability is important because real ­world programs are read over and over again in the process of fixing bugs and adding new functionality.  Program readability will be evaluated according to the following set of criteria.


| Criterion | Description |
|-----------|-------------|
| Cleanliness | Have unnecessary variables and logic been removed from the code? |
| Logical indentation | Does indentation show logical structure? |
| Consistent indentation | Does indentation follow a consistent policy? |
| Portable indentation | If tabs are used for indentation, are they used everywhere instead of spaces? <br><br> Keep in mind that tabs display differently in different viewing and editing tools.  This is a problem if you mix spaces with tabs to achieve indentation.  If you use tabs, then make sure that you do not use spaces anywhere in your code to achieve indentation. |
| Logical spacing | Does spacing show logical structure? |
| Consistent spacing | Does spacing follow a consistent policy? |
| Expressive and clear naming | Do variables, functions and classes have names that clearly express their purpose in the program? |
| Clear responsibilities | Are responsibilities of functions and classes clear and consistent with their names? Is the code structured to avoid reliance on side effects produced by functions? |
| Necessary comments | Are comments included when needed? |
| Unnecessary comments | Are superfluous comments omitted? |
| Spelling | Are user-defined identifiers free of spelling errors? Are comments and other documentation free of spelling and grammatical errors? |
| Nonredundant | When 2 or more places inside a program need to perform the same activity, is that activity defined as a function and called as such from where it is needed? |
| Robust to changes | Does the code avoid breakage problems when modified. For example, the following code is not robust to changes. <br><code>var s = 'hello';</code><br><code>print 'The length of the string is ' + 5;</code><br>This should be rewritten as follows.<br><code>var s = 'hello';</code><br><code>print "The length of the string is " + s.length;</code> |
| Organization | Is source code well organized into files and folders? |

Keep in mind that tabs display differently in different viewing and editing tools.  This is a problem if you mix spaces with tabs to achieve indentation.  If you use tabs, then make sure that you do not use spaces anywhere in your code to achieve indentation.

## How to submit work

In general, each assignment in the course will correspond to a folder in your git repository.
You submit work by pushing this assignment folder into your remote Git repository
and then sending me an email to let me know you are submitting the assignment.
After you submit work on an assignment for evaluation, I am willing to discuss with you the reasons for the
score you receive, but I will not accept additional work in order to improve your score on the assignment.

## Plagiarism

You should do the coding assignments on your own without copying code from other students or outside sources. If you see a situation where you think it is OK to embed the work of another in your program, than include a note in your source code that identifies the source of the code and send me an email to check whether this is acceptable for the purpose of completing an assignment.

## Grading

Your score will be computed by dividing the total of all points earned by the total possible points. The following scale will be used to assign a letter grade. 

| Percent  | Grade |
|----------|:-----:|
| 94 - 100 |   A   |
| 90 - 92  |   A-  |
| 87 - 89  |   B+  |
| 83 - 86  |   B   |
| 80 - 82  |   B-  |
| 77 - 79  |   C+  |
| 74 - 76  |   C   |
| 70 - 73  |   C-  |
| 67 - 69  |   D+  |
| 63 - 66  |   D   |
| 60 - 62  |   D-  |
|  0 - 59  |   F   |

## Students with Disabilities

If you are in need of an accommodation for a disability in order to participate in this class, please let me know as soon as possible, and also contact Services to Students with Disabilities at UH-183, (909)537-5238. You are advised to establish a buddy system and alternate in the class if you require assistance in the event of an emergency. Individuals with disabilities should prepare for an emergency ahead of time by instructing a classmate and the instructor.

## Academic Regulations and Procedures

See the CSUSB Bulletin of Courses for the University's policies on course withdrawal, cheating, and plagiarism.

## Computer Science and Engineering Club

The [Computer Science and Engineering Club](http://cse-club.com/) is a student-run organization that uses a combination of email and campus meetings to plan events, ask and answer technical questions, post job and internship openings, and discuss other topics of interest to computing majors at CSUSB. Club­-sponsored events include seminars, workshops, tutoring and fun activities.