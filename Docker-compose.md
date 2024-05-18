## Guide to set up Laravel 10 with Apache and MySQL using Docker compose
This guide will walk you through the process of dockerizing a Laravel application using Docker Compose.

### Prerequisites

Make sure you have Docker installed on your system. You can download and install it from the official Docker website: [Docker](https://www.docker.com/get-started).

### Step 1: Set Up Dockerfile
Create a `Dockerfile` in the root directory of your Laravel application with the following content:

```Dockerfile
FROM php:8.2-apache

RUN apt-get update -y && apt-get install -y openssl zip unzip git \
    && docker-php-ext-install pdo_mysql \
    && a2enmod rewrite

RUN curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer

COPY . /var/www/html
COPY ./public/.htaccess /var/www/html/.htaccess

WORKDIR /var/www/html

RUN composer install \
    --ignore-platform-reqs \
    --no-interaction \
    --no-plugins \
    --no-scripts \
    --prefer-dist \
    --no-dev

RUN php artisan key:generate \
    && chown -R www-data:www-data storage \
    && chmod -R 755 storage \
    && php artisan storage:link \
    && sed -i 's!/var/www/html!/var/www/html/public!g' /etc/apache2/sites-available/000-default.conf
```
This Dockerfile provides step-by-step instructions for creating a Docker image that encapsulates a Laravel application. It starts with a base image containing PHP 8.2 and Apache, then installs necessary dependencies, copies application files, sets up permissions and configurations, installs Composer dependencies, generates Laravel keys, and configures Apache to serve the application.

### Step 2: Create a docker-compose.yml
Create a docker-compose.yml file in the root directory of your project with the following content:

```docker-compose.yml
services:
  laravel-apache:
    build:
      context: .
      dockerfile: Dockerfile
    restart: always
    depends_on:
      - mysql
    ports:
      - "80:80"
    entrypoint: sh -c "sleep 30 && php /var/www/html/artisan migrate && apache2-foreground"
    container_name: laravel-apache
    volumes:
      - laravel_images:/var/www/html/storage
    networks:
      - internal

  mysql:
    image: mysql:latest
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: temporaladventures
    ports:
      - "3306:3306"
    container_name: mysql
    volumes:
      - mysql_data:/var/lib/mysql
    networks:
      - internal

networks:
  internal:

volumes:
  mysql_data:
  laravel_images:
```

This docker-compose.yml file orchestrates the Docker containers needed for our Laravel application. It defines two services: "laravel-apache" for the Laravel application and "mysql" for the MySQL database. The "laravel-apache" service builds the Docker image using the specified Dockerfile, sets up port mapping to expose the application on port 80, configures an entrypoint command to run Laravel migrations after a brief delay, and establishes a volume for persistent storage. The "mysql" service pulls the MySQL image from Docker Hub, sets environment variables for root password and database name, and defines a volume for data persistence. Additionally, it sets up a custom Docker network for communication between containers.

Feel free to change the environment variables in the `mysql` service to suit your needs.

### Step 3: Configure the `.env` file
First, copy the `.env.example` file provided by Laravel and rename it to `.env`. This file serves as a template for your environment configurations. 
```Bash
mv .env.example .env
```
The `.env` file should look like this:
```.env
APP_NAME=Laravel
APP_ENV=local
APP_KEY=base64:f03OO4AraODqfvJah3wdXusAwAgKdGpwAletMSNDJSk=
APP_DEBUG=true
APP_URL=http://localhost

LOG_CHANNEL=stack
LOG_DEPRECATIONS_CHANNEL=null
LOG_LEVEL=debug

DB_CONNECTION=mysql
DB_HOST=mysql
DB_PORT=3306
DB_DATABASE=temporaladventures
DB_USERNAME=root
DB_PASSWORD=root

BROADCAST_DRIVER=log
CACHE_DRIVER=file
FILESYSTEM_DISK=local
QUEUE_CONNECTION=sync
SESSION_DRIVER=file
SESSION_LIFETIME=120

MEMCACHED_HOST=127.0.0.1

REDIS_HOST=127.0.0.1
REDIS_PASSWORD=null
REDIS_PORT=6379

MAIL_MAILER=smtp
MAIL_HOST=mailpit
MAIL_PORT=1025
MAIL_USERNAME=null
MAIL_PASSWORD=null
MAIL_ENCRYPTION=null
MAIL_FROM_ADDRESS="hello@example.com"
MAIL_FROM_NAME="${APP_NAME}"

AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_DEFAULT_REGION=us-east-1
AWS_BUCKET=
AWS_USE_PATH_STYLE_ENDPOINT=false

PUSHER_APP_ID=
PUSHER_APP_KEY=
PUSHER_APP_SECRET=
PUSHER_HOST=
PUSHER_PORT=443
PUSHER_SCHEME=https
PUSHER_APP_CLUSTER=mt1

VITE_APP_NAME="${APP_NAME}"
VITE_PUSHER_APP_KEY="${PUSHER_APP_KEY}"
VITE_PUSHER_HOST="${PUSHER_HOST}"
VITE_PUSHER_PORT="${PUSHER_PORT}"
VITE_PUSHER_SCHEME="${PUSHER_SCHEME}"
VITE_PUSHER_APP_CLUSTER="${PUSHER_APP_CLUSTER}"

```
To ensure proper connection between your Laravel application and the MySQL database service running in Docker containers, make the following adjustments in your `.env` file:

- **DB_HOST:** Change the value of `DB_HOST` to match the name of the MySQL service defined in your `docker-compose.yml` file. If the service name is `mysql` as in your configuration, set `DB_HOST=mysql`.

- **DB_DATABASE:** Set `DB_DATABASE` to the name of your MySQL database specified in `docker-compose.yml`. In this case, it's `temporaladventures`.

- **DB_PASSWORD:** Update `DB_PASSWORD` to match the password specified for the MySQL root user in your `docker-compose.yml` file. If it's set to `root`, the value should be `root`.




### Step 4: Build and run Docker containers
Run the following command in the root directory of your project to build and start the Docker containers:
```Bash
sudo docker compose up --build -d
```
This command will build the Docker images defined in the docker-compose.yml and start the containers.

### Step 5: Enjoy your dockerized Laravel application
Wait for a few seconds and you have your application ready to be used :)

