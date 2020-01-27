The API is served by [Gunicorn](https://gunicorn.org/) and proxied to [NGNIX](https://www.nginx.com/) for client consumption. It is recommended that you either update the provided [nginx.conf](https://github.com/PARC-projects/video-query-api/blob/master/nginx/nginx.conf) prior to building the container to suit your deployment needs, or you proxy external traffic coming from your own web-server to exposed endpoint provided by the container.  

#### 1. Build the docker images

```bash
docker-compose build
```

#### 2. Run containers

```bash
docker-compose up
```
Verify that the user-defined Docker network named 'video-query-api_default' has the api-web at 172.22.0.3:
```
docker network inspect video-query-api_default
```
This IP address must match an entry for ALLOWED_HOSTS in settings.py.

#### 3. Create superuser if one does not already exist (use a separate terminal)
```bash
docker-compose run --no-deps web python manage.py createsuperuser
``` 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Follow the prompts to create an application admin user.  
  
#### Once the container is running, the application is exposed at [http://localhost:1337](http://localhost:1337). 
  
  
Note: src/entrypoint.sh needs to be executable. In some cases, after cloning the github repository the executable bit may not be set. In such cases, turn on execution using ```sudo chmod +x src/entrypoint.sh```.