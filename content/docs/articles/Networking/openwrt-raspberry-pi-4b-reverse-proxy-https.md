---
weight: 13
title: "OpenWrt on a Raspberry PI 4B: HTTPS for All Services with a Reverse Proxy"
aiAssisted: true
---
# OpenWrt on a Raspberry PI 4B: HTTPS for All Services with a Reverse Proxy

{{% hint info %}}
**Built and tested in December 2026** on OpenWrt 25.12.5 with Docker 29.6.1, Docker Compose v5.1.4 and Traefik 3.8.2
(the image `traefik:v3.8.2`). I wrote this article first and then followed it step by step on my own router, so the
output below is what the commands really printed.
{{% /hint %}}

After a few parts of this series, I have three web interfaces at home: [Gitea](openwrt-raspberry-pi-4b-gitea) and
[qBittorrent](openwrt-raspberry-pi-4b-bittorrent-vpn) on the router, and [LibreChat](openwrt-raspberry-pi-4b-librechat)
on a small PC in the LAN. All of them run on plain HTTP, and each of them has an address of its own kind:
`http://gitea.lan/`, `http://torrent.lan:8080` and `http://chat.lan`. This has a few disadvantages:

- Passwords and session cookies travel unencrypted through the LAN.
- Chrome on Android starts a Google search for `chat.lan`, unless `http://` is typed in front of it.
- Browsers only give a website access to the microphone over HTTPS, so voice input in LibreChat does not work.
- One of the addresses needs a port number, the others do not.

