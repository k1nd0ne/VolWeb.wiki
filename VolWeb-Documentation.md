This wiki is describing the VolWeb application in order to:
- Help the sysadmin to deploy the platform in a production environnement.
- Help an investigator deploy a local version of the platform 
- Help the potential contributors of the project to setup the development environnement to test & propose new features.

# 🛠 Tutorial - deploying VolWeb in a production environnement

In this tutorial, the reader will learn step by step how the VolWeb platform can be deployed in production.

In order to deploy VolWeb in you lab, you need to understand it's different components. The image bellow is giving a wide view of the technologies and protocoles involved.

<img width="1038" alt="image" src="https://github.com/k1nd0ne/VolWeb/assets/27780432/0de2c068-e8fa-453a-bdbc-dbb641628fa7">

You will need the following requirements: 
- The docker & docker-compose tool : https://docs.docker.com/compose/install/
- The latest release of VolWeb : https://github.com/k1nd0ne/VolWeb/releases

## Preparing your environnement.

In order to deploy VolWeb in a production environnement. You will need two X509 certificates: 

- One certificate for the Min.IO S3 Storage
- One certificate for the VolWeb Platform

Here is an example on how to generate a self-signed certificate for Minio or VolWeb:
```
openssl genrsa > ./privkey.pem
openssl req -new -x509 -key .privkey.pem > ./fullchain.pem
```
> [!CAUTION]
> If your are creating self-signed certificates, make sure that it is trusted by your browser. It is recommanded to generated certificate using a trusted CA.

- Copy the certificates to `./VolWeb/docker/nginx/ssl/` **for the VolWeb platform**.
- Copy the certificates to `./VolWeb/docker/minio/` **for the MINIO instance**.

> [!CAUTION]
> Set the FQDN/IP address of the VolWeb instance when signing your certificates. If you choose to use MINIO on a different server, make sure to sign the minio certificate for this server FQDN/IP and change the env file accordingly. Make sure that the privkey and fullchain files respectively have the same name as the example above.

If you are using an FQDN for the VolWeb platform, make sure to edit the nginx configuration file in `VolWeb/docker/nginx/nginx.conf`

## First start
>[!IMPORTANT]
> You'll need an internet connexion to pull the images (or to have them already pulled in your airgapped environnement).

Start the platform by using the following commands: 

```shell
cd VolWeb/docker
docker-compose up
```

Navigate to https://fqdn-or-ip-of-volweb/

**By default the admin and user accounts created will have the following credentials:**

```
admin:password
user:password
```
You can create more analyst accounts via the Django administration panel -> `https://[VOLWEB HOSTED IP]/admin.` and use the above admin account to change them.

## 🔄 Reset

⚠️ This procedure will delete all the uploaded memory dumps & database items ⚠️

```shell
cd ./VolWeb/docker
docker-compose down -v
```

# 🛠 Tutorial - deploying VolWeb on a local computer or contributing.

If you want to test VolWeb without going throught all of the step of the production deployement requirements or to contribute to this project follow this tutorial.

The project is opened for contribution, please follow the guideline bellow :

In order to contribute :
- Make a proposition first by opening an issue.
- **OR** contact me directly via k1nd0ne@mail.com.

## Setup your dev environment
To setup the dev environment follow these steps :

### Configure docker dev environment

```shell
cd VolWeb/docker
cp .env.dev.example .env
docker-compose -f docker-compose-dev.yml up
```

### Configure your python3 environnement
In a new terminal, setup a python3 virtual env and install the dependencies

```shell
cd Volweb
python3 -m venv ./venv
pip3 install -r requirements.txt
source ./venv/bin/activate
```

Next, apply all the migrations, init the default accounts and launch the webserver:

```shell
cd VolWeb
python3 manage.py makemigrations
python3 manage.py migrate
python3 manage.py initadmin
python3 manage.py runserver
```

### Launch celery
In a new terminal, you will need to start a celery worker so the analysis tasks can be launced.
```shell
cd VolWeb/
celery -A VolWeb worker --loglevel=INFO
```

Once your feature has been developed, update the settings to production and test your code with the production docker-compose.yaml
**VolWeb is in active development your features may take time to be integrated depending on the roadmap**

# Using VolWeb : Best Pratice guide

The following sections will help you use VolWeb and optimize the performances of VolWeb.

## Tip 1: Choosing the right memomry image format.

Before uploading your memory image to the VolWeb platform, it's recommended to use a raw format in order for perform less translation operations.

> Example: Consider converting a vmem image and the associated vmss to a raw image then uploading the result to the VolWeb platform.

## Tip 2: Check the results of the analysis
When an analysis is done, you can check the result produced by each plugin. Bellow is the signification of each status:

- "Success" : The plugin produced a result.
- "Failed" : The plugin produced no result.
- "Unsatified": There is a missing a symbol requirement. Consider importing the right ISF.

## Tip 3: Don't stop using the volatility3 CLI. 
VolWeb is not meant to replace the volatility3 CLI, indeed some plugins are missing and will be integrated once we found the right visualisation method for it. Volatility3 v2.5.2 CLI provides the hability to perform your analysis on the remote min.IO bucket containing you evidence. Here is how to can still use the volatility3 cli with the VolWeb platform: 

```shell
~» export AWS_ENDPOINT_URL="https://your-minio/volweb-instance:9000"
~» export AWS_ACCESS_KEY_ID=REDACTED
~» export AWS_SECRET_ACCESS_KEY=REDACTED
~» vol -f bucketID/Name_Of_The_Evidence.raw windows.pstree
```
> [!NOTE]
> You can retrive the evidence location by going to the minio instance or fetching the evidence metadata via the expose VolWeb REST API.

## Tip 4: Ask for help! 

If you need support for deploying VolWeb in your lab, open an issue or contact us directly via k1nd0ne@mail.com.