# Guide on how to create a GitHub Actions workflow that includes laravel pint, tests and pushing image to Docker Hub

## Pre-requisites
1. Follow the sqlite testing database guide [here](https://github.com/mstermigol/TemporalAdventures/wiki/Sqlite-testing-db) to set up a sqlite testing database for your Laravel application.
1. Create the following secrets in your repository with your Docker Hub credentials and database information:
    - `DB_HOST`: The host of your database.
    - `DB_DATABASE`: The name of your database.
    - `DB_PASSWORD`: The password of your database.
    - `DOCKERHUB_USER`: Your Docker Hub username.
    - `DOCKERHUB_PASS`: Your Docker Hub password.


## Step 1: Create the workflow file
Create a new file in your repository under `.github/workflows` directory with the following content:

```yaml
name: CI / Laravel Lint

on:
  push:
    branches: [ "main" ]

jobs:
  laravel-lint:

    runs-on: ubuntu-latest

    steps:
    - name: Copy Project Code
      uses: actions/checkout@v4

    - name: Setup PHP
      uses: shivammathur/setup-php@v2
      with:
        php-version: '8.2'

    - name: Copy .env
      run: php -r "file_exists('.env') || copy('.env.example', '.env');"

    - name: Install Dependencies
      run: composer install -q --no-ansi --no-interaction --no-scripts --no-progress --prefer-dist

    - name: Generate key
      run: php artisan key:generate

    - name: Execute Laravel Pint
      run: vendor/bin/pint

    - name: Commit and push changes if Pint modified files
      uses: stefanzweifel/git-auto-commit-action@v5
      with:
        commit_message: Refactor PHP Linting (Pint)
        skip_fetch: true

  tests:
    needs: laravel-lint

    runs-on: ubuntu-latest

    steps:
    - name: Copy Project Code
      uses: actions/checkout@v4

    - name: Setup PHP
      uses: shivammathur/setup-php@v2
      with:
        php-version: '8.2'

    - name: Copy .env
      run: php -r "file_exists('.env') || copy('.env.example', '.env');"

    - name: Install Dependencies
      run: composer install -q --no-ansi --no-interaction --no-scripts --no-progress --prefer-dist

    - name: Generate key
      run: php artisan key:generate

    - name: Execute migrations to test DB
      run: php artisan migrate --database=testing --force

    - name: Execute seeds to test DB
      run: php artisan db:seed --database=testing --force

    - name: Execute Laravel Tests
      run: php artisan test

  build:
    needs: tests

    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v4

    - name: Generate .env file
      run: |
        cp .env.example .env
        sed -i "s/DB_HOST=.*/DB_HOST=${{ secrets.DB_HOST }}/" .env
        sed -i "s/DB_DATABASE=.*/DB_DATABASE=${{ secrets.DB_DATABASE }}/" .env
        sed -i "s/DB_PASSWORD=.*/DB_PASSWORD=${{ secrets.DB_PASSWORD }}/" .env

    - name: docker login
      env:
        DOCKER_USER: ${{ secrets.DOCKERHUB_USER }}
        DOCKER_PASS: ${{ secrets.DOCKERHUB_PASS }}
      run: |
        docker login -u $DOCKER_USER -p $DOCKER_PASS

    - name: Build the Docker image
      run: docker build . --file Dockerfile --tag [YOUR_DOCKERHUB_REPO]:latest

    - name: Docker Push
      run: docker push [YOUR_DOCKERHUB_REPO]
```
**Note:** Replace `[YOUR_DOCKERHUB_REPO]` with your Docker Hub repository name.

This workflow file will lint your Laravel application, run the tests and push the Docker image to Docker Hub in a chain manner. 

In the `tests` job, you can remove the `php artisan db:seed --database=testing --force` line if you don't have any seeders.

The `build` job will generate the `.env` file with the database information, build the Docker image and push it to Docker Hub. It also asumes you have the dockerfile in the root of your repository and that the file is named `Dockerfile`.

## Step 2: Enjoy your workflow
Now, every time you push to the `main` branch, the workflow will run and lint your Laravel application, run the tests and push the Docker image to Docker Hub.
