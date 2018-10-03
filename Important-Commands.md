## Django Commands:

* Run the server with the following command line python manage.py runserver

* Deploy: staticfiles python manage.py collectstatic

* Create super user to access django admin: python manage.py createsuperuser

* Start an app: python manage.py startapp APP_NAME

* Migrate db after creating the models: python manage.py makemigrations <nameofapplication> python manage.py migrate

* Create folder fixtures
  * Add data in a file inside fixtures. Give it a unique name. 
  * Run following command: python manage.py loaddata <fixturename>

## Github Commands:
* In case Github does not want to proceed with the add & commit: rm ./.git/index.lock

* To cancel a pull update on your local workplace: git reset .\db.sqlite3




