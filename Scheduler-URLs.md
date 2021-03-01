This page explains how parameter passing between scheduler pages is done. 
Code that does this on frontend can be found in schedule/schedule.js.

## Select Classes -> Select Sections
User selects a list of classes. The URL is sent to backend in the following format: `/scheduler/select_sections/[CLASS_IDs]/`.
[CLASS_IDs] is a list of the Class ID numbers for the selected courses, separated by a randomly generated delimiter. This randomly generated delimiter is a random letter between a-z or A-Z, except for t, f, T, and F (We may use these values to designated true/false booleans). These Class ID numbers have the same order as they are vertically arranged in the select courses page.

For example, if the user selects CHEM 1A (#91) and COMPSCI 162 (#48), a possible URL could be `scheduler/select_sections/91e48/`.

## Select Sections -> View Schedules
User selects a list of sections and a list of preferences. The URL is sent to backend in the following format: `scheduler/view_schedules/[Section_CCNs],[13_PREFERENCE_BITS],[CUSTOM_BREAKS]/`.

### [Section_CCNs]
`[Section_CCNs]` is a list of CCN's for the selected sections, separated by a randomly generated delimiter (the same one used for select classes). These CCN's have the same order as they are arranged in the select sections page (all of the selected sections in the first class, then all of the selected sections in the second class, and so on).

### [13_PREFERENCE_BITS]
`[13_PREFERENCE_BITS]` is a string of thirteen 0's and 1's. The select preferences looks like this:
![http://i.imgur.com/gpjLUw1.png](http://i.imgur.com/gpjLUw1.png)

The bits are set as 0 if a checkbox is unchecked, and 1 if a checkbox is checked. For example, if the user selected preferences like this:
![http://i.imgur.com/X9lB5Ed.png](http://i.imgur.com/X9lB5Ed.png)

the corresponding `[13_PREFERENCE_BITS]` would be `0100001001011`.

### [CUSTOM_BREAKS]
Note that if the user does not create any custom breaks, this portion of the URL will be omitted. 

`[CUSTOM_BREAKS]` is a list of breaks, each of which is formatted as follows: `![BreakName]![StartTime][RandomDelimiter][EndTime][RandomDelimiter][5_BreakDays_Bits]`.

`[BreakName]` is the name of the custom break, **shifted by a rot-12 cipher**. A _rot-12 cipher_ shifts the letters of a string by 12 to the right, and this wraps around (e.g. a -> m, p -> b). You can easily decrypt this by shifting the letters by 12 to the left on the backend.

`[StartTime]` and `[EndTime]` are, respectively, the break start and end times converted to decimals. Some examples of this: 8:30 AM -> 8.5, 12:30 PM -> 12.5, 1:00 PM -> 13, 10:00 PM -> 22. Note that these times are always on the half-hour, so there will only ever be multiples of 0.5.

`[RandomDelimiter]` is the same random delimiter discussed above.

`[5_BreakDays_Bits]` is a string of five 0's and 1's, each bit representing a day from Monday through Friday. If the checkbox is unchecked, the bit is 0; if the checkbox is checked, the bit is 1. For example, if the user checks the boxes for Tuesday and Friday, the corresponding `[5_BreakDays_Bits]` would be `01001`.

### Example
To put it all together, let's say that the user selects:
* COMPSCI 162 sections 001, 102, and 103 (CCN's are 26434, 26436, and 26437 respectively)
* Preferred time of day: Midday 
* Number of Days: Maximize Days
* Days to avoid: W and F
* Time Conflicts: Allow conflicts
* Custom breaks: "sample break", 11:30 AM - 3:00 PM, Th F; "anotha one", 4:30 PM - 8 PM, T

In other words, the preferences page looks like this:
![http://i.imgur.com/2NeuOl3.png](http://i.imgur.com/2NeuOl3.png)

Then, a possible URL would be `/scheduler/view_schedules/26434e26436x26437,0100001001011,!emybxq%20ndqmw!9.5I17O01001!aftqd%20zmyq!11H13y00101/`.

## Feedback
Please let Scott know if you have any questions/concerns!