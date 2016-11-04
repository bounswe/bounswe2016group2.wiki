Install Pyhon3.X (Python3 or above)

https://www.python.org/

***

Install Django 1.10.X

`pip3 install Django` (Easiest way)

https://www.djangoproject.com/

***

Install MySQL (to create and run local MySQL database)

http://dev.mysql.com/

***

Create a new database 'eatright' which our Django application will connect to

`mysql> CREATE DATABASE eatright;`

_*For now, Your username and password must be the same as defined in SETTINGS.py, but it is temporary and going to be configurable by developer. Application is going be able to get credentials from environment variables up to the next milestone._

***

Install Django requirements

`pip3 install -r /path/to/project/web/requirements.txt`

***

Migrate (This operation will create our tables and keys in the connected database according to Django models)

`python3 manage.py migrate`

***

Install NodeJS (For 3rd party modules on frontend)

https://nodejs.org/en/

_*This might be modified if NodeJS is not able to be installed in the school servers. In this situation, we will copy 3rd party packages into static Django folders on development state for deployment purposes._

***

Install Bower

`sudo npm install bower -g`

https://bower.io/

***

Install bower components into web folder

`cd /path/to/project/web`

`bower install`

***

Finally, start local Django server

`python3 manage.py runserver```

***

Go to http://127.0.0.1:8000 and see if it works

Use API on http://127.0.0.1:8000/api base. Postman is recommended

https://chrome.google.com/webstore/detail/postman/fhbjgbiflinjbdggehcddcbncdddomop

For detailed information about API, check the documentation (@TODO: link)