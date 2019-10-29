The API is served by [https://gunicorn.org/](Gunicorn) and proxied to [NGNIX](https://www.nginx.com/) for client consumption. It is recommended that you either update the provided [nginx.conf](https://github.com/PARC-projects/video-query-api/blob/master/nginx/nginx.conf) prior to building the container to suit your deployment needs, or you proxy external traffic coming from your own web-server to exposed endpoint provided by the container.

1. Build the docker containers

```bash
docker-compose build
```

2. Run containers

```bash
docker-compose up
```

Once the container is running, the application is exposed at `http://localhost:1337`