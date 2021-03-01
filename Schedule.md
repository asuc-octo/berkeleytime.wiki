#DEPRECATED REFER TO NEW SCHEDULE PAGE HERE: https://github.com/asuc-octo/berkeleytime/wiki/New-Schedule
-------

[schedule(request)](http://pastebin.com/yJtjLzhv)

Takes a request, and renders to `schedule/schedule.html`, with context_dictionary with the following keys:

`semesters`: (Array) A list of objects, representing semesters, with display `value`, `semester`, and `year`.

Show the above semesters on the first left-column of `schedule/schedule.html`.

-------

[user_schedules(request)](http://pastebin.com/5CRy7w0Q)

Takes a request, and returns a JSON, a list of all schedules by `request.user` with the following keys:

`semester`: (String) The semester the schedule was created for (ie. spring, fall, summer)

`year`: (String) The year the schedule was created for (ie. 2013, 2014)

`main`: (Boolean) True if this schedule is the primary (shared) schedule for `request.user`.

`id`: (Integer) The database id of the schedule

`name`: (String) The saved name set by `request.user` when the schedule was created

`courses`: (Array) A list of course objects with the following keys: `id, title, course_number, abbreviation, latest_open_seats, rating_average, workload_average, grade_average`

-------

[course_search(request, semester, year)](http://pastebin.com/UNa4FBKh)

Takes a request, and returns a JSON, a list of all course objects matching the given semester and year with the following keys:

`id, title, course_number, abbreviation, latest_open_seats, rating_average, workload_average, grade_average`

-------

[playlist_search(request, semester, year)](http://pastebin.com/sCShUPVs)

Takes a request, and returns a JSON, a list of all custom playlist objects by `request.user` with the following keys:

`name`: (String) The saved name set by `request.user` when the playlist was created

`courses`: (Array) A list of all course objects in the playlist matching the given semester and year with the following keys: `id, title, course_number, abbreviation, latest_open_seats, rating_average, workload_average, grade_average`

-------

[friend_search(request)](http://pastebin.com/F6E4Ckq4)

Pass string `query` to POST['query']

Pass string `semester` to POST['semester']

Pass string `year` to POST['year']

Takes a request and a query (String), and returns a JSON, a list of all friend schedule objects with the following keys:

`name`: (String) The name of `request.user`'s friend.

`courses`: (Array) A list of course objects in the friend's main schedule with the following keys: `id, title, course_number, abbreviation, latest_open_seats, rating_average, workload_average, grade_average`

---------

# User Experience

The layout of the scheduling page, is one column on the left, which takes up 1/3 of the screen, and an empty schedule that takes up 2/3 of the page. When the user first navigates to `/schedule/` the site looks like [this](http://www.asciiflow.com/#Draw3109845360201754142/1914223923). The left has a list of his schedules, the right is initially empty, but when the user clicks on a schedule, it shows the schedule. Above each schedule, there is an `Edit` and `Delete` button. If the user presses the `Edit` button, the left column automatically transitions to [this](http://www.asciiflow.com/#4028486178328777877/1660564055). 

If the user does not have any schedules, the `/schedule/` page automatically links to the same page. If the user clicks on `New Schedule` it also links to the same page. Note this page does not reload when you press `New Schedule` or `Edit`, simply the left column transitions.

###__Schedule Edit and Create Page__

1. On the top of the left column, there is a search bar, which allows users to search through courses, playlists, and friends (see Search Bar).
2. Once the user searches, the page looks like [this](http://www.asciiflow.com/#4152532655425570049/904963686). Each course set contains the title, and also the letter average off to the side (same as in catalog). He/She then clicks on a class, the back of the Course Card comes up. The user is then able to select a series of sections (ie. select All), and press the `Add` button on the bottom. The course then appears on his left column. If the user clicks on that course again, he can either press X to delete it from his schedule, or click it, the course card will come up again, and he can change sections, etc.
3. If the user clicks on the search bar and starts typing again, the courses in his schedule are replaced with the search query results. To differentiate, there's a horizontal bar in the column that says `Returning Query for: 'CHE ` with an X to cancel the query.
4. Once a course is in the list, the right (2/3) portion, has an semi-opaque overlay, which has the button `	Generate Schedule`, with some options. The page then looks like [this](http://www.asciiflow.com/#Draw579992380507502917/1856113243). The options are as follows: `Minimize Gaps`, `Non-Overlapping`, `Morning`, `Noon`, `Evening`, or something to this effect.
5. When the user clicks on `Generate Schedule`, send an POST request back to `/schedule/generate/` where the data is a string of the following form [this form](http://pastebin.com/mb7QNPKA). It will be unstringfy-ed in the backend with simplejson.

6. Django will automatically return the top 25 schedules which satisfy the user query. If the user selects a query which does not return any valid schedules, an error message is returned of this [form](http://pastebin.com/0gjjMDHL).

If successful, Django will return a blank HTML with the schedule format rendered (but no classes on it). It will also return a JSON with all possible sections for all selected classes (even if they're not in the schedule). 

FORMAT: http://pastebin.com/uy1XXcPa

WITH REAL DATA: http://pastebin.com/KbN7PQNx

^ There is a bug in here: final_start and final_end should also be strings not datetime objects, of the following format `'05/14/2013-11:30'`

RAW WITH REAL DATA (unformatted): http://pastebin.com/r7HDC0MH

(time are in the same format as for data)

There will also be a JSON that is a list of each schedule: FORMAT: http://pastebin.com/XgK8Zxcb



7. If the user clicks on a section, all possible other sections are shown in the current schedule. The user can hoover over other sections and the left column will show information about the section (ie. map, friends in that section, etc). If the user clicks on that section, the schedule will switch to that section.
8. The user can alternatively press `Regenerate` or add more sections, both of which will bring up the semi-opaque `Generate` bar at the top. 
9. The user can also click the `Save` button, which will prompt the user to give a name to his/her schedule, choose whether they want this to be the main schedule, and send an AJAX request to `/schedule/save/<schedule_name>/<schedule>/` where `<schedule>` is a schedule string of the prescribed above.
10. Once the schedule is saved, the user is prompted to navigate to the schedule home page, share the schedule on facebook, etc

### Search Bar


__Standard Search__

`Arts` returns all courses, which contain the characters `Arts` (ie. Art 8, Practice of Art 10, etc)

`1A` returns all courses which contain the characters `1A` (ie. CHEM 1A)


__Time and Locations__


`@Dwinelle` returns a list of courses where at least one of its primary sections is located at Dwinelle.

`@1` returns a list of courses where at least one of its primary sections starts at 1PM.

__Playlist and Friends__

`#Yuxin` returns a list of courses that are in Yuxin's main schedule.

`#Arts and Literature` returns a list of courses that are in the Arts and Literature breadth.

`#Arts`	 returns a list of courses that are in the Arts and Literature breadth, and the Arts playlist.

Since the search bar supports different search methodologies, if the user's search returns courses in multiple categories, separate the courses into these respective categories, and have a header between each. Such that, searching for:

`#Kevin` returns a list of courses that are in `Kevin Lee` and `Kevin Tan`'s schedule separated by `[Friend: Kevin Lee ]`, etc.

# Changing Sections

Rules for changing sections are as follows:

When a person clicks on a section, it shows all the sections that person can switch to. Each section has a `related` field. IF AND ONLY IF the section is not a primary section (ie. `section.course.primary_kind != section.kind`), the related field points to what other section MUST be taken with that section. 

####Courses of TYPE 1 have empty related fields for all sections.
####Courses of TYPE 2 have related fields between secondary sections.
CS61A Lecture1 with id=1.

CS61A Lecture2 with id=2.

CS61A Lab 001 with id=3, related=[4] //since 4 is a MUST if you take 3 (no choice)

CS61A Dis 101 with id=4, related=[3]

####Courses of TYPE 3 have related fields between secondary sections, and to lectures.
PHYSICS 7A Lecture1 with id=1

PHYSICS 7A Lecture2 with id=2

PHYSICS 7A Lab 001 with id=3, related=[4,1] //since 4 is a MUST if you take 3, lecture1 is also a MUST

PHYSICS 7A Dis 101 with id=4, related=[3,1]

There are 3 times of classes, MUSIC 26AC, CS61A, and PHYSICS 7A. The rules are as follows:

### TYPE 1
In `Music 26AC` (TYPE 1), all that is required is that a person attends a section of every type. For instance, a person must take exactly one discussion and one lecture. But he can go to any lecture and any discussion. More formally:

a. If user clicks section `a` with type `X`, it shows all other sections with type `X`. If the user clicks another section `b` with type `X`, it switches to that section.

### TYPE 2
In `CS 61A` (TYPE 2), we require that a person attend a section of every type as above. However, if he attends a lab 001, he must attend discussion 101. More formally:

a. If user clicks section `a` with type `X`, and `X == a.course.primary_kind`, show all other sections of type `X`. If the user clicks another primary kind (ie. presses Lecture 2), the schedule is still legitimate, so don't do anything.

b. If user clicks section `a` with type `Y`, and `Y != a.course.primary_kind`, its a secondary section. Show all other sections of type `Y`.  If the user clicks on another section `b` that is of type `Y`, automatically remove all sections in `a.related`, and add all sections in `b.related`. If the user switches from Lab 1 to Lab 2, we must switch his Discussion from 1 to 2. 

### TYPE 3
In `Physics 7A` (TYPE 3), we require that a person attend a section of every type as above. If he attends a lab 001, he must attend discussion 101. If he attends lab 001, there is some lecture he must attend. He does not get a choice of lectures! More formally:

a. If user clicks section `a` with type `X`, and `X == a.course.primary_kind`, show all other sections of type `X`. If the user clicks another primary kind (ie. presses Lecture 2): <SPECIAL ACTION HERE> Show all secondary sections in `b.related` of a single type on the schedule. Prompt the user to select another section that is in `b.related`.

In other words, if the user currently has Lec1, Dis1, and Lab1. He selects another primary section Lec2. We must also change his discussion and lab! Once he's clicked on another primary section, show a unique kind from `Lec2.related`, for instance show all the discussions OR labs (not both). Once he picks a discussion, that `discussion.related` will contain the lecture and some lab. Assign his lab to that lab.

b. If user clicks section `a` with type `Y`, and `Y != a.course.primary_kind`, its a secondary section. Show all other sections of type `Y`.  If the user clicks on another section `b` that is of type `Y`, automatically remove all sections in `a.related`, and add all sections in `b.related`. If the user switches from Lab 1 to Lab 2, we must switch his Discussion from 1 to 2. 