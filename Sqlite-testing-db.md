# Guide to set up a sqlite testing database for Laravel 10

## Pre-requisites
Create some tests for your Laravel application. You can learn how to do it [here](https://laravel.com/docs/10.x/testing).


## Step 1: Set up the sqlite testing database
Add the following snippet to your `./config/database.php` file inside connections array:

```php
...
    'connections' => [

        'testing' => [
            'driver' => 'sqlite',
            'database' => database_path('testing.sqlite'),
            'prefix' => '',
        ],
...
```

## Step 2: Set up the phpunit.xml file
Change this 2 lines in the `phpunit.xml`` file:

```xml
        <!-- <env name="DB_CONNECTION" value="sqlite"/> -->
        <!-- <env name="DB_DATABASE" value=":memory:"/> -->
```
And paste this instead:
```xml
        <env name="DB_CONNECTION" value="sqlite"/>
        <env name="DB_DATABASE" value="database/testing.sqlite"/>
```

## Step 3: Run the tests
First, run the following command to migrate the database:
```bash
php artisan migrate --database=testing
```
Then run the following command if you have any seeders:
```bash
php artisan db:seed --database=testing
```
Finally,run the tests with the following command:
```bash
php artisan test
```

