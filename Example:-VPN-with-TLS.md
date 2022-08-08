## If you need to get a TLS certificate, the easiest way is to go through any public CA, such as LetsEncrypt

# server.yml
```yaml
tunnel:
    subnet: 192.168.3.0/24

server:
    listen: ":9000"
    tls:
        key: "key.pem" # This is the filename of a PEM formatted private key
        certificate: "cert.pem" # This is the filename of a PEM formatted certificate (with chain if applicable)
```

# client.yml
```yaml
client:
    server: "wss://example.com:9000"

    # Optional parameters, normally not necessary!
    tls:
        ca: "ca.pem" # Filename of PEM formatted CA (Certificate Authority) bundle in case the certificate is not signed by a default trusted one
        server-name: "example.com" # Server name to validate the certificate against (overrides the default one derived from the "server" setting)
```
