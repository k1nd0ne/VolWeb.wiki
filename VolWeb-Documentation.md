This wiki describes the VolWeb application in order to:
- Help the sysadmin deploy the platform in a production environment.
- Assist an investigator in deploying a local version of the platform.
- Aid potential contributors of the project in setting up the development environment to test & propose new features.

> This documentation will evolve with the community's needs and contributions.

# 🛠 Tutorial - Standard Deployment in a Production Environment

In this tutorial, the reader will learn, step by step, how the VolWeb platform can be deployed in production.

To deploy VolWeb in your lab, you need to understand its different components. The image below provides a broad view of the technologies and protocols involved.

<img width="1000" alt="image" src="https://github.com/k1nd0ne/VolWeb/assets/27780432/469bbde7-04e1-4444-90f6-7061f84eaafb">

First, you will need the following requirements:
- Docker & docker-compose tool: https://docs.docker.com/compose/install/
- The latest release of VolWeb: https://github.com/k1nd0ne/VolWeb/releases

## Preparing Your Environment

To deploy VolWeb in a production environment, you will need a X509 certificates:

Here is an example of how to generate a self-signed certificate for MinIO or VolWeb:
```
openssl genrsa > ./privkey.pem
openssl req -new -x509 -key ./privkey.pem > ./fullchain.pem
```
> [!CAUTION]
> If you are creating self-signed certificates, ensure it is trusted by your browser. It is recommended to generate certificates using a trusted CA.

- Copy the certificates to `./VolWeb/docker/nginx/ssl/privkey.pem` and `./VolWeb/docker/nginx/ssl/fullchain.pem` **for the VolWeb platform**.
- Copy the certificates to `./VolWeb/docker/minio/privkey.pem` and  `./VolWeb/docker/minio/fullchain.pem` **for the MINIO instance**.

> [!CAUTION]
> Set the FQDN/IP address of the VolWeb instance when signing your certificates. If you choose to use MINIO on a different server, ensure to sign the MinIO certificate for this server's FQDN/IP and change the env file accordingly. Ensure that the `privkey` and `fullchain` files respectively have the same names as the example above.

If you are using an FQDN for the VolWeb platform, be sure to edit the nginx configuration file in `VolWeb/docker/nginx/nginx.conf`

### Configure the environment variables

You will need to create and configure the environment variables to fill all the necessary secrets. For this perform the bellow actions:

```shell
cd VolWeb/docker
cp .env.prod.example .env
vim .env (or any text editor)
```

Modify the necessary variables to meet your requirements.

## First Start

>[!IMPORTANT]
> You'll need an internet connection to pull the images (or to have them already pulled in your air-gapped environment).

Start the platform by using the following commands:

```shell
cd VolWeb/docker
docker-compose up
```

Navigate to https://fqdn-or-ip-of-volweb/

> [!CAUTION]
> If you are using self sign certificates without adding them in your browser's trusted CA, navigate to https://fqdn-or-ip-of-volweb:9000 to accept the risks or else you won't be able to upload evidences from VolWeb.

**By default, the admin and user accounts created will have the following credentials:**

```
admin:password
user:password
```
You can create more analyst accounts and change the passwords via the Django administration panel -> `https://[VOLWEB HOSTED IP]/admin.` and use the above admin account to modify them.

# 🛠 Tutorial - Deploying VolWeb using AWS as a S3 storage solution

In this tutorial, the reader will learn, step by step, how the VolWeb platform can be deployed in production using AWS instead of MINIO as the storage solution. Before performing this task you need to understand the different components involved, the image below provides a broad view of the technologies and protocols involved.

<img width="817" alt="image" src="https://github.com/k1nd0ne/VolWeb/assets/27780432/c4aa50f6-45a3-491a-948b-805833c41a04">

First, you will need the following requirements:
- Docker & docker-compose tool: https://docs.docker.com/compose/install/
- The latest release of VolWeb: https://github.com/k1nd0ne/VolWeb/releases
- An AWS account with the possibility of creating buckets, an AWS client ID and KEY.

## Preparing Your Environment

To deploy VolWeb in a production environment, you will need a X509 certificates:

Here is an example of how to generate a self-signed certificate for MinIO or VolWeb:
```
openssl genrsa > ./privkey.pem
openssl req -new -x509 -key ./privkey.pem > ./fullchain.pem
```
> [!CAUTION]
> If you are creating self-signed certificates, ensure it is trusted by your browser. It is recommended to generate certificates using a trusted CA.

- Copy the certificates to `./VolWeb/docker/nginx/ssl/privkey.pem` and `./VolWeb/docker/nginx/ssl/fullchain.pem`.

If you are using an FQDN for the VolWeb platform, be sure to edit the nginx configuration file in `VolWeb/docker/nginx/nginx.conf`


### Configure the environment variables

You will need to create and configure the environement variables to fill all the necessary secrets. For this perform the bellow actions:

```shell
cd VolWeb/docked
cp .env.aws.example .env
vim .env (or any text editor)
```

Modify the necessary variables to meet your requirements.

## First Start

>[!IMPORTANT]
> You'll need an internet connection to pull the images (or to have them already pulled in your air-gapped environment).

Start the platform by using the following commands:

```shell
cd VolWeb/docker
docker-compose up
```

Navigate to https://fqdn-or-ip-of-volweb/

**By default, the admin and user accounts created will have the following credentials:**

```
admin:password
user:password
```

You can create more analyst accounts and change the passwords via the Django administration panel -> `https://[VOLWEB HOSTED IP]/admin.` and use the above admin account to modify them.

