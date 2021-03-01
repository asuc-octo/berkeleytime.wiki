![Excited](https://31.media.tumblr.com/d0247afa8f704322343d71fd4803c330/tumblr_n1iq6aheIk1sx03a7o1_400.gif)

Whenever Telebears starts, Berkeleytime magically switches from one semester to the next. How does this happen? There are two global constants that Berkeleytime cares about at all times (`berkeleytime.settings`).

There are two things we have to update every semeter: SIS API scraper and Bookstore scraper.

## SIS API Scraper

This only needs to be done once per semester, so the scraper knows to hit the new semester's schedule's endpoint. From then, there is a job that runs 3am every night that updates the schedule in case of changes.

`CURRENT_SEMESTER`: This is the current semester Telebears is on (not the current semester of the school year). If it is currently October 20th, and students are signing up for SPRING semester classes, the CURRENT_SEMESTER global variable is "spring", not "fall". 

`ONGOING_SEMESTER`: This is the current semester students are in. If it is currently October 20th, the ONGOING SEMESTER global variable is "fall", not "spring". 

You can do the following as soon as Berkeley updates the schedule to the next semester.

Here are the Term ID that will be needed for the SIS API (pattern should be pretty inherent, just drop the century digit and tack the term code (2=Spring, 5=Summer, 8=Fall) on the end).:
```
2208    2020 Fall      2020 Fall
2205    2020 Summer    2020 Sum
2202    2020 Spring    2020 Spr
2198    2019 Fall      2019 Fall
2195    2019 Summer    2019 Sum
2192    2019 Spring    2019 Spr
2188    2018 Fall      2018 Fall
2185    2018 Summer    2018 Sum
2182    2018 Spring    2018 Spr
2178    2017 Fall      2017 Fall
2175    2017 Summer    2017 Sum
2172    2017 Spring    2017 Spr
2168    2016 Fall      2016 Fall
```
Please do this on a new branch off of MASTER!

1. In `berkeleytime/config/finals/semesters` make a copy of `[spring OR fall][20xx].py` (name it appropriately) and modify it to match the information for the finals schedule for the new semester (you will need to modify both dictionaries and the function mapper). Final schedules can be found [here](http://registrar.berkeley.edu/sis-SC-message).

2. Within `berkeleytime/config/semesters` make a copy of `[spring OR fall][20xx].py` (name it appropriately) and modify it to match the information (semester ID for the API) for the new `CURRENT_SEMESTER` semester you are upgrading to. Be sure to change the `berkeleytime.config.finals.semester.*` import to the file created above.

3. In `berkeleytime.com/settings.py` update the import so that you are importing the correct global variables from `config.semesters`.

4. Update `berkeleytime/config/general.py` with the old semester. Make sure you update everything in this file!!!

5. Update `berkeleytime/config/ongoing.py` with the new ongoing semester ~(most likely the old current_semester--in other words, the CURRENT SEMESTER. This makes the campus page stay the same)~. Because campus page is not a think anymore, update this to be equal to new semester.

6. Run make up, and ssh into the backend docker container. For how to do this, see the [Quick Start Guide](https://github.com/asuc-octo/berkeleytime/wiki/Quick-Setup-Guide). Run `python manage.py course`, `python manage.py schedule`, and `python manage.py playlist` locally to ensure update works locally. These may take quite a while, like more than 2 hours total. Also, if your local build is using the `bt_read` user to connect to the database (see [here](https://github.com/asuc-octo/berkeleytime/blob/783f2784902e85e50c1355a67603e7f53418a2ec/build/docker-compose.yml#L16)), then you won't be able to write to the DB. You can either skip this step and run this directly on the cluster or you can change `bt_read` to `bt` to use the write enabled user.

7. Open a pull request for the branch and get it approved/merged to master.

8. Deploy master to production. There is only one database, so you can skip staging since staging uses the same database as production. Just make sure you're 100% confident the configs are set correctly. You can use `grep` to look for any missed instances of the previous semester to update.

9. The cluster has a regular job to update the database accoridng to new configs every night. Check back in the morning to see if you broke anything. If you're impatient, you can `kubectl exec` into a backend pod and run the [commands](https://github.com/asuc-octo/berkeleytime/blob/master/berkeleytime/update-data.sh) yourself. 

10. Open a bottle of champagne!

### Troubleshooting
1. Faulty API authentication: Make sure the config (environment) variables for SIS_COURSE_APP_ID and SIS_CLASS_APP_ID are set. 

2. Remember that you can enter the container shell with `kubectl exec -it <pod_id> -n berkeleytime -- bash` to debug on prod.

## Bookstore Scraper (this is not used anymore)

This only needs to be done once a semester, but probably not at the same time as the SIS API Scraper, since usually the bookstore updates itself with textbooks later.

Please do this on a new branch off of MASTER!

1. Let's say you want to update the bookstore job to fetch semesters for SPRING 2018. In `berkeleytime/config/bookstore.py`, you would edit the import statement to be:
```
from semesters import spring2018 as current_bookstore_semester_settings
```
2. Make sure to test it by running `python manage.py textbook` locally.
2. Open a pull request for the branch and get it approved/merged to master.
3. Push to master, deploy to prod, and let the daily bookstore job run (it will use the new settings by default).
4. Pop a bottle of bubbly