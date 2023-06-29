The Inventory Booking System has been tested with MySQL 8, which this guide 
covers. The database can be installed on your application server, or on a 
separate server if you wish.

# Install MySQL

We'll install the MySQL server and the command line shell to create and set user permissions.

## To install MySQL 8 on Windows

1. Download and run the [MySQL 8 Installer](https://dev.mysql.com/downloads/installer/)

2. On the **Choosing a Setup Type** page, select **Custom**, and click **Next**  

3. On the **Select Products** page, expand **MySQL Servers > MySQL Server > MySQL Server 8.x**, select **MySQL Server 8.x.x - X64** and click the green add arrow

    Expand **Applications > MySQL Shell 8.x**, select **MySQL Shell 8.x.x - X64** and click the green add arrow

    Both **MySQL Server 8.x.x - X64** and **MySQL Shell 8.x.x - x64** should now be listed under **Products To Be Installed**

    Click **Next**

4. On the **Installation** page, click **Execute**, then **Next** when the install
completes

5. On the **Product Configuration** page, click **Next**

6. On the **Type and Networking** page, select an appropriate **Config Type**
for your server  

7. Under **Connectivity**, the default options are appropriate for most
scenarios.

    Take note of the **port number** as we'll need it later. Do not expose this port to the internet. 
    
    If you're installing MySQL on the same server as your web server, you can uncheck **Open Windows Firewall ports for network access**. 

    Click **Next**

8. On the **Authentication Method** page, select **Use Strong Password Encryption for Authentication** and click **Next**

9. On the **Accounts and Roles** page, create and confirm a new **MySQL Root Password**, then click **Next**

10. On the **Windows Service** page, the default options are appropriate for most scenarios. Click **Next**

11. On the **Server File Permissions** page, select **Yes, grant full access to the user running the Windows Service (if applicable) and the administrators group only. Other users and groups will not have access**, then click **Next**

12. On the **Apply Configuration** page, click **Execute**, then when the configuration completes, click **Finish**

13. On the **Product Configuration** page, click **Next**

14. On the **Installation Complete** page, check **Start MySQL Shell after setup**, then click **Finish**

# Set MySQL permissions
We'll create a MySQL user that can only access the Inventory Booking System database

If the MySQL shell isn't already open, open a new PowerShell window and run `mysqlsh`

1. In the MySQL Shell, type `\sql` and press **Enter** to switch to SQL mode.

2. Type `\connect root@<your server ip>` and press **Enter**

    Enter the password you created during the install wizard, and press **Enter**

3. Create a new user with the following statement, changing **host** to your web server's IP address or host, and **password** to a new password:

    <pre class="sql">CREATE USER 'inventory_booking_system'@'<b><u>host</u></b>' IDENTIFIED WITH mysql_native_password BY '<b><u>password</u></b>';</pre>

4. To verify your user was created successfully, run this query:

    ```sql
    SELECT user, host FROM mysql.user;
    ```

    In the output, double check the username and host are correct:

    ```sql
    mysql> SELECT user, host FROM mysql.user;
    +--------------------------+-----------+
    | user                     | host      |
    +--------------------------+-----------+
    | inventory_booking_system | 127.0.0.1 |  <-- our newly created user
    | mysql.infoschema         | localhost |
    | mysql.session            | localhost |
    | mysql.sys                | localhost |
    | root                     | localhost |
    +--------------------------+-----------+
    5 rows in set (0.00 sec)
    ```

5. Create a new database for the Inventory Booking System with this command:

    ```sql
    CREATE DATABASE inventory_booking_system;
    ```

6. Grant our newly created user permissions to access the database, changing **host** to your web server's IP or host:

    <pre>GRANT ALL PRIVILEGES ON inventory_booking_system.* TO 'inventory_booking_system'@'<b><u>host</u></b>';</pre>