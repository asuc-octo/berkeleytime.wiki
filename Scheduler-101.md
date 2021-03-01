Hey! If you're reading this, you've been assigned some task on the scheduler. 

## Setup
This article assumes that you've gone through the the [quick setup guide](https://github.com/asuc-octo/berkeleytime/wiki/Quick-Setup-Guide), and that you have at least _some_ class data (so that your scheduler will actually show some classes). In addition, you need to create a local account in order to access the scheduler (just make a dummy username and password), then log in before you click on the scheduler tab.

Before you begin, make sure you're on the scheduler-master branch. Then, add your username to [authorized_users.txt](https://github.com/asuc-octo/berkeleytime/blob/scheduler-master/berkeleytime/scheduler/authorized_users.txt) on a new line (and push the file next time you commit). This will add your username to the whitelist, allowing you to access the scheduler.

## Frontend
You can access the HTML files referenced below under `berkeleytime > berkeleytime > berkeleytime > templates > scheduler`, and the CSS/JS files under `berkeleytime > berkeleytime > berkeleytime > static_media > css/js > schedule` (go consistency).

There are three pages in the scheduler:

* schedule.html, referred to as "select classes":
![](https://i.imgur.com/pbntZUo.jpg)

* select_section.html, referred to as "select sections":
![](https://i.imgur.com/OqVpNfQ.jpg)

* view_schedules.html, referred to as "view schedules":
![](https://i.imgur.com/9PEIcwe.png)

The calendar on view_schedules is generated with [FullCalendar](https://fullcalendar.io/). The CSS/JS for those can be found in the main css/js folders (not in schedule).

## Backend
You can access the Django files from `berkeleytime > berkeleytime > scheduler > views.py`.