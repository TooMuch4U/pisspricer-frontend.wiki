Docker installation as per https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository

Create docker container for Vue.js frontend as per https://vuejs.org/v2/cookbook/dockerize-vuejs-app.html
created `/containers/frontend-serve` directory
Vue app files to serve in ./static dir.


docker-compose.yml
```
web:
  image: nginx
  volumes:
   - ./templates:/etc/nginx/templates
   - ./static:/app
  ports:
   - "8080:8080"
```

./templates/default.conf.template
```
server {
    listen       8080;
    server_name  localhost;

    charset utf-8;

    location / {
        root /app/;
    }
}
```

