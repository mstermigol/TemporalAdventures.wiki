# GitHub repository rules
- Do not directly modify the main branch.
- Remember to always to execute `git pull` before starting to work.
- Branches should be named following this guidelines:
  - `feature/{feature-name}`: For adding new features.
  - `bugfix/{short-description}`: For fixing bugs.
  - `refactor/{short-description}`: When enhancing or restructuring code.
  - `task/{short-description}`: For tasks on an issue.
  - Each task in an issue will be converted to a separate issue with its own branch (optional).
  - The description must be in kebab-case e.g. `feature/create-cart`
- Commits should follow this guidelines:
  - `fix {description}`: When fixing any bugs.
  - `add {description}`: When creating new functionalities.
  - `refactor {description}`: When enhancing or restructuring existing code.
  - Remember everything must be in lowercase.
- Each issue will have a branch linked.
- All issues should have the first letter in capital letter e.g. `Project structure`.
- All issues must be closed by creating a pull request and linking the issue. **Do not** close the issue manually.
- All pull requests will be reviewed by the architect.
- All pull request must have as reviewer the architect.
- All tasks will be assigned in the project linked to this repository as issues.

# General rules
- Use descriptive and meaningful names for all variables.
- Directory names must be in lowercase e.g. `views`.
- All variables will be in camelCase e.g. `viewData`.
- All methods must have a return type and each parameter (if there is any) must have its type too. Also they must be in camelCase e.g. 
```php 
public function setTitle(string $title): void {} 
```
- There will be 2 different CSS files one for all user related views `app.css` and another for all admin related views `admin.css`.
- This project's CSS will utilize Bootstrap framework for styling components and layout.
- At  the top of each file there must be a comment that shows the author/s of the file:
```php
/*
Author: Miguel Jaramillo
*/
```
or
```php
/*
Authors: Miguel Jaramillo and Sergio Cordoba
*/
```

# Controllers rules
- Never do an echo.
- The name of the controllers will be in PascalCase e.g. `HomeController.php`.
- When sending data to the view use `$viewData` which is an array.

# Models rules
- The name of the models will be in PascalCase e.g. `User.php`.
- Include a comment of this style where you describe the atributes, it's  type and description. Also remember that this attributes must be consistent with the ones in the class diagram e.g.
```php
     /**
     * ORDER ATTRIBUTES
     * $this->attributes['id'] - int - contains the order primary key (id)
     * $this->attributes['date'] - date - contains the order date
     * $this->attributes['total'] - int - contains the order total price
     * $this->attributes['created_at'] - string - contains the date of order creation
     * $this->attributes['updated_at'] - string - contains when the order was updated
     */
```
- All attributes will be in snake_case e.g. `is_staff`.
- Do not use setter for the `id` attribute.
- Create getters for the `created_at` and `updated_at` attributes. 

# Views rules
- All user views must extend from `layout.app`.
- All administrator views must extend from `layout.admin`.
- All views must be made from blade.
- Never open and close PHP tags.
- Do not use style tags.
- All the text must be in Lang. There will be 2 directories one for english `en` and one for spanish `es`. For each there will be 2 files one for all user related views text `app.php` and one for all administrator related views `admin.php`.
- To access attributes of an object use the getters e.g. `$order->getTotal()`.

# Routes rules
- All routes must be associated with a controller.
- All routes must follow this convention `Route::get('/', 'App\Http\Controllers\HomeController@index')->name('home.index');`.

# Interfaces rules
- Interface names will be in PascalCase e.g. `interface ImageStorage`.

# Lang
- All the keys will be in english.
- Example of the lang file:
```php
return [
    'destinations' => [
        'past' => 'Pasado',
        'present' => 'Presente',
        'future' => 'Futuro',
    ],
    'dates' => [
        'today' => 'Hoy',
        'yesterday' => 'Ayer',
        'tomorrow' => 'Mañana',
    ],
];
```
- Keys will be in snake_case `arrival_date`.
