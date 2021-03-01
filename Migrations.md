1. Add a field to your models.py, or change it in some way.
2. Migrate the schema of the _local_ database (tell south that the attributes of the models have changed). Use `python manage.py schemamigration catalog --auto` for this. This will create new things in the `migrations` folder - make sure to `git add` these. They should be pushed to heroku and to github so everyone knows what the database schema should be.
3. Migrate the _local_ database. `python manage.py migrate catalog`.
4. Push the migration changes you just made to heroku. `git push heroku master`. If you want to push it to the staging site, do `git push <remote> master`, where `<remote>` is your heroku remote, aka `heroku2` or `staging`. If you are working locally on a branch other than master, it will be `git push <remote> <yourbranch>:master`. Also, go ahead and push the changes to github for consistency.
5. Migrate the databse on heroku. `heroku run --app <appname> 'bash'`, `cd berkeleytime`, `python manage.py migrate catalog`. You should _not_ have to do a schemamigration here because you pushed the migrations folder to heroku in step 4.

If, when running `migrate`, you encounter errors about django_facebook, just do `--delete-ghost-migrations`, because these are usually due to having updated django_facebook.

#Migration Methodology

###Clearing Migrations:

1. `rm -rf migrations` in the intended application.
2. `python manage.py schemamigration schedule --init`
3. `python manage.py migrate schedule --fake`
4. `python manage.py migrate schedule --delete-ghost-migrations`

###Renaming M2M: 

1. Change the name of the M2M field in `models.py`.
2. `python manage.py schemamigration appName --empty`
3. `db.rename_table('appName_modelName_m2mFieldName', 'appName_modelName_Newm2mFieldName')` for forwards, and opposite for backwards.
4. `python manage.py migrate appName`

###Rename Fields:
1. `python manage.py schemamigration appName --empty`
2. `db.rename_column('appName_modelName', 'fieldName', 'newFieldName')`for forwards, and opposite for backwards.
3. Rename the respective fields in `app.models.py` after the migration. 

###References:
1. [Renaming M2M](https://groups.google.com/forum/?fromgroups#!msg/south-users/mVpWcJrBUSU/l1lODl-WOZ8J)