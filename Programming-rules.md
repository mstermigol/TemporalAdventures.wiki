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
     */
```
- Do not use setter for the id attribute.

# Views rules
- All user views must extend from `layout.app`.
- All administrator views must extend from `layout.admin`.
- All views must be made from blade.
- Never open and close PHP tags.
- Do not use style tags.
- Text must be in Lang.
- To access attributes of an object use the getters e.g. `$order->getTotal()`.

# Routes rules
- All routes must be associated with a controller.
- All routes must follow this convention `Route::get('/', 'App\Http\Controllers\HomeController@index')->name('home.index');`.