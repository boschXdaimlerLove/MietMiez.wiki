We currently don't support a bare-metal installation. It is possible but we don't have the time to help with that since it would be way easier to just use the docker images :)

## Requirements

Download [Docker](https://www.docker.com/products/docker-desktop/) or [Podman](https://podman.io/docs/installation) (with [podman-compose](https://github.com/containers/podman-compose)) for your operating system to install MietMiez. The deployment was successfully tested on Windows 11, macOS 15.5 and Debian 12 & 13. For an deployment we recommend Debian 12.

## Project download

Clone the repository and `cd` into it

```bash
git clone https://github.com/boschXdaimlerLove/MietMiez mietmiez && cd mietmiez
```

## Config 
All config files are located in `mietmiez/configs/`; because the config files start with `.` they are hidden by your file explorer by default. If the `configs` folder appears almost empty, change your settings accordingly.

You *SHOULD* change the default credentials in these files:
- `.minio.env`
- `.postgres.env`

(you can use openssl to generate new random passwords for postgres and minio `openssl rand -base64 32`)
> The change is recommended because by default the ports of those services are exposed on your local machine and not only to the internal networks of your container engine, if you remove the `ports` section in the `docker-compose.yml` file, you can by the default credentials but just changing them to something random is easier :) 

### Account Activation via Email
If you want account activation via email, put valid SMTP credentials (for emails) in `.backend.env` and change the line
`BACKEND_ENFORCE_EMAIL_ACTIVATION=false` to `BACKEND_ENFORCE_EMAIL_ACTIVATION=true`

you **MUST** also change `BACKEND_PRODUCTION=false` to `BACKEND_PRODUCTION=true` otherwise the activation token for a user will only be printed to the console and no email will be sent, this function has been built for development and testing purposes only!


## Startup

Navigate in the directory and start the containers

```bash
docker compose up -d --build
```
or (depending on your software choices)
```bash
podman-compose up -d --build
```

In case you only want to try the app locally, find the api on [http://localhost:8080](http://localhost:8080) and the website on [http://localhost:3000](http://localhost:3000).

Use a reverse proxy like [traefik](https://traefik.io/) to secure the services with tls (traefik labels are provided in the `docker-compose.yml`)
Additional changes in some files will be neccessary to deploy MietMiez to another domain (for example `configs/static/email_*.html`) 