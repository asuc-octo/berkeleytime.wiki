## Updating Grades

To update grades, first retrieve the grade data from CalAnswers.

0. Go to the CalAnswers dashboard https://caauth.berkeley.edu/dashboard and request "Global Dashboards Access" for "Type of Access"
1. Log in to http://calanswers.berkeley.edu and navigate to Student Data Dashboards > Student Curriculum > Course Grade Distribution, then go to the Grade Distribution tab.
2. To download course grades for a semester (i.e. Fall 2018), filter by the following:
- Semester: Fall 2018
- Course Level: lower, upper
- Everything else: deselect everything for all

<img width="1194" alt="Screenshot 2023-02-15 at 5 25 40 PM" src="https://user-images.githubusercontent.com/85812228/219238556-00e99aad-b238-4f9f-a303-490efff00bee.png">

***

3. Apply, then at the bottom, pick Export -> csv
4. Save as `fall_2018_under.csv` in `berkeleytime/backend/grades/resource/raw/`
5. Do the same for Course Level: grad and save as `fall_2018_grad.csv`
6. NOTE: On Mac OS a .DS_Store file may be created (it is a hidden file), make sure to remove this file before going on to the next step!
7. Run `python manage.py translate-grades`.
- If there is an error complaining about a department name, fix it in `backend/playlist/utils/config/abbreviation.yaml`
- Or use the flag `--skip-broken` with `translate-grades`.
8. This generates a new file `fall_2018.csv` in `berkeleytime/berkeleytime/backend/grades/resource/formatted/`
9. Commit and push these changes to staging.
10. Wait a bit for the staging to deploy (~15-20 min at most)
11. Check out and follow the sets of [Setting Up Kubernetes](https://github.com/asuc-octo/berkeleytime/wiki/Setting-Up-Kubernetes).
12. SSH into the berekelytime-stage pod per the instructions of #11. Then run `python manage.py grade fall 2018` to update the database.

Note that you can do all of this without pushing to production, because production and staging share the same database.