# Tutorial - Installing and deploying VolWeb

In this tutorial, the reader will learn step by step how the VolWeb platform can be deployed.

Volweb is fully dockerized and can be deployed in a production environment.
In order to deploy Volweb, you should follow these steps:

Download and install docker & docker-compose : https://docs.docker.com/compose/install/
Download the latest release of VolWeb : https://github.com/k1nd0ne/VolWeb/releases

Navigate to the VolWeb directory and edit the **./docker/secret/volweb.env** file and add the secret information.

```
POSTGRES_USER=volweb
POSTGRES_PASSWORD=volweb
POSTGRES_DB=volweb

DATABASE=postgres
DATABASE_HOST=postgresdb
DATABASE_PORT=5432

DJANGO_SECRET=SECRET_KEY_HERE

RABBITMQ_DEFAULT_USER=admin
RABBITMQ_DEFAULT_PASS=mypass

BROKER_URL=amqp://admin:mypass@rabbitmq3:5672

DEBUG_MODE=False

VT_API_KEY="YOUR_VT_API_KEY_HERE"
```

Next, add your ssl certificate into the **nginx/ssl** folder (generated via certbot or openssl for example):
```
openssl genrsa > ./VolWeb/docker/nginx/ssl/privkey.pem
openssl req -new -x509 -key ./VolWeb/docker/nginx/ssl/privkey.pem > ./VolWeb/docker/nginx/ssl/fullchain.pem
```
**Don't forget to fill the different fields in the openssl certificate configuration. Make sure that the privkey and fullchain files respectively have the same name as the example above.**

Finally, build the images and run compose.
```
cd ./VolWeb/docker
docker-compose build
docker-compose up -d
```

The nginx logs can be found in the **/ngnix/log** folder.
By default the admin and user accounts created will have the following credentials:
```
admin:password
user:password
```
You can create more analyst accounts via the Django administration panel -> `https://[VOLWEB HOSTED IP]/admin.`

## 📄 Important Note

The admin account cannot create analysis. Only use this account for analyst account creation and don't forget to change the passwords.

## 🔄 Reset

⚠️ This procedure will delete all the uploaded memory dumps & database items ⚠️

```
cd ./VolWeb/docker
docker-compose down --rmi all --volumes
```

# Tutorial - Windows investigations
The Windows investigation capabilities of the platform are described in this tutorial.
We think that the video format is the best way for the reader to go through the tutorials quickly.

## Investigation creation
This video is a step by step guide on how to create a new Windows investigation.

<iframe src="https://player.vimeo.com/video/758009267?h=6b3e34aeb6&amp;badge=0&amp;autopause=0&amp;player_id=0&amp;app_id=58479" frameborder="0" allow="autoplay; fullscreen; picture-in-picture" allowfullscreen style="position:absolute;top:0;left:0;width:100%;height:100%;" title="VolWeb - Windows Investigation Creation.mp4"></iframe>


## Tagging system
This video is demonstrating the tagging capabilities of the framework and how to extract them from a Markdown auto-generated report.

## String based IOCs system
This video is demonstrating the VolWeb string based IOCs capabilities on a Windows investigation. The String based IOC feature is only available to the Windows investigation at time of writing.

# Tutorial - Linux investigations
