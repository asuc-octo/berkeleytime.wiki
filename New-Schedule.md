We will keep three formats stored in the window.

1. __FORMAT 1__ is stored in an object called `STATE` with an internal data-structure with format [this](http://pastebin.com/LJs7qXbZ) an example. You have to still retrieve “datastore” entry for all courses even there is no scheduled sections since there’s an expectation that people will generate it. 

2. __FORMAT 2__ is stored in an object called `CHOICES` with an internal data-structure with format [this](http://pastebin.com/6nTYtDAW) an example. It is essentially a list of state-like objects (a list of schedules). 

3. __DATASTORE__ is an object called `DATASTORE` which keeps information about a course and __all__ of its sections for a given semester. [Here's](http://pastebin.com/vYiTwiJt) an example. It's basically a key-value cache we use so we don't have repeatedly load shit. 


# Berkeleytime Schedule Flow

## The user goes to `berkeleytime.com/schedule`.

__GET:__ `/schedule/`

__VIEW:__ `render(request)` returns schedule.html with list of semesters in template 


1. __Make a request__ to get all the semesters that a user has schedules for.

Note that we do _not_ load the datastore yet. We want to keep it as small as possible, and maintaining it between more than one semester will mean many more classes and much more data to store.

##The user clicks on a semester.
1. If the datastore has already been created, clear it. If it has not been created yet, create it. __JAVASCRIPT:__ 

       schedule.datastore.clearOrCreate()

2. Make a request to get the user's schedules _for that semester_. The *only* data we need from this request is the name of the schedule, the names of the courses in it, and the ID of each schedule. 

__GET:__ `/schedule/semester_schedules` (semester, year)

__VIEW:__ `schedules_by_semester(request)` returns a JSON of [this format](http://pastebin.com/j1ULjDuB).

3. __Options__: the user clicks back (see "The user goes to berkeleytime.com/schedule"), the user has schedules for the semester already, or the user has no schedules for this semester yet. (The list of semesters should already be in the template).


###The user has schedules already
1. Load the relevant information about those schedules into the left column. From the previous request. 



        schedule.loadSemesterSchedules(semester, year) {
    	    //make request to get schedules for semester
        }

2. __Options__: the user clicks "Create Schedule", or the user clicks on a schedule.


####The user clicks on a schedule
1. __Make a request__ to send up the schedule in __FORMAT 1__.

__GET__ `/schedule/schedule` (schedule_id)

__VIEW__ `schedule(request)` returns a JSON of the current state of Format 1.

2. Store __FORMAT 1__ in the window. (schedule.current_schedule)

        state.store(newState) {
        	//stores format1 in schedule.state dictionary
        }

3. __Options__: Either the schedule has been generated already, or the user has not generated the schedule yet. This is stored as a flag in the database and we can check for it when we make the request.

####The schedule has been generated
1. For all courses not in the data store, __send a request__ and get them at once.

__GET__ `/schedule/courses` (course_ids) [as a comma separated string (ie. "3,4")]

__VIEW__ `courses(request)` returns a JSON of format __datastoreEntry__ (the datastoreEntry has data about all sections of a course)

2. When all the data is in the datastore, render the schedule.

        grid.addSchedule(schedule, datastore)

3. At this point the user has __main options__.

####The schedule has not been generated yet
1. We know its has never been generated if __there are no section_ids in the `scheduled` key for any course__.
2. If so, don't render a grid yet.
3. For each course that’s not in the datastore, __send a request__ and add it. Send all courses you need at once (as per above). 

__GET__ `/schedule/courses` (course_ids) [as a comma separated string (ie. "3,4")]

__VIEW__ `courses(request)` returns a JSON of format __datastoreEntry__ (the datastoreEntry has data about all sections of a course)

        schedule.datastore.ensure(courseIDs) {
            // go through all the courseIDs (a list) and check if they exist in the datastore
            // if not, make a request with the IDs joined in a string separated by commas
        }

        schedule.datastore.create(courseIDs) {
            // actually send the request
        }
        
        schedule.datastore.courseLookup(courseID) {
            // returns only course information
            // returns null if the course is not in the datastore
        }
        
        schedule.renderCourses(courseDatastoreObjects) {
        	// takes list of courseDatastoreObjects
        	// courseDatastoreObject has ONLY information about the course ie.
        	// [{abbreviation: "...", course_number: "…"}, {…}, {…}]
			// for each courseDatastore object, calls `catalog.courseJSONtoHTML` which 
			// returns raw HTML string for each course, with proper display constants then render to left column 
        }

        
4. The user has __main options__ at this point.

###The user has no schedules
1. They click on "create a new schedule".
2. Create an empty __FORMAT 1__

        state.create() {
            // creates a new format1 and stores it to schedule.state
            // deletes the old one if there is one
        }
        
3. Show an empty grid (or a helpful message).

        grid.renderEmpty()
       
4. Now the user has the __main options__.

##Main Options
1. There are four. "Add class", "Generate", "Switch sections via course box", and "Switch sections via schedule". Obviously the last two are not available if a schedule has not been generated yet.

###ADD CLASS
1. Show the `courseBox` for that class.

        courseBox.initCourseBox("sections", courseID)
        
2. The user selects what sections they want, etc.
3. The user clicks "add to schedule".

        courseBox.getSelectedSections() {
            // returns array of selected section ids
        }
        
4. If the course in question is not in the datastore, __make a request__ and store it.

        schedule.datastore.ensure(courseIDs) {
            //call this function with array of 1 course
        }

5. On success, update __FORMAT 1__ with the new course, and selected sections.

        state.update(courseID, sectionIDs) {
            // if the courseID exists in the state, replace
            // current sectionIDs with new sectionIDs
            // else creates entry with courseID and sectionIDs
        }

6. Send a POST request to add the course to the selected schedule (make the schedule object if it doesn't exist yet). Make sure to set the schedule as not generated yet in the database.

__POST:__ `schedule/new_schedule` (main, name) Creates a new schedule and returns the id of the created schedule. 

__VIEW:__ `new_schedule(request)`

__POST:__`schedule/course` (schedule_id, course_id, section_ids) 
Adds (or updates) the course and its corresponding section ids to schedule, as ungenerated and selected respectively

__VIEW:__ `course(request)`

6. Add the course to the HTML of the left column.
7. We're done with adding the class, the user now has the __main options__.

###CLICK GENERATE

1. Options are determined a popup that comes up when you click on "options" next to "Generate".

        berkeleytimeBox.show()
        berkeleytimeBox.getOptions() --not finalized
        schedule.generateSchedules(state.get())
        
2. __Send a POST request__ with the config options and the data we have stored in __FORMAT 1__.

__POST:__ `/schedule/generate/` ([all the options], state[stringified])

__VIEW:__ `generate(request)`

3. The backend receives the data, runs the algorithm, and spits out the results in __FORMAT 2__.
4. Keep __FORMAT 1__ stored in the window. Store __FORMAT 2__ in the window (if it's already there, overwrite it).

        choices.store(choices)

5. Render a list of schedules.

        grid.renderSchedules(choices.get())

5. Users can cycle through schedules.

        grid.renderNext() {
            choices.next()
            // or
            choices.previous()
            
            grid.clear()
            grid.addSchedule(choices.current(), datastore)
        }
        
        grid.renderPrevious()


6. __Options__: the user clicks back (to list of schedules for given semester), or the user clicks save, or the user has any of the __main options__.

####The user clicks back (or they try to close the window) (fancy shit in javascript)
1. "Do you want to save this schedule?" in a BERKELEYTIME BOX

        berkeleytimeBox.show()

2. If yes, see "The user clicks save." If no, see "The user has schedules already."

####The user clicks save
1. Switch __FORMAT 1__ to be the currently selected schedule from __FORMAT 2__. (We save FORMAT 2 to the SCHEDULED part of FORMAT 1).

        state.captureChoice(choices.current()) {
            // passes choices.current (one element of FORMAT 2) down to the backend
            // if the request succeeds, updates state with new course 
            // and sections from the choice passed down
            state.updateByChoice(choices.current())
            // if the request fails, do nothing because we still want the previous state
        }

2. __Send a post reqest__ with the schedule from __FORMAT 1__ (jsonified string, minus "selected" sections, aka one element from __FORMAT 2__) to save the schedule.

__POST:__ `schedule/save` (choice)

__VIEW:__ `save_schedule` Returns success if the schedule was saved, error if not.

3. Render the new schedule.

        grid.clear()
        grid.addSchedule()

4. The user now has __main options__.

###UPDATE SECTIONS VIA COURSE CARD
1. The user clicks on the class ON THE LEFT COLUMN. 
2. Pop up a Berkeleytime Box with sections.

        courseBox.initCourseBox("sections", courseID)

3. "Save to schedule" clicked.

        state.capture() {
            // takes a snapshot of the currently selected courses
            // (updated for the new options which were just picked)
            // sends a state with those options down to the backend
            // but DOESN'T change the currently stored state
            // if the request is successful, store the snapshot as the new state
            // if the state is not successful, don't do anything and keep the old state
        }

4. Send back format 1 to save. (POST to /schedule/update_course/ with schedule_id, course_id, new section_ids - this returns a JSON of updated FORMAT 1).

__POST:__ `/schedule/course/` (see above)

__VIEW:__ `course(request)` (see above)

5. On success, update __FORMAT 1__ (selected part) with the new sections as part of `state.capture()`.

6. Don't do anything else until they click generate.

###UPDATE SECTIONS VIA GRID
1. They click on a section
2. The screen grays out and they pick another section.

        grid.showSectionOptions(courseID) {
        	schedule.datastore.getSectionsByCourseID(courseID)
        	// for each section in the related sectionIDs
            schedule.datastore.sectionLookup()
            // gray out the screen, etc
            choices.updateCurrent(newSectionIDs)
        }

3. Update __FORMAT 2__ as part of `choices.updateCurrent`.

####schedule
		schedule.loadSemesterSchedules(semester, year) {
		    //make request to get schedules for semester
		}
		
		schedule.renderCourses(courseDatastoreObjects) {
			// takes list of courseDatastoreObjects
			// courseDatastoreObject has ONLY information about the course ie.
			// [{abbreviation: "...", course_number: "…"}, {…}, {…}]
			// for each courseDatastore object, calls `catalog.courseJSONtoHTML` which 
			// returns raw HTML string for each course, with proper display constants then render to left column 
		}
		
		schedule.generateSchedules()

####datastore
		schedule.datastore.clearOrCreate()

		schedule.datastore.ensure(courseIDs) {
		    // go through all the courseIDs (a list) and check if they exist in the datastore
		    // if not, make a request with the IDs joined in a string separated by commas
		}

		schedule.datastore.create(courseIDs) {
		    // actually send the request
		}

		schedule.datastore.courseLookup(courseID) {
		    // returns only course information
		    // returns null if the course is not in the datastore
		}
                datastore.sectionLookup(courseID, sectionID)
       
       
####grid 
        grid.addSchedule(schedule, datastore)
        grid.renderEmpty()
        grid.renderSchedules(choice)
        grid.renderNext() {
            choices.next()
            // or
            choices.previous()
            
            grid.clear()
            grid.addSchedule(choices.current(), datastore)
        }
        grid.renderPrevious()
        grid.clear()
        grid.showSectionOptions(courseID) {
        	schedule.datastore.getSectionsByCourseID(courseID)
        	// for each section in the related sectionIDs
            schedule.datastore.sectionLookup()
            // gray out the screen, etc
            choices.updateCurrent(newSectionIDs)
        }
       
####courseBox
		courseBox.initCourseBox("sections", courseID)
		
		courseBox.getSelectedSections() {
		    // returns array of selected section ids
		}


####state
        state.store(newState) {
        	//stores format1 in schedule.state dictionary
        }

        state.create() {
            // creates a new format1 and stores it to schedule.state
            // deletes the old one if there is one
        }

        state.update(courseID, sectionIDs) {
            // if the courseID exists in the state, replace
            // current sectionIDs with new sectionIDs
            // else creates entry with courseID and sectionIDs
        }

        state.get() {
        	// returns the current state in format1
        }
        state.getLength()

        state.captureChoice(choices.current()) {
            // passes choices.current (one element of FORMAT 2) down to the backend
            // if the request succeeds, updates state with new course 
            // and sections from the choice passed down
            state.updateByChoice(choices.current())
            // if the request fails, do nothing because we still want the previous state
        }

        state.capture() {
            // takes a snapshot of the currently selected courses
            // (updated for the new options which were just picked)
            // sends a state with those options down to the backend
            // but DOESN'T change the currently stored state
            // if the request is successful, store the snapshot as the new state
            // if the state is not successful, don't do anything and keep the old state
        }
        state.coursesAndSelectedSections() {
            // returns list of objects with keys "course_id": 1234,
            // "section_ids": [1243,8942, 1426] etc
        }
        state.coursesAndScheduledSections() {
            // same, but returns scheduled sections instead of
            // selected ones
        }

####choices
		choices.store(choices)
		choices.updateCurrent(newSectionIDs)
		choices.current()
		choices.next()
		choices.previous()