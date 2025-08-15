# Caddy with Cloudflare DNS challenge

This is still a work in progress to use in my homelab.

You can use this on a Docker host running Portainer. Please create the ```Caddyfile``` and the ```data``` and ```config``` folders in ```/var/caddy``` on the host.

This could be in your Caddyfile:

```
example.com {
    reverse_proxy 192.168.1.100:8080
    tls {
        dns cloudflare {env.CLOUDFLARE_API_TOKEN}
    }
}
```

In your Cloudflare account create an API token with:

- Zone → DNS: Edit
- Zone → Zone: Read 