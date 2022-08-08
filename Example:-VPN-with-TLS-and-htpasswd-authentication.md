## If you need to get a TLS certificate, the easiest way is to go through any public CA, such as LetsEncrypt

## Setting up htpasswd file

You can use the `htpasswd` command for this. On Ubuntu this is in the package `apache2-utils`.

First, you create a new file with your first user: `htpasswd -B -c example.htpasswd username`

To add users, you run the command like this: `htpasswd -B example.htpasswd otheruser` (note the lack of `-c`)

# server.yml
```yaml
tunnel:
    subnet: 192.168.3.0/24

server:
    listen: ":9000"
    enable-http3: true # Specify this if you want to use WebTransport as well
    authenticator:
        type: "htpasswd"
        config: "example.htpasswd" # Filename of a file in htpasswd format. Created as outlined above.
    tls:
        key: "key.pem" # Filename of a PEM formatted private key
        certificate: "cert.pem" # Filename of a PEM formatted certificate (with chain if applicable)
```

# client.yml
```yaml
client:
    server: "wss://username:password@example.com:9000"
    # If you set enable-http3 in the server, you can use "webtransport://" instead of "wss://"

    # Optional parameters, normally not necessary!
    tls:
        ca: "ca.pem" # Filename of PEM formatted CA (Certificate Authority) bundle in case the certificate is not signed by a default trusted one
        server-name: "example.com" # Server name to validate the certificate against (overrides the default one derived from the "server" setting)
```
