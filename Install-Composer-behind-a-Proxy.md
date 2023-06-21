If your Composer install fails with the following error, and your computer needs a proxy to access the internet, you need to configure PHP to use your proxy's CA certificate.

```
The Composer installer script was not successful [exit code 1].

OpenSSL failed with a 'certificate verify failed' error. This indicates a problem with the Certificate Authority file(s) on your system, which either cannot be found or may be out of date.

Script Output:
The "https://getcomposer.org/versions" file could not be downloaded: SSL operation failed with code 1. OpenSSL Error messages:
error:1416F086:SSL routines:tls_process_server_certificate:certificate verify failed
Failed to open stream: Cannot connect to HTTPS server through proxy
```


To do this, you need to prepare a CA certificate bundle in PEM format, with your proxy's CA certificate added. 

# Obtain your CA certificate

## Windows
If your server already has the root certificate installed:

1. Select **Run** from the **Start** menu, and then enter `certlm.msc`
2. Under **Certificates - Local Computer**, expand **Trusted Root Certification Authorities** and select **Certificates**
3. Search for your proxy's certificate, and double click it
3. Open the **Details** tab, click **Copy to File...** then **Next**
4. Select **Base-64 encoded X.509 (.CER)** then **Next**
5. Select a destination file name, and click **Next** then **Finish**

# Prepare your CA certificate bundle
We'll add our certificate to Mozilla's bundle so that other CAs are still trusted by PHP.

1. Download the [Mozilla CA certificate bundle](https://curl.se/docs/caextract.html)
2. Following the format of the other certificates, add a comment with a friendly name for the certificate
3. Open your CA certificate file and paste the contents at the bottom of the Mozilla bundle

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

# Add your bundle to PHP

1. Save the bundle to your PHP install directory
2. Edit your `php.ini` file and search for a directive called `curl.cainfo`. This line may be commented out with a `;` at the beginning of the line. Uncomment the line and set the value to your file's absolute path:
```ini
[curl]
; A default value for the CURLOPT_CAINFO option. This is required to be an
; absolute path.
curl.cainfo=C:\Dev\php\v8.1.13\ca-bundle.crt
```

2. Find the directive called `openssl.cafile`, uncomment if necessary and set it's value to your file's absolute path:

```ini
[openssl]
; The location of a Certificate Authority (CA) file on the local filesystem
; to use when verifying the identity of SSL/TLS peers. Most users should
; not specify a value for this directive as PHP will attempt to use the
; OS-managed cert stores in its absence. If specified, this value may still
; be overridden on a per-stream basis via the "cafile" SSL stream context
; option.
openssl.cafile=C:\Dev\php\v8.1.13\ca-bundle.crt
```