This guide details the installation of PHP 8.1, which has been tested with the
Inventory Booking System.

Your choice of web server determines whether you need the thread safe or non thread safe version of PHP. For IIS, we'll use the Non Thread Safe version.

## To Install PHP on Windows

1. Open the [PHP for Windows](https://windows.php.net/download/) download page and download the latest **PHP 8.1 Non Thread Safe** zip package

2. Extract the package to a folder of your choice e.g. `C:\PHP\8.1\`

3. From the **Start** menu, open **Settings**, click **System**, click **About**, then click **Advanced system settings**

4. In the **System Properties** window, select the **Advanced** tab and click **Environment Variables...**

5. Under **System variables**, select **Path** and click **Edit**

6. In the **Edit environment variable** window, click **New** and add the path to your PHP installation folder, e.g. `C:\PHP\8.1\`, then click **OK**

7. In the **Environment Variables** window, click **OK**

8. To verify that PHP installed successfully, open a new PowerShell window and run `php -v`  
You should see an output like this:

    ```powershell
    PS C:\Windows\System32\WindowsPowerShell\v1.0> php -v
    PHP 8.1.13 (cli) (built: Nov 22 2022 15:44:26) (NTS Visual C++ 2019 x64)
    Copyright (c) The PHP Group
    Zend Engine v4.1.13, Copyright (c) Zend Technologies
        with Xdebug v3.2.0, Copyright (c) 2002-2022, by Derick Rethans
    ```
