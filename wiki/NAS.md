# NAS (Synology, QNAP and others)

The image runs on NAS units, including those with old vendor kernels such as Synology DSM on 4.4 or 5.10.

## What you set

NAS kernels (Synology DSM on 4.4 and on 5.10 alike) are built without nftables. The image then programs its kill switch with iptables-legacy; it chooses this by itself and says so in the log (`Firewall backend: iptables-legacy (kernel … has no nftables)`). A container cannot load kernel modules, so load them on the host once per boot (a boot-up task run as root):

```bash
for m in tun ip_tables iptable_filter iptable_mangle iptable_nat ip6_tables ip6table_filter ip6table_mangle; do /sbin/modprobe "$m"; done
```

`iptable_nat` is needed for [[Gateway Mode]] only. Give the container the tun device (`devices: [/dev/net/tun]`). If the device node is missing on the host, create it in the same task: `mkdir -p /dev/net; [ -c /dev/net/tun ] || mknod /dev/net/tun c 10 200; chmod 600 /dev/net/tun`.

## What the image handles by itself

What such a kernel cannot do, and what the image does instead:

| Missing in the kernel | Effect |
|---|---|
| nftables | the kill switch is built with iptables-legacy: the same rules and the same guarantee ([Security Model](Security-Model#firewall-backend)) |
| TTL / hop-limit target | `TTL_SET` is skipped with a warning |
| IPv6 NAT table | With `GATEWAY_NAT6=true` (the default) the IPv6 of gateway clients is not forwarded, and with `GATEWAY_DNS` other than `off` their IPv6 DNS is dropped. One warning each; it is never sent out un-NATed. IPv4 is unaffected, the container's own IPv6 through the tunnel works, and `GATEWAY_NAT6=false` still routes client IPv6 |
| ip6tables not loaded at all | IPv6 is switched off for the whole container, with a warning. With `IPV6_MODE=require` or `CONNECT_FAMILY=ipv6` the container stops instead |

An older Docker, as NAS vendors ship it, does not tell a container which resolvers its built-in DNS forwards to. The image deals with that too: the server's name is still resolved before the first connection — see [Security Model](Security-Model#the-bootstrap-dns-hole--lifecycle).

## Docker Compose

For Synology **Container Manager** (Project → Create, paste the file) or `docker compose` over SSH, after the boot-up task above:

```yaml
services:
  vpn:
    image: azinchen/openconnect-client:latest
    container_name: vpn
    restart: unless-stopped
    cap_add: [NET_ADMIN]
    devices: [/dev/net/tun]
    environment:
      - URL=https://vpn.example.com
      - USER=alex
      - PASS=secret
      - NETWORK=192.168.1.0/24            # your LAN: reach published ports of the apps behind the VPN
    ports:
      - "8080:8080"                       # ports of the applications that share this network

  app:
    image: your/app
    network_mode: service:vpn             # everything the app sends goes through the tunnel
    depends_on: [vpn]
```

The rest is as in [[Getting Started]] and [[Docker Compose Examples]].

## Tested

Every change to the image is tested on a Docker host with a NAS-like 4.4 kernel: no nftables, an older Docker, and without the netfilter modules a NAS vendor kernel lacks (TTL target, IPv6 NAT). The tests cover connecting, the kill switch, gateway mode and its DNS modes, local network access, failover, and the container on a bridge network.

## Troubleshooting

`No usable firewall: the host kernel has neither nftables nor iptables` in the log means the modules above are not loaded. See [[Troubleshooting]].
