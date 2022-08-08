## This setup requires you to be comfortable with either setting up your own TLS CA, or access to one that will sign client certificates.

# server.yml
```yaml
tunnel:
    subnet: 192.168.3.0/24

server:
    listen: ":9000"
    enable-http3: true # Specify this if you want to use WebTransport as well
    tls:
        key: "key.pem" # Filename of a PEM formatted private key
        certificate: "cert.pem" # Filename of a PEM formatted certificate (with chain if applicable)
        client-ca: "client-ca.pem" # Filename of the CA that signed all client certificates
```

# client.yml
```yaml
client:
    server: "wss://example.com:9000"
    # If you set enable-http3 in the server, you can use "webtransport://" instead of "wss://"

    tls:
        key: "client-key.pem" # Filename of a PEM formatted private key
        certificate: "client-cert.pem" # Filename of a PEM formatted certificate

        # Optional parameters, normally not necessary!
        ca: "ca.pem" # Filename of PEM formatted CA (Certificate Authority) bundle in case the certificate is not signed by a default trusted one
        server-name: "example.com" # Server name to validate the certificate against (overrides the default one derived from the "server" setting)
```