### Step 6 (optional): Seed your database
If you want to seed your database with some initial data, you can run the following command to enter into the laravel container:
```Bash 
sudo docker exec -it laravel-apache bash
```
Remember, if you used a different container name you should replace `laravel-apache` with the name of your container.

Once you are inside the container, you can run the following command to seed your database:
```Bash
php artisan db:seed
```
This command will populate your database with the data specified in your seeders.

### Bonus: Watchtower container
You can also add a Watchtower service to your docker-compose.yml file to automatically update your Docker containers when new images are available. **Remember**, for this to work you need to have your images in docker hub and specify them in the docker-compose.yml. This is the configuration for the Watchtower service that you would add to the docker-compose.yml file:

```Watchtower service
  watchtower:
    image: containrrr/watchtower
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    networks:
      - internal
    command: --interval 600
```

`--interval` is the time in seconds that Watchtower will check for new images. In this case, it will check every 10 minutes.

This is how the dockerc-compose.yml file would look like with the Watchtower service added:
```docker-compose.yml
services:
  laravel-apache:
    image: mstermigol/laravel-apache:latest
    restart: always
    depends_on:
      - mysql
    ports:
      - "80:80"
    entrypoint: sh -c "sleep 30 && php /var/www/html/artisan migrate && apache2-foreground"
    container_name: laravel-apache
    volumes:
      - laravel_images:/var/www/html/storage
    networks:
      - internal

  mysql:
    image: mysql:latest
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: temporaladventures
    ports:
      - "3306:3306"
    container_name: mysql
    volumes:
      - mysql_data:/var/lib/mysql
    networks:
      - internal

  watchtower:
    image: containrrr/watchtower
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    networks:
      - internal
    command: --interval 600

networks:
  internal:

volumes:
  mysql_data:
  laravel_images:
```

Replace `mstermigol/laravel-apache:latest` with your image name and tag.