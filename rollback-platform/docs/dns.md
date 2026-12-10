# DNS and the CA

The names under `*.dev.internal` are private. They are not set up by this
repository, but on the VPN that connects the control machine to the hosts
(match domain `internal`):

| Record             | Points to                       |
|--------------------|---------------------------------|
| `*.dev.internal`   | 100.83.52.191 (prgdlv-test)     |

Either as DNS records of the VPN itself, or with a small resolver registered as
the VPN's nameserver for the match domain `internal`, for example dnsmasq:

```
address=/dev.internal/100.83.52.191
```

## Trusting the CA

The gateway's certificate is signed by the platform's own CA. Install
`docs/ca/dev-root-ca.crt` into the operating system's trust store. On macOS:

```sh
sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain docs/ca/dev-root-ca.crt
```

Check: `curl https://app.dev.internal` succeeds without `-k`.
