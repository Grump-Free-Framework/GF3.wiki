# Structure

- A module must be held in it's own folder in the `app/modules` folder.
- A module must have a controller.php file
- A module may contain any of the following, but they are not required
  - a `views` folder, containing `.htm` files that can be rendered for the user
  - a `models` folder, which can be used to interact with a database
  - a `beforeroute.php` or `afterroute.php` file
    - These files will be ran before or after a specific module controller is loaded
  - a `beforeroute_global.php` or `afterroute_global.php` file
    - These files will be ran before or after any module controller is loaded

# Anatomy of a Module

Create a folder for the module in `app/modules`. For the documentation, I will be calling the module `home`.

## `controller.php`

Inside of the module folder, create a file called `controller.php`. Make sure to change the namespace to match the folder name of the module.

controller.php:

```
<?php
namespace modules\home;
class controller extends \Controller {

	public function get() {
                //load/interact with models
                //set variables usable view
                //load view
		die('hello world');
	}

}
```

This is the most basic form of a controller. If I accessed this controller with the url `example.com/home`, I would get a message on a plain white background that says "hello world".

Notice the method I used is `get()`. This is because GF3 runs a method based on the HTTP Method that was used to access the page.

You can also specify a specific method to run in in the URL used to access the page. For example, I could add another method called `another_page()`, and access it with the url `example.com/home/another_page`

### Handling POST submissions

Since GF3 runs a method based on the HTTP Method used, if you render a form through a `get()` method, the following POST request will be sent to a `post()` method.

If you are submitting a form from a custom method, such as `another_page()` from the example above, you will have to explicitly check if the user has just submitted a form, like below.

```
public function another_page() {
        //load/interact with models
	if($this->f3->VERB == "POST") {
                //load/interact with models
		//handle POST request
		die();
	}
        //set variables usable view
        //load view
}

```





