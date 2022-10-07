# How-to - Contributing to VolWeb

The project is opened for contribution, please follow the guideline bellow :

In order to contribute :
- Make a proposition first by opening an issue.
- **OR** contact me directly via k1nd0ne@mail.com.

## Setup your dev environment
To setup the dev environment follow these steps :

## Configure docker dev environment
```
cd docker
docker-compose -f docker-compose-dev.yml up
```

Run migrations and launch the webservice.

```
python3 manage.py makemigrations
python3 manage.py migrate
python3 manage.py initadmin
python3 manage.py runserver
```

## Launch celery
```
celery -A investigations worker --loglevel=INFO
```

Once your feature has been developed, update the settings to production and test your code with the production docker-compose.yaml
Don't forget to clean the case directory.

**Volweb is in active development your features may take time to be integrated**  
