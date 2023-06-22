Internet Information Services (IIS) is a web server created by Microsoft. IIS
requires some configuration before it will work with the Inventory Booking 
System.

This guide gives step by step instructions on setting up the Inventory Booking
System with IIS. If you already have IIS installed, you may need to perform
some of the configuration detailed in this guide.

# Install IIS

## To install IIS on Windows Server 2019

1. Open **Server Manager** from the **Start** menu

2. In **Server Manager**, select **Dashboard**, and click **Add roles and features**

3. In the **Add Roles and Features Wizard**, on the **Before You Begin** page, click **Next**

4. On the **Installation Type** page, select **Role-based or feature-based installation** and click **Next**

5. On the **Server Selection** page, select **Select a server from the server pool**, select your server, and click **Next**

6. On the **Server Roles** page, check **Web Server (IIS)**

7. Expand **Web Server (IIS)**, expand **Web Server**, expand **Application Development**, check **CGI**, and click **Next**

8. On the **Features** page, click **Next**

9. On the **Confirmation** page, click **Install**

10. To verify that IIS installed successfully, navigate to **http://localhost** in a web browser.  

    You should see the default IIS Welcome page

5. Download and install [URL Rewrite Module](https://www.iis.net/downloads/microsoft/url-rewrite)

## To install IIS on Windows 10

1. Open **Turn Windows features on or off** from the **Start** menu

2. Check **Internet Information Services**

3. Expand **Internet Information Services**, expand **World Wide Web Services**, expand **Application Development Features**, check **CGI**, and click **OK**

4. To verify that IIS installed successfully, navigate to **http://localhost** in a web browser.  

    You should see the default IIS Welcome page

5. Download and install [URL Rewrite Module](https://www.iis.net/downloads/microsoft/url-rewrite)

# Download and install PHP

This guide details the installation of PHP 8.1, which has been tested with the
Inventory Booking System.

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

# Add PHP to IIS

1. Download and install [PHP Manager](https://www.iis.net/downloads/community/2018/05/php-manager-150-for-iis-10)

2. Open **Internet Information Services (IIS) Manager** from the **Start Menu**

3. Expand the hostname of your server in the **Connections** pane, then double click **Handler Mappings**

4. In the **Actions** pane, click **Add Module Mapping**

5. In **Request path**, type `*.php`

6. In the **Module** dropdown, select **FastCgiModule**

7. In **Executable**, type the full path to `php-cgi.exe`, e.g. `C:\PHP\8.1\php-cgi.exe`

8. In **Name**, type a name for the mapping, e.g. `PHP-8.1 FastCGI`

9. Click **Request Restrictions...**

10. In the **Request Restrictions** window, select the **Verbs** tab, click **All verbs**, and then click **OK**

11. In the **Add Module Mapping** window, click **OK**

12. If you're shown a prompt asking `Do you want to create a FastCGI application for this executable?`, click **Yes**

# Install MySQL

MySQL is a relational database management system, that we'll use to store the Inventory Booking System data.

Follow the [[Install and Configure MySQL]] guide to install MySQL and secure access to it.

# Download and add Inventory Booking System to IIS

While this guide only covers setup with HTTP, we recommend setting up HTTPS, as
passwords and user session tokens are sent to the server.

## Download Inventory Booking System

1. Open the Inventory Booking System [download page](https://github.com/Dragnogd/Inventory-Booking-System/releases/latest) and download the latest `Inventory-Booking-System.zip` package.  

    This is a stripped-down bundle that only includes the files required to host the website

2. Create a new folder at `C:\inetpub\inventory-booking-system\` and extract the package there

## Set folder permissions

1. Right click the `inventory-booking-system` folder and click **Properties**

2. In the **inventory-booking-system Properties** window, select the **Security** tab, and click **Edit...**

3. In the **Permissions for inventory-booking-system** window, click **Add...**

4. In the **Select Users, Computers, Service Accounts or Groups** window, click **Locations...**

5. In the **Locations** window, select your server, and click **OK**

6. In the **Select Users or Groups** window, type `IIS_IUSRS` in the **Enter the object names to select** box, and click **Check Names**

    If successful, your server name should be auto-filled, and the text underlined, e.g.
    <pre><u>BOOKING-01\IIS_IUSRS</u></pre>

    Click **OK**

7. In the **Permissions for inventory-booking-system** window, select **IIS_IUSRS** and check the **Allow** box for:

    * Modify
    * Read & execute
    * List folder contents
    * Read
    * Write
    
    Click **OK**

8. In the **inventory-booking-system Properties** window, click **OK**

## Add to IIS

3. Open **Internet Information Services (IIS) Manager** from the **Start Menu**

4. In the **Connections** pane, Expand the hostname of your server, right-click the **Sites** node and click **Add Website...**

5. In the **Add Website** window, type `Inventory Booking System` in the **Site Name** box

6. In the **Physical path** box, type `C:\inetpub\inventory-booking-system\public`

7. In the **Type** dropdown, select **http**

8. In the **IP address** and **Port** dropdowns, select the IP and port you want the server to listen on.  

    If you set a custom **Host name**, you will also need to create a DNS record
that points to your server

9. Click **OK**

10. In the **Connections** pane, expand **Sites**, select `Inventory Booking System` and double click **PHP Manager**

11. Under **PHP Extensions**, click **Enable or disable an extension**

12. Enable the following extensions:

    * php_fileinfo.dll
    * php_pdo_mysql.dll
    * php_mysqli.dll

## Configure Inventory Booking System

1. Open a web browser and navigate to your site.

    You should see the **Inventory Booking System Installer** page. If not, check the [[Troubleshooting common errors]] guide.

    Click **Check Requirements**

2. On the **Server Requirements** page, all requirements should already be met. If not, manually resolve these issues before continuing.

    Click **Check Permissions**

3. On the **Permissions** page, all permissions should already be set. If not, follow the [set folder permissions](#set-folder-permissions) guide

    Click **Configure Environment**

4. On the **Guided .env Wizard** page on the **Environment** tab, set your app's base url

    If you aren't using port 80 for http or port 443 for https, also set the port number here, e.g. `http://127.0.0.1:8080`

    Click **Setup Database**

5. On the **Database** tab, select **mysql** from the **Database Connection** dropdown, set your database server's IP or hostname and port.

    Enter `inventory_booking_system` in the **Database Name** box

    Enter the database user name and password, in our case we'll use the `inventory_booking_system` user which we created earlier.

    Click **Setup Mail**

6. On the **Mail** tab, enter the details for your mail server, and click **Setup Account**

7. On the **Account** tab, enter your details to create a new user account. You'll be able to create more accounts when setup is complete.

    Click **Install**
    