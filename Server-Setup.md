Docker installation as per https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository

# Nginx Docker config
Created `/containers/nginx` directory
Vue app files to serve in /var/www/main dir.


docker-compose.yml
```
web:
  image: nginx
  volumes:
   - ./templates:/etc/nginx/templates
   - /var/www:/app
  ports:
   - "80:8080"
```

./templates/frontend.conf.template
```
server {
    listen      8080;
    server_name  localhost;

    charset utf-8;

    location / {
        root /app/main;
        try_files $uri $uri/ /index.html;
    }
}
```

Start the container with 
```bash
sudo docker-compose up -d
```
