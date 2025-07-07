We currently don't support a bare-metal installation. It is possible but we don't have the time to help with that since it would be way easier to just use the docker images :)

## Requirements

[Download Docker](https://www.docker.com/products/docker-desktop/) for your operating system to install Mietmiez. The systems was successfully tested on Windows 11 and macOS 15.5.

## Project download

Clone the repository

```bash
git clone https://github.com/boschXdaimlerLove/MietMiez mietmiez
```

Change the config file `backend-config.yml` with an editor of your choice; Beware: environment variables overwrite the values obtained from the config file (for an accurate description of the config see backend/README.md)

```bash
cd mietmiez && nano backend-config.yml
```

Navigate in the directory and start the containers

```bash
docker compose up -d --build
```

In case you only want to try the app locally, find the api on [http://localhost:8080](http://localhost:8080) and the website on port 3000.

Use a reverse proxy like traefik to secure the services with tls (traefik labels are provided in the `docker-compose.yml`)