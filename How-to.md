# How-to - Contributing to VolWeb

The project is opened for contribution, please follow the guideline bellow :

In order to contribute :
- Make a proposition first by opening an issue.
- **OR** contact me directly via k1nd0ne@mail.com.

## Setup your dev environment
To setup the dev environment follow these steps :

## Configure docker dev environment
```
cd VolWeb/docker
cp .env.dev.example .env
docker-compose -f docker-compose-dev.yml up
```

In a new terminal, run migrations and launch the webservice.

```
cd VolWeb
python3 manage.py makemigrations
python3 manage.py migrate
python3 manage.py initadmin
python3 manage.py runserver
```

## Launch celery
In a new terminal, you will need to start a celery worker so the analysis tasks can be launced.
```
cd VolWeb/
celery -A VolWeb worker --loglevel=INFO
```

Once your feature has been developed, update the settings to production and test your code with the production docker-compose.yaml


**VolWeb is in active development your features may take time to be integrated**  