### Creating cases and uploading evidences

Using AWS with the VolWeb platform requires some requirements. After creating a case in the VolWeb UI you can upload any memory image via [VolWeb-Scripts](https://github.com/forensicxlab/VolWeb-Scripts) without trouble. However if you want to upload memory images from the VolWeb platform, you will need to authorize CORS to the bucket ID linked to the case. For this, navigate to your AWS bucket authorizations via the Web Browser or the aws SDK and add the following CORS policy: 

```json
[
    {
        "AllowedHeaders": [
            "*"
        ],
        "AllowedMethods": [
            "GET",
            "PUT",
            "POST",
            "DELETE",
            "HEAD"
        ],
        "AllowedOrigins": [
            "*"
        ],
        "ExposeHeaders": [
            "x-amz-server-side-encryption",
            "x-amz-request-id",
            "x-amz-id-2",
            "ETag"
        ],
        "MaxAgeSeconds": 3000
    }
]
```

This will allow the VolWeb platform to upload evidences to your bucket.

# 🛠 Tutorial - Deploying VolWeb on a Local Computer or Contributing

To contribute:
- Make a proposition first by opening an issue.
- **OR** contact me directly via k1nd0ne@mail.com.

If you wish to test VolWeb without going through all the steps of the production deployment requirements or to contribute to this project, follow this tutorial.

## Set Up Your Dev Environment

To set up the dev environment, follow these steps:

### Configure Docker Dev Environment

```shell
cd VolWeb/docker
cp .env.dev.example .env
docker-compose -f docker-compose-dev.yaml up
```

### Configure Your Python3 Environment
In a new terminal, set up a Python3 virtual env and install the dependencies

```shell
cd VolWeb
python3 -m venv ./venv
source ./venv/bin/activate
pip3 install -r requirements.txt
```

Edit the `venv/bin/activate` file (on Linux/MacOs) and export the following env: 

```
export CSRF_TRUSTED_ORIGINS=http://localhost:8000/
export WEBSOCKET_URL=ws://localhost:8000/

export AWS_ENDPOINT_URL=http://localhost:9000/
export AWS_ENDPOINT_HOST=localhost:9000
export AWS_REGION=""

export POSTGRES_USER=volweb
export POSTGRES_PASSWORD=volweb
export POSTGRES_DB=volweb

export DATABASE=postgres
export DATABASE_HOST=localhost
export DATABASE_PORT=5432

export AWS_ACCESS_KEY_ID=user
export AWS_SECRET_ACCESS_KEY=password

export BROKER_HOST=localhost
export BROKER_PORT=6379
```

Activate the virutal env: `source ./venv/bin/activate`

Next, apply all the migrations, initialize the default accounts, and launch the web server:

```shell
cd VolWeb
source ./venv/bin/activate
python3 manage.py makemigrations
python3 manage.py migrate
python3 manage.py initadmin
python3 manage.py runserver 8000
```

### Launch Celery
In a new terminal, you will need to start a celery worker so the analysis tasks can be launched. (Make sure to also activate the venv).
```shell
cd VolWeb/
source ./venv/bin/activate
celery -A VolWeb worker --loglevel=INFO
```

Once your feature has been developed, update the settings to production and test your code with the production docker-compose.yaml.
**VolWeb is in active development; your features may take time to be integrated depending on the roadmap.**

# Using VolWeb: Best Practice Guide

The following sections will help you use VolWeb and optimize the performance of the VolWeb platform.

## Tip 1: Choosing the Right Memory Image Format

Before uploading your memory image to the VolWeb platform, it's recommended to use a raw format in order to perform fewer translation operations.

> Example: Consider converting a vmem image and the associated vmss to a raw image, then uploading the result to the VolWeb platform.

## Tip 2: Check the Results of the Analysis
When an analysis is done, you can check the results produced by each plugin. Below is the meaning of each status:

- "Success": The plugin produced a result.
- "Failed": The plugin produced no result.
- "Unsatisfied": There is a missing symbol requirement. Consider importing the correct ISF.

## Tip 3: Don't Stop Using the Volatility3 CLI
VolWeb is not meant to replace the Volatility3 CLI; indeed, some plugins are missing and will be integrated once we find the right visualization method for them. Volatility3 v2.5.2 CLI provides the ability to perform your analysis on the remote Min.IO bucket containing your evidence. Here is how you can still use the Volatility3 CLI with the VolWeb platform:

```shell
~» export AWS_ENDPOINT_URL="https://your-minio/volweb-instance:9000"
~» export AWS_ACCESS_KEY_ID=REDACTED
~» export AWS_SECRET_ACCESS_KEY=REDACTED
~» vol -f bucketID/Name_Of_The_Evidence.raw windows.pstree
```
> [!NOTE]
> You can retrieve the evidence location by going to the MinIO instance or fetching the evidence metadata via the exposed VolWeb REST API.
> More info about the interaction with the REST API and example scripts here: https://github.com/forensicxlab/VolWeb-Scripts

## Tip 4: Ask for Help!

If you need support deploying VolWeb in your lab, use the discussions to ask for help, propose new features, ... : https://github.com/k1nd0ne/VolWeb/discussions

## Tip 5: Use the admin panel

If you are the administrator of VolWeb, use the admin panel located at https://volweb-uri/admin. 
You will be able to create, modify, delete users. You'll also be able to flush evidences if needed. Some evidences might stall because of an unidenfied bug, you can delete them from the admin panel (they will be deleted automaticaly from the s3 bucket too).