This article puts one [reverse proxy](https://en.wikipedia.org/wiki/Reverse_proxy) in front of all of them. It runs on
the router, has one certificate for all names and passes each request on to the right service, no matter whether it
runs on the router or on another machine in the LAN:

| Before | After |
|---|---|
| `http://chat.lan` | `https://chat.home.example.com` |
| `http://gitea.lan/` | `https://gitea.home.example.com` |
| `http://torrent.lan:8080` | `https://torrent.home.example.com` |

Nothing of this becomes reachable from the internet. The names only exist on the DNS server of the router, and they
only work in the LAN and through the [WireGuard server](openwrt-raspberry-pi-4b-wireguard).

The article builds on [Dynamic DNS with AWS Route 53](openwrt-raspberry-pi-4b-ddns-route53), because the certificate
needs a real domain, and on the network pattern of the [Gitea article](openwrt-raspberry-pi-4b-gitea). If you haven't
read these two yet, I strongly suggest doing so now.

(Note: As in the other parts, `home.example.com` stands for the public name of my router. The domain, the hosted zone
ID and the access key in this article are made up)

## How it fits together

{{< mermaid >}}
flowchart LR
  phone["Phone<br/>in the tunnel"] -- "HTTPS" --> fw
  pc["PC, phones and tablets<br/>in the LAN"] -- "HTTPS" --> fw
  subgraph pi["Router - OpenWrt"]
    fw["Routing,<br/>firewall"]
    dns["dnsmasq<br/>*.home.example.com<br/>= 10.0.204.2"]
    subgraph pn["br-proxy - zone proxy - 10.0.204.0/24"]
      traefik["Traefik<br/>10.0.204.2<br/>TCP 80 and 443"]
    end
    gitea["Gitea<br/>10.0.203.2:80"]
    qbt["qBittorrent<br/>10.0.0.1:8080"]
    fw --> traefik
    traefik -- "gitea." --> gitea
    traefik -- "torrent." --> qbt
  end
  traefik -- "chat." --> chat["LibreChat<br/>PC in the LAN<br/>10.0.0.196:80"]
  traefik -. "certificate" .-> le["Let's Encrypt"]
  traefik -. "TXT record" .-> r53["AWS Route 53"]
{{< /mermaid >}}

| | Value |
|---|---|
| Proxy | [Traefik](https://traefik.io/traefik/), one container |
| Names | `*.home.example.com`, a wildcard entry in dnsmasq on the router, not in public DNS |
| Certificate | One wildcard certificate from [Let's Encrypt](https://letsencrypt.org/), renewed automatically |
| Bridge | `br-proxy` |
| Subnet | `10.0.204.0/24`, the router is `10.0.204.1` |
| Traefik | `10.0.204.2`, TCP ports 80 and 443 |
| fw4 zone | `proxy`: input reject, forward reject, single rules only |
| From the LAN and the tunnel | TCP ports 80 and 443 on `10.0.204.2` |
| To the services | one rule per service, for exactly one address and port |
| To the internet | TCP 443 and DNS, for the certificate |
| From the internet | nothing |

A few decisions behind this:

- **An address of its own.** On `10.0.0.1`, ports 80 and 443 are taken by LuCI. With Docker's routed mode, which the
  Gitea article explains in detail, the proxy gets its own address with both standard ports, and LuCI stays where it
  is. If the proxy ever breaks, I can still reach the router and repair it.
- **A wildcard certificate.** Every certificate is published in the
  [Certificate Transparency](https://en.wikipedia.org/wiki/Certificate_Transparency) logs, which anybody can search.
  With one certificate per name, the names of all my services would be in there. The wildcard only shows
  `*.home.example.com`. It also means that a new service needs no new certificate.
- **The DNS challenge.** Let's Encrypt has to verify that the domain is mine. The usual way is a file on a web server
  which is reachable from the internet, and that is exactly what I do not want. With the
  [DNS challenge](https://letsencrypt.org/docs/challenge-types/#dns-01-challenge), Traefik creates a TXT record in
  Route 53 instead, and no port has to be opened. It is also the only challenge which allows wildcards.
- **Traefik.** It supports Route 53 in its official image. Other proxies such as Caddy or nginx would do as well, but
  for Route 53 they need an additional plugin or a second program for the certificate.

## AWS: a user for the certificate

Traefik needs an access key which may create the TXT record. I did not reuse the key of the dynamic DNS user
`openwrt-ddns`. That one may change the A and AAAA record of the router, and neither of the two should be able to do
the job of the other. As in the dynamic DNS article, I use the AWS CLI in PowerShell on my PC, after `aws login`.

### 1. The policy

The policy follows the example in the
[documentation of lego](https://go-acme.github.io/lego/dns/route53/), the library Traefik uses for this. I saved it as
`route53-acme.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "route53:GetChange",
      "Resource": "arn:aws:route53:::change/*"
    },
    {
      "Effect": "Allow",
      "Action": "route53:ListResourceRecordSets",
      "Resource": "arn:aws:route53:::hostedzone/Z0123456789EXAMPLE"
    },
    {
      "Effect": "Allow",
      "Action": "route53:ChangeResourceRecordSets",
      "Resource": "arn:aws:route53:::hostedzone/Z0123456789EXAMPLE",
      "Condition": {
        "ForAllValues:StringEquals": {
          "route53:ChangeResourceRecordSetsNormalizedRecordNames": [
            "_acme-challenge.home.example.com"
          ],
          "route53:ChangeResourceRecordSetsRecordTypes": ["TXT"]
        }
      }
    }
  ]
}
```

(Note: Replace `home.example.com` with your own name, and `Z0123456789EXAMPLE` with the ID of your hosted zone. How to
find the ID is described in the [dynamic DNS article](openwrt-raspberry-pi-4b-ddns-route53#2-the-hosted-zone))

The key can change exactly one record, the TXT record Let's Encrypt looks at. The example of lego also contains
`route53:ListHostedZonesByName` for all zones. I left it out, since I configure the ID of the zone below, and Traefik
does not have to search for it.

### 2. The user

```shell
PS C:\> aws iam create-user --user-name router-acme `
  --query 'User.UserName' --output text
PS C:\> aws iam put-user-policy --user-name router-acme `
  --policy-name route53-acme --policy-document file://route53-acme.json
```

The access key follows further below, once the router is ready to receive it.

## Preparing the router

### 1. A backup

Before I change the firewall and DNS, I save the configuration of both:

```shell
root@OpenWrt:~# mkdir -p /root/pre-proxy
root@OpenWrt:~# cp /etc/config/firewall /etc/config/dhcp /root/pre-proxy/
```

### 2. The firewall zone

As in the other articles, the firewall comes first, so that the container is never reachable without it. The zone
`proxy` rejects everything, and single rules open what is needed:

```shell
root@OpenWrt:~# uci batch <<EOF
set firewall.proxy=zone
set firewall.proxy.name='proxy'
add_list firewall.proxy.device='br-proxy'
set firewall.proxy.input='REJECT'
set firewall.proxy.output='ACCEPT'
set firewall.proxy.forward='REJECT'
set firewall.proxy_lan=rule
set firewall.proxy_lan.name='Allow-Proxy'
set firewall.proxy_lan.src='lan'
set firewall.proxy_lan.dest='proxy'
set firewall.proxy_lan.dest_ip='10.0.204.2'
set firewall.proxy_lan.proto='tcp'
set firewall.proxy_lan.dest_port='80 443'
set firewall.proxy_lan.target='ACCEPT'
set firewall.proxy_vpn=rule
set firewall.proxy_vpn.name='Allow-Proxy-VPN'
set firewall.proxy_vpn.src='vpn'
set firewall.proxy_vpn.dest='proxy'
set firewall.proxy_vpn.dest_ip='10.0.204.2'
set firewall.proxy_vpn.proto='tcp'
set firewall.proxy_vpn.dest_port='80 443'
set firewall.proxy_vpn.target='ACCEPT'
set firewall.proxy_https=rule
set firewall.proxy_https.name='Allow-Proxy-Internet-HTTPS'
set firewall.proxy_https.src='proxy'
set firewall.proxy_https.dest='wan'
set firewall.proxy_https.family='ipv4'
set firewall.proxy_https.proto='tcp'
set firewall.proxy_https.dest_port='443'
set firewall.proxy_https.target='ACCEPT'
set firewall.proxy_dns=rule
set firewall.proxy_dns.name='Allow-Proxy-Internet-DNS'
set firewall.proxy_dns.src='proxy'
set firewall.proxy_dns.dest='wan'
set firewall.proxy_dns.family='ipv4'
set firewall.proxy_dns.proto='tcp udp'
set firewall.proxy_dns.dest_port='53'
set firewall.proxy_dns.target='ACCEPT'
EOF
```

These are the rules for the way in, and for the way out to the internet. The proxy needs HTTPS for the APIs of Let's
Encrypt and Route 53, and DNS to check whether the TXT record has arrived at the name servers of AWS.

Then one rule per service, each for exactly one address and one port:

```shell
root@OpenWrt:~# uci batch <<EOF
set firewall.proxy_chat=rule
set firewall.proxy_chat.name='Allow-Proxy-LibreChat'
set firewall.proxy_chat.src='proxy'
set firewall.proxy_chat.dest='lan'
set firewall.proxy_chat.dest_ip='10.0.0.196'
set firewall.proxy_chat.proto='tcp'
set firewall.proxy_chat.dest_port='80'
set firewall.proxy_chat.target='ACCEPT'
set firewall.proxy_gitea=rule
set firewall.proxy_gitea.name='Allow-Proxy-Gitea'
set firewall.proxy_gitea.src='proxy'
set firewall.proxy_gitea.dest='gitea'
set firewall.proxy_gitea.dest_ip='10.0.203.2'
set firewall.proxy_gitea.proto='tcp'
set firewall.proxy_gitea.dest_port='80'
set firewall.proxy_gitea.target='ACCEPT'
set firewall.proxy_torrent=rule
set firewall.proxy_torrent.name='Allow-Proxy-Torrent'
set firewall.proxy_torrent.src='proxy'
set firewall.proxy_torrent.dest='torrent'
set firewall.proxy_torrent.dest_ip='10.0.200.2'
set firewall.proxy_torrent.proto='tcp'
set firewall.proxy_torrent.dest_port='8080'
set firewall.proxy_torrent.target='ACCEPT'
EOF
root@OpenWrt:~# uci commit firewall
root@OpenWrt:~# service firewall restart
root@OpenWrt:~# fw4 check
Ruleset passes nftables check.
```

The rule for qBittorrent contains `10.0.200.2`, although the proxy will connect to `10.0.0.1:8080`. This is the same as
for the LAN: Docker rewrites the destination before the firewall looks at the packet, as described in the
[BitTorrent article](openwrt-raspberry-pi-4b-bittorrent-vpn).

### 3. The directories

Everything goes into `/opt/proxy` on the data partition:

```text
/opt/proxy/
  compose.yaml            the container and its network
  traefik.yaml            the static configuration: ports and certificate
  dynamic/services.yaml   the names and where they lead to
  route53.env             the AWS access key
  acme/acme.json          the certificate and its private key
```

Traefik will not run as root. I gave it the user ID `65532`, which does not exist on the router and therefore does not
own anything else:

```shell
root@OpenWrt:~# mkdir -p /opt/proxy/dynamic /opt/proxy/acme
root@OpenWrt:~# chown 65532:65532 /opt/proxy/acme
root@OpenWrt:~# chmod 700 /opt/proxy/acme
```

### 4. The access key

The secret key is only shown once, when it is created. I did not want it on my screen or in a shell history, so the
router gets a small script first, which reads the key from its standard input and writes it to `route53.env`:

```shell
root@OpenWrt:~# cat > /opt/proxy/save-key.sh <<'EOF'
#!/bin/sh
# Reads "<key id> <secret>" from stdin and writes route53.env.
umask 077
set -- $(tr '\t' ' ' | tr -cd 'A-Za-z0-9/+ ')
if [ ${#1} -lt 16 ] || [ ${#2} -ne 40 ]; then
  echo "This is not an AWS access key. Nothing changed."
  exit 1
fi
cat > /opt/proxy/route53.env <<END
AWS_ACCESS_KEY_ID=$1
AWS_SECRET_ACCESS_KEY=$2
AWS_REGION=us-east-1
AWS_HOSTED_ZONE_ID=Z0123456789EXAMPLE
END
echo "Key $1 saved."
EOF
root@OpenWrt:~# chmod 700 /opt/proxy/save-key.sh
```

On the PC, the output of the AWS CLI then goes directly into this script:

```shell
PS C:\> aws iam create-access-key --user-name router-acme `
  --query 'AccessKey.[AccessKeyId,SecretAccessKey]' --output text `
  | ssh root@10.0.0.1 /opt/proxy/save-key.sh
Key AKIAIOSFODNN7EXAMPLE saved.
```

Only the key ID is printed, which is not a secret. `tr -cd` removes everything which cannot be part of a key, such as
the carriage return the AWS CLI for Windows puts at the end of the line. Route 53 is a global service, but the library
insists on a region, so `AWS_REGION` can be any.

## Traefik

### 1. The static configuration

```shell
root@OpenWrt:~# cat > /opt/proxy/traefik.yaml <<'EOF'
global:
  checkNewVersion: false
  sendAnonymousUsage: false
  aliasHeadersStrategy: delete

log:
  level: INFO
  noColor: true

entryPoints:
  web:
    address: ":80"
  websecure:
    address: ":443"
    transport:
      respondingTimeouts:
        readTimeout: 10m
    http:
      tls:
        certResolver: letsencrypt
        domains:
          - main: "*.home.example.com"

providers:
  file:
    directory: /etc/traefik/dynamic

certificatesResolvers:
  letsencrypt:
    acme:
      # Staging first. Remove this line for real certificates.
      caServer: https://acme-staging-v02.api.letsencrypt.org/directory
      storage: /acme/acme.json
      dnsChallenge:
        provider: route53
        resolvers:
          - "1.1.1.1:53"
          - "8.8.8.8:53"
EOF
```

A few notes on this file:

- **Staging first.** Let's Encrypt limits how many certificates and failed attempts it accepts per domain. Its
  [staging environment](https://letsencrypt.org/docs/staging-environment/) has much higher limits, but no browser
  trusts its certificates. So I test everything with it first and switch afterwards.
- **The agreement.** Traefik registers an account with Let's Encrypt on the first start, and by doing so accepts its
  [subscriber agreement](https://letsencrypt.org/repository/). A mail address is optional. I left it out.
- **`resolvers`** are needed here. Without them, Traefik asks the DNS server of the router for the TXT record, and the
  router answers everything below `home.example.com` itself, as configured in the next section.
- **`aliasHeadersStrategy: delete`** closes a loophole. Traefik tells each service in headers such as `X-Forwarded-For`
  who is really asking. Some web servers treat `X_Forwarded_For` as the same header, so a client could send a fake one.
  Without this setting, Traefik passes it on and logs a warning about it on every start.
- **`readTimeout`** is the time a browser has to send its whole request. The default is 60 seconds, which is not enough
  for a large upload over a slow connection.

### 2. The services

The second file describes the names and where they lead to:

```shell
root@OpenWrt:~# cat > /opt/proxy/dynamic/services.yaml <<'EOF'
http:
  routers:
    chat:
      rule: Host(`chat.home.example.com`)
      entryPoints: [websecure]
      service: chat
    gitea:
      rule: Host(`gitea.home.example.com`)
      entryPoints: [websecure]
      service: gitea
    torrent:
      rule: Host(`torrent.home.example.com`)
      entryPoints: [websecure]
      service: torrent
    # Plain HTTP: redirect every name to HTTPS.
    to-https:
      rule: PathPrefix(`/`)
      priority: 1
      entryPoints: [web]
      middlewares: [to-https]
      service: noop@internal
    # The old address of LibreChat.
    chat-lan:
      rule: Host(`chat.lan`)
      entryPoints: [web]
      middlewares: [chat-lan]
      service: noop@internal

  middlewares:
    to-https:
      redirectScheme:
        scheme: https
        permanent: true
    chat-lan:
      redirectRegex:
        regex: "^http://chat\\.lan/(.*)"
        replacement: "https://chat.home.example.com/${1}"

  services:
    chat:
      loadBalancer:
        servers:
          - url: http://10.0.0.196:80
    gitea:
      loadBalancer:
        servers:
          - url: http://10.0.203.2:80
    torrent:
      loadBalancer:
        servers:
          - url: http://10.0.0.1:8080
EOF
```

Each service has a router, which matches the name in the request, and a service, which says where the request goes.
Whether the target is a container on the router or another machine in the LAN makes no difference here. Traefik watches
this directory and applies changes without a restart.

### 3. The compose file

```shell
root@OpenWrt:~# cat > /opt/proxy/compose.yaml <<'EOF'
services:
  traefik:
    image: traefik:v3.8.2
    container_name: traefik
    user: "65532:65532"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    sysctls:
      - net.ipv4.ip_unprivileged_port_start=80
    networks:
      proxy:
        ipv4_address: 10.0.204.2
    ports:
      - 0.0.0.0::80
      - 0.0.0.0::443
    env_file: route53.env
    environment:
      - TZ=Australia/Sydney
    volumes:
      - /opt/proxy/traefik.yaml:/etc/traefik/traefik.yaml:ro
      - /opt/proxy/dynamic:/etc/traefik/dynamic:ro
      - /opt/proxy/acme:/acme
    mem_limit: 256m
    restart: unless-stopped

networks:
  proxy:
    name: proxy
    driver: bridge
    enable_ipv6: false
    driver_opts:
      com.docker.network.bridge.name: br-proxy
      com.docker.network.bridge.gateway_mode_ipv4: routed
    ipam:
      config:
        - subnet: 10.0.204.0/24
          gateway: 10.0.204.1
EOF
```

The network is the same pattern as for Gitea: a fixed bridge name for the firewall, the routed mode, and the port
mappings in the form `0.0.0.0::80`, so that Docker does not open random ports on IPv6. The proxy sees every password
and every cookie of all services, so I restricted the container as far as possible. It runs without root, without any
capabilities and with a read-only file system. The Docker socket, which many examples for Traefik mount into the
container, is not there. Whoever controls that socket controls the router.

## Starting it

```shell
root@OpenWrt:~# cd /opt/proxy
root@OpenWrt:/opt/proxy# docker-compose pull -q
root@OpenWrt:/opt/proxy# docker-compose up -d
 Network proxy Creating
 Network proxy Created
 Container traefik Creating
 traefik Your kernel does not support swap limit capabilities or the cgroup is not mounted. Memory limited without swap.
 Container traefik Created
 Container traefik Starting
 Container traefik Started
```

The warning about swap is the one explained in the [Docker article](openwrt-raspberry-pi-4b-docker). The certificate
takes a moment, because the TXT record has to arrive at all name servers of AWS first. On my router, it took two
minutes:

```shell
root@OpenWrt:/opt/proxy# docker logs traefik 2>&1 | grep lego
2026-12-11T17:22:01+11:00 INF Obtaining bundled SAN certificate. domains=*.home.example.com lib=lego
2026-12-11T17:22:02+11:00 INF Use solver. domain=*.home.example.com lib=lego type=dns-01
2026-12-11T17:22:02+11:00 INF dns01: preparing to solve the challenge. domain=*.home.example.com lib=lego
2026-12-11T17:23:03+11:00 INF dns01: trying to solve the challenge. domain=*.home.example.com lib=lego
2026-12-11T17:23:03+11:00 INF dns01: waiting for record propagation domain=*.home.example.com interval=4000 lib=lego timeout=120000
2026-12-11T17:23:13+11:00 INF The server validated our request. domain=*.home.example.com lib=lego
2026-12-11T17:23:13+11:00 INF dns01: cleaning DNS-01 challenge. domain=*.home.example.com lib=lego
2026-12-11T17:23:48+11:00 INF Validations succeeded; requesting certificates. domains=*.home.example.com lib=lego
2026-12-11T17:23:56+11:00 INF Waiting for certificates. domains=*.home.example.com interval=500 lib=lego timeout=30000
2026-12-11T17:24:00+11:00 INF Server responded with a certificate. domains=*.home.example.com lib=lego
```

If an error shows up here instead, it is usually the policy (`AccessDenied`), the ID of the hosted zone, or the rule for
DNS in the firewall.

## The real certificate

With the test certificate in place, I know that the access key, the firewall rules and the DNS challenge work. For the
real one, the line with the staging server is removed. `acme.json` has to go as well, otherwise Traefik keeps the test
certificate, which is still valid for months from its point of view:

```shell
root@OpenWrt:/opt/proxy# sed -i '/Staging first/d; /caServer/d' traefik.yaml
root@OpenWrt:/opt/proxy# docker-compose down
root@OpenWrt:/opt/proxy# rm acme/acme.json
root@OpenWrt:/opt/proxy# docker-compose up -d
```

About two minutes later, the proxy has a certificate which every browser trusts. `openssl` on the router (the package
`openssl-util`) shows it:

```shell
root@OpenWrt:~# echo | openssl s_client -connect 10.0.204.2:443 \
  -servername chat.home.example.com 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates
subject=CN=*.home.example.com
issuer=C=US, O=Let's Encrypt, CN=YR1
notBefore=Dec 11 05:28:04 2026 GMT
notAfter=Mar 11 05:28:03 2027 GMT
```

It is valid for 90 days. Traefik checks it regularly and is supposed to renew it on its own about 30 days before it
expires. A restart of the container keeps the certificate, since it is stored in `acme.json`.

(Note: The first renewal is due in February 2027, so I have not seen one yet)

## The names

Until now, nothing in the LAN knows about the proxy. One DNS entry on the router changes that:

```shell
root@OpenWrt:~# uci add_list \
  dhcp.@dnsmasq[0].address='/*.home.example.com/10.0.204.2'
root@OpenWrt:~# uci commit dhcp
root@OpenWrt:~# service dnsmasq restart
root@OpenWrt:~# nslookup chat.home.example.com 127.0.0.1
Server:    127.0.0.1
Address:  127.0.0.1:53

Name:  chat.home.example.com
Address: 10.0.204.2

Non-authoritative answer:

```

The entry covers every name below `home.example.com`, so a new service does not need another one. A name which Traefik
does not know ends in its page "404 page not found".

**Warning!**

**The `*.` at the beginning is important. Most examples on the internet use `/home.example.com/10.0.204.2`, which also
matches `home.example.com` itself. In my setup, this is the public name of the router. In the LAN, it would then point
to the proxy instead of the WAN address, and the WireGuard clients would no longer find the router while they are at
home.**

I tested both forms in a second dnsmasq process on another port before I changed anything:

| Entry | `home.example.com` | `chat.home.example.com` |
|---|---|---|
| `/home.example.com/10.0.204.2` | `10.0.204.2`, wrong | `10.0.204.2` |
| `/*.home.example.com/10.0.204.2` | the WAN address | `10.0.204.2` |

In LuCI, the entry is in Network → DNS, in the field **Addresses**.

Please note, the names only work for devices which use the router as their DNS server. A phone with a fixed provider
under "Private DNS", or a browser with its own "Secure DNS" provider, does not ask the router and will not find them.

## The services behind the proxy

### 1. LibreChat

LibreChat has to know its new address. It builds its links from it, and it also decides about its login cookie with it.
On plain HTTP, I had to switch off the `Secure` flag of this cookie with `SESSION_COOKIE_SECURE=false`. With HTTPS, this
line has to go, so that the browser never sends the cookie unencrypted again:

```shell
user@m90q:~$ cd ~/librechat
user@m90q:~/librechat$ sed -i \
  -e 's|^DOMAIN_CLIENT=.*|DOMAIN_CLIENT=https://chat.home.example.com|' \
  -e 's|^DOMAIN_SERVER=.*|DOMAIN_SERVER=https://chat.home.example.com|' \
  -e '/^SESSION_COOKIE_SECURE=/d' .env
user@m90q:~/librechat$ docker compose up -d --force-recreate api
```

The old name `chat.lan` still points to the server itself. I changed it to the proxy, which redirects it to the new
address with the router `chat-lan` from the configuration above. Old bookmarks keep working this way:

```shell
root@OpenWrt:~# uci set dhcp.chat.ip='10.0.204.2'
root@OpenWrt:~# uci commit dhcp
root@OpenWrt:~# service dnsmasq reload
```

Everybody has to log in once more, since the browser treats the new address as a different website.

### 2. Gitea

Gitea needs no change. It recognizes from the headers of the proxy under which address it was opened, and uses this
address in its links. `http://gitea.lan/` still works as before, next to the new name.

Please note, the proxy only handles HTTP. Git over SSH does not go through it, so the clone address stays
`git@gitea.lan:owner/repo.git`.

### 3. qBittorrent

qBittorrent works right away, but there is a catch. It blocks an address after a few failed logins, and behind the proxy,
all requests come from the same address. This is the line my test with a wrong password left in its log:

```text
(W) 2026-12-11T17:27:08 - WebAPI login failure. Reason: invalid credentials, attempt count: 1, IP: ::ffff:10.0.204.2, username: nobody
```

`10.0.204.2` is the proxy. A few typos on one device would lock out everybody. qBittorrent can read the real address
from the headers of the proxy instead, if it is told which proxy to trust. The setting is in Tools → Options →
**Web UI** → "Enable reverse proxy support". I set it in the configuration file, which qBittorrent overwrites when it
exits, so it has to be stopped first:

```shell
root@OpenWrt:~# cd /opt/torrent/qbittorrent/qBittorrent
root@OpenWrt:/opt/torrent/qbittorrent/qBittorrent# docker stop qbittorrent
root@OpenWrt:/opt/torrent/qbittorrent/qBittorrent# sed -i \
  -e '/^\[WebUI\]/a TrustedReverseProxiesList=10.0.204.2' \
  -e '/^\[WebUI\]/a ReverseProxySupportEnabled=true' qBittorrent.conf
root@OpenWrt:/opt/torrent/qbittorrent/qBittorrent# docker start qbittorrent
```

The next wrong password came from my PC, and qBittorrent now blames the right device:

```text
(W) 2026-12-11T17:28:43 - WebAPI login failure. Reason: invalid credentials, attempt count: 1, IP: 10.0.0.218, username: nobody
```

Trusting a header for something like this needs some care. My qBittorrent does not ask for a password on connections
from `127.0.0.1`, so a client which sends a fake `X-Forwarded-For: 127.0.0.1` might get in without one. I tried this
with six variants of the header, including `X_Forwarded_For`, through the proxy, and also directly on port 8080. All of
them were refused with HTTP 403. Traefik replaces the headers of the client with its own, and qBittorrent only believes
them from `10.0.204.2`.

## Adding another service

This is where the generic setup pays off. A new service needs neither a new certificate nor a new DNS entry, only two
things: a firewall rule, so that the proxy may reach it, and a name in the configuration of Traefik. I tried it with
[whoami](https://github.com/traefik/whoami), a tiny web server which prints the request it receives, on the PC in the
LAN:

```shell
user@m90q:~$ docker run -d --rm --name whoami -p 8081:80 traefik/whoami
```

The firewall rule on the router:

```shell
root@OpenWrt:~# uci batch <<EOF
set firewall.proxy_whoami=rule
set firewall.proxy_whoami.name='Allow-Proxy-Whoami'
set firewall.proxy_whoami.src='proxy'
set firewall.proxy_whoami.dest='lan'
set firewall.proxy_whoami.dest_ip='10.0.0.196'
set firewall.proxy_whoami.proto='tcp'
set firewall.proxy_whoami.dest_port='8081'
set firewall.proxy_whoami.target='ACCEPT'
EOF
root@OpenWrt:~# uci commit firewall
root@OpenWrt:~# service firewall restart
```

Traefik reads every file in `dynamic/`, so the new name can go into a file of its own:

```shell
root@OpenWrt:~# cat > /opt/proxy/dynamic/whoami.yaml <<'EOF'
http:
  routers:
    whoami:
      rule: Host(`whoami.home.example.com`)
      entryPoints: [websecure]
      service: whoami
  services:
    whoami:
      loadBalancer:
        servers:
          - url: http://10.0.0.196:8081
EOF
```

A few seconds later, without restarting anything, the name works from my PC:

```text
Hostname: 1b9dae4d8469
IP: 127.0.0.1
IP: ::1
IP: 172.17.0.2
RemoteAddr: 10.0.204.2:44610
GET / HTTP/1.1
Host: whoami.home.example.com
User-Agent: curl/8.7.1
Accept: */*
Accept-Encoding: gzip
X-Forwarded-For: 10.0.0.218
X-Forwarded-Host: whoami.home.example.com
X-Forwarded-Port: 443
X-Forwarded-Proto: https
X-Forwarded-Server: c76ea93b14c1
X-Real-Ip: 10.0.0.218
```

`X-Forwarded-For` contains the address of my PC, so each service can still tell who is asking. Afterwards, I removed the
test again:

```shell
root@OpenWrt:~# rm /opt/proxy/dynamic/whoami.yaml
root@OpenWrt:~# uci delete firewall.proxy_whoami
root@OpenWrt:~# uci commit firewall
root@OpenWrt:~# service firewall restart
```

For a service in a Docker network of the router, `dest` is the zone of that network instead of `lan`, as in the rules
for Gitea and qBittorrent.

## Tests

The names, from my Windows PC in the LAN, the phone and on the router:

| Test | Result |
|---|---|
| `https://chat.`, `https://gitea.` and `https://torrent.home.example.com` | HTTP 200 each, certificate trusted |
| `http://chat.home.example.com` | Redirect to the same page on HTTPS |
| `http://chat.lan` | Redirect to `https://chat.home.example.com` |
| `http://gitea.lan/` and `http://torrent.lan:8080` | Still work as before |
| `https://chat.home.example.com` on the phone, through the WireGuard tunnel | Works, including the microphone |
| `home.example.com` on the router's DNS server | Still the WAN address |
| `chat.home.example.com` on the public DNS server `1.1.1.1` | Does not exist |
| Connection with TLS 1.1 | Refused |
| Restart of the container | Same certificate, no new request to Let's Encrypt |
| `docker stats` | 25MB of 256MB |

And what the proxy can reach, with `nc -z -w 3` from inside its container:

| From | To | Result |
|---|---|---|
| Traefik | LibreChat, Gitea and qBittorrent on their web ports | Open |
| Traefik | Internet, port 443 | Open |
| Traefik | Internet, port 80 | Blocked |
| Traefik | SSH on the router, on Gitea and on the PC with LibreChat | Blocked |
| Traefik | LuCI, on `10.0.0.1` and on `10.0.204.1` | Blocked |
| Traefik | My NAS in the LAN | Blocked |
| Gitea | The proxy | Blocked |
| The torrent network | The proxy | Blocked |

For the access key, I used the policy simulator of AWS (`aws iam simulate-principal-policy`). Changing the TXT record
`_acme-challenge.home.example.com` is allowed. Changing the A record or a TXT record of `home.example.com` is denied.

Please note, HTTPS only gives LibreChat access to the microphone. On my phone, the speech recognition of the browser then
still returned no text. What solved it is a Whisper server next to LibreChat, as described in the
[LibreChat article](openwrt-raspberry-pi-4b-librechat#voice-input-with-whisper).

## Security considerations

- **The proxy sees everything.** Passwords, cookies and chats pass through it unencrypted, so it is the most sensitive
  container on the router. It has to be updated when Traefik publishes a security fix. I fixed the version in the compose
  file, so this does not happen on its own.
- **The access key** is stored in plain text in `/opt/proxy/route53.env`, readable by root only. Whoever gets it cannot
  change the address of the router, but could request certificates for `home.example.com` and its subdomains.
- **The private key of the certificate** is in `/opt/proxy/acme/acme.json`. A backup of `/opt/proxy` contains both, so it
  has to be treated like a password.
- **The old addresses are still there.** `http://gitea.lan/`, `http://torrent.lan:8080` and `http://10.0.0.196` still
  answer without encryption. I keep them as a way in, in case the proxy is down, but use the new names for everything
  with a password.
- **The last part of the way to LibreChat is not encrypted.** The proxy talks plain HTTP to the PC in the LAN. The
  connection between the phone or PC and the router, which includes the Wi-Fi, is encrypted.
- **LuCI is not behind the proxy.** It would work the same way, but it is the one page which can change everything on
  the router, and it has to be reachable when the proxy is broken. It stays at `10.0.0.1`.

## Files to keep across upgrades

Nothing to add to `/etc/sysupgrade.conf`. The zone, its rules and the DNS entry are part of the uci configuration.
Everything else is under `/opt/proxy` on the data partition, which a firmware upgrade does not touch. Keep in mind that
the uci backup does not contain this directory.

## Summary and next steps

One Traefik container on the router now serves all my web interfaces under `*.home.example.com`, with a single wildcard
certificate which Let's Encrypt issues through a TXT record in Route 53. It does not matter whether a service runs in a
Docker network of the router or on another machine in the LAN. Nothing is reachable from the internet, and the names do
not even exist there. The proxy can only reach the services I allow it to, and a new one needs a firewall rule and a few
lines of configuration. It uses about 25MB of memory, which the PI hardly notices.

The next steps are a backup of `/opt`, which also covers Gitea, and a look at the first renewal of the certificate in
February. How the new network fits in with all the others is shown in
[Network Architecture](openwrt-raspberry-pi-4b-network-architecture).
