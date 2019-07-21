# Using HTTPs/TLS for the REST API and Web Interface

HTTPs/TLS support is built into nzyme and not hard to configure. This guide and the TLS implementation is based on the work already done by [Graylog](https://www.graylog.org/) and has seen quite a lot of successful production use.

**Note that you can always use an nginx or any other webserver for local TLS termination if that fits your operations workflow better.**

## Requirements

You only need:

* A X.509 certificate
* A private key in PKCS#8 format
* Below is a guide that describes how to create a self-signed X.509 certificate and PKCS#8 private key.

## Generating a self-signed TLS certificate and key

If you want to use a self-signed certificate, all you need is a recent version of `openssl`. This should come pre-installed on most Linux distributions.

Start by creating a file called `openssl-nzyme.cnf`:

```
[req]
distinguished_name = req_distinguished_name
x509_extensions = v3_req
prompt = no

# Details about the issuer of the certificate
[req_distinguished_name]
C = US
ST = Some-State
L = Some-City
O = My Company
OU = My Division
CN = graylog.example.com

[v3_req]
keyUsage = keyEncipherment, dataEncipherment
extendedKeyUsage = serverAuth
subjectAltName = @alt_names

# IP addresses and DNS names the certificate should include
# Use IP.### for IP addresses and DNS.### for DNS names,
# with "###" being a consecutive number.
[alt_names]
IP.1 = 203.0.113.42
DNS.1 = nzyme.example.com
```

Adapt the `[req_distinguished_name]` and `[alt_names]` parts of the configuration file to fit your environment.

Next, we create the private key and certificate, valid for 365 days:

```
openssl req -x509 -days 365 -nodes -newkey rsa:2048 -config openssl-nzyme.cnf -keyout pkcs5-plain.pem -out cert.pem
```

The last step is to convert the key to the required PKCS#8 format:

```
openssl pkcs8 -in pkcs5-plain.pem -topk8 -nocrypt -out key.pem
```

You can delete the temporary `pkcs5-plain.pem` key file:

```
rm pkcs5-plain.pem
```

## Configuring nzyme

No matter if your certificate is self-signed or not, you should have a `cert` and a `key` file now. All you have to do is to enable TLS and point nzyme to the two files:

```
interfaces: {
  rest_listen_uri: "https://0.0.0.0:22900/"
  http_external_uri: "https://nzyme.example.org:22900/"
  use_tls: true
  tls_certificate_path: /path/to/cert.pem
  tls_key_path: /path/to/key.pem
}
```

Note that the `rest_listen_uri` and `http_external_uri` changed to use HTTPs. If you forget to do this, nzyme will complain and refuse to start up.

Start up nzyme with the new configuration and you should be able to access it via HTTPs.

## Need help?

Please create a GitHub issue if you should get stuck somewhere or something doesn't seem to work. There are many key and certificate formats out there and we might be able to help with converting them and then add the instructions to this page.
