# Failed to open stream: Permission denied

If you see an error that reads:

```
PHP Fatal error:  Uncaught ErrorException: file_put_contents(C:\inetpub\inventory-booking-system\storage\framework\views/e7f509c7f6899f53d0181e35a36cd8077faaf6ce.php): Failed to open stream: Permission denied in C:\inetpub\inventory-booking-system\vendor\laravel\framework\src\Illuminate\Filesystem\Filesystem.php:190
```
Check that your `inventory-booking-system` folder has the [[correct permissions|Setup with IIS#set-folder-permissions]] set.

# Please provide a valid cache path

If you see an error that reads:

```
PHP Fatal error:  Uncaught InvalidArgumentException: Please provide a valid cache path. in C:\inetpub\inventory-booking-system\vendor\laravel\framework\src\Illuminate\View\Compilers\Compiler.php:66
```
Ensure that the following folders exist within your Inventory Booking System directory:
* storage
    * framework
        * sessions
        * views
        * cache

# 500 | SERVER ERROR
If you see a 500 Server Error, check the logs to find the error message:

The logs can be found in `<Your Inventory Booking System dir>\storage\logs\laravel.log`.

# No application encryption key has been specified
Ensure you have a `.env` file in your Inventory Booking System directory, and that it has a valid `APP_KEY` directive.

You can copy the [example .env file](https://github.com/Dragnogd/Inventory-Booking-System/blob/main/.env.template) into your folder.

# The php.ini file cannot be found. Make sure PHP is correctly registered with IIS.

Navigate to your PHP directory, make a copy of the `php.ini-development` file, and name it `php.ini`.

# Editing an item does nothing or displays "An unknown error has occurred"

Check that the **PUT verb** is set correctly in the [[IIS Handler Mappings|Setup-with-IIS#add-php-to-iis]].