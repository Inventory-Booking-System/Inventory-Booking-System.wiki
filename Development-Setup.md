In this guide we will prepare our environment for development and testing.

# Clone the Repo

```bash
git clone git@github.com:Dragnogd/Inventory-Booking-System.git
```

# Install a Web Server
The Inventory Booking System works with most web servers, including Apache, Nginx and IIS.

See [[Setup with IIS]] for general IIS setup instructions.

# Install PHP
Your choice of web server determines whether you need the thread safe or non thread safe version of PHP.

See [[Install PHP]] for detailed instructions.

# Install Composer
Composer is a PHP dependency manager used by the Inventory Booking System.

## To Install Composer on Windows

1. Download and run the [Composer](https://getcomposer.org/download/) Windows setup file

2. In the **Select Setup Install Mode** window, click **Install for all users**

3. In the **Composer Setup** window, on the **Installation Options** page, click **Next**

4. On the **Settings Check** page, select your installation of PHP from the dropdown menu.

    If your PHP installation is not listed, ensure that [PHP is in your PATH environment variable](#download-and-install-php), then exit and restart the Composer installer.

    Click **Next**

5. On the **Proxy Settings** page, if your server is behind a proxy, check **Use a proxy server to connect to the internet** and enter your proxy's url, e.g. `http://10.0.0.1:8080`. Click **Next**

6. On the **Ready to Install** page, click **Install**

    <details>
    <summary>Troubleshooting</summary>

    If the install fails with the below error, follow the [[Install Composer behind a Proxy|Install Composer behind a Proxy]] guide, then click **Retry**:

    ```
    The Composer installer script was not successful [exit code 1].

    OpenSSL failed with a 'certificate verify failed' error. This indicates a problem with the Certificate Authority file(s) on your system, which either cannot be found or may be out of date.

    Script Output:
    The "https://getcomposer.org/versions" file could not be downloaded: SSL operation failed with code 1. OpenSSL Error messages:
    error:1416F086:SSL routines:tls_process_server_certificate:certificate verify failed
    Failed to open stream: Cannot connect to HTTPS server through proxy
    ```
    </details>

7. On the **Information** page, click **Next**, then **Finish**

# Install MySQL

Follow the [[Install and Configure MySQL]] guide to install MySQL and secure access to it.