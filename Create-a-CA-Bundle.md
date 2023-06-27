A Certificate Authority bundle helps your system know which SSL certificate 
issuers it can trust. If you're using a self-signed certificate for your proxy, 
you'll need to adjust settings in tools like Composer and NPM to trust your 
certificate authority. These tools have their own predefined certificate 
authorities, separate from the ones on your system.

When creating a CA bundle, we need to include "real world" certificate 
authorities, so that any domains that don't use your proxy's certificate can 
still be accessed.

# Obtain your CA certificate
If you don't have a copy of the certificate, you can probably find it on your
system.

## Windows
If your server already has the root certificate installed:

1. Select **Run** from the **Start** menu, and then enter `certlm.msc`

2. Under **Certificates - Local Computer**, expand **Trusted Root Certification Authorities** and select **Certificates**

3. Search for your proxy's certificate, and double click it

4. Open the **Details** tab, click **Copy to File...** then **Next**

5. Select **Base-64 encoded X.509 (.CER)** then **Next**

6. Select a destination file name, and click **Next** then **Finish**

# Prepare your CA certificate bundle
We'll add our certificate to the end of Mozilla's bundle so that other CAs are 
still trusted.

1. Download the [Mozilla CA certificate bundle](https://curl.se/docs/caextract.html)

2. Following the format of the other certificates, add a comment with a friendly 
name for the certificate

3. Open your CA certificate file and paste the contents at the bottom of the 
Mozilla bundle

    Your bundle file should now look like this:

    ```
    [...]
    SGVsbG8sIGRpZG4ndCBleHBlY3QgeW91IHRvIGJlIGhlcmU=
    -----END CERTIFICATE-----

    My Proxy CA
    ====================================
    -----BEGIN CERTIFICATE-----
    VGhpcyBpc24ndCBhIHJlYWwgY2VydGlmaWNhdGUuIFlvdSdsbCBuZWVkIHlvdXIgb3duIQ
    [...]
    ```
