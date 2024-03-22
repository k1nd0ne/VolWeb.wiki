# VolWeb 2.0.0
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

## First start
>[!IMPORTANT]
> You'll need an internet connexion to pull the images (or to have them already pulled in your airgapped environnement).

Start the platform by using the following commands: 

```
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

```
cd ./VolWeb/docker
docker-compose down -v
```

# 🛠 Tutorial - deploying VolWeb on a local computer.

If you want to test VolWeb without going throught all of the step of the production deployement requirements follow this tutorial.
