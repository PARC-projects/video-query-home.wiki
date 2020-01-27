The Web Client application is served in an [NGNIX](https://www.nginx.com/) container. It is recommended that you either update the provided [nginx.conf](https://github.com/PARC-projects/video-query-client-web/blob/master/nginx.conf) prior to building the container to suit your deployment needs, or you proxy external traffic coming from your own web-server to exposed endpoint provided by the container. 

1. Build the application (check settings in environment.prod.ts first, including the api url)

```bash
ng build --prod 
```

2. Build the docker image

```bash
docker-compose build
```

3. Launch containers

```bash
docker-compose up
```

For convenience, you can also run the following from npm.

1. Build application & container

```bash
npm run build:docker
```

2. Launch containers

```bash
npm run start:docker
```

Once the container is running, the application is exposed at `http://localhost:3000`