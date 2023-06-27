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

# Create a Certificate Authority Bundle

Follow the [[Create a CA Bundle]] guide to create a Certificate Authority bundle that includes your proxy's certificate authority.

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