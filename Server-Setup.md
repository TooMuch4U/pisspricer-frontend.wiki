Docker installation as per https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository

# Nginx Docker config
Created `/containers/frontend-serve` directory
Vue app files to serve in /var/www/ dir.


docker-compose.yml
```
web:
  image: nginx
  volumes:
   - ./templates:/etc/nginx/templates
   - /var/www:/app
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

Start the container with 
```bash
sudo docker-compose up -d
```
