# AZ DNS Forwarder

[![Build and publish DNS forwarder](https://github.com/smoonlee/az-dns-forwarder/actions/workflows/image.yml/badge.svg)](https://github.com/smoonlee/az-dns-forwarder/actions/workflows/image.yml)
[![Container image](https://img.shields.io/badge/GHCR-az--dns--forwarder-blue)](https://github.com/smoonlee/az-dns-forwarder/pkgs/container/az-dns-forwarder)

source project: https://github.com/whiteducksoftware/az-dns-forwarder

## Project Overview
This BIND server forwards DNS queries only to Azure DNS (`168.63.129.16`). It lets clients connected by site-to-site VPN or ExpressRoute resolve private names, including Private Link resources.

```mermaid
flowchart LR
    Clients[On-premises DNS] -->|VPN or ExpressRoute| ILB[Internal load balancer]
    ILB -->|UDP and TCP 53| BIND[BIND on AKS]
    BIND --> Azure[Azure DNS 168.63.129.16]
    Azure --> Zones[Linked private DNS zones]
```

![image](https://github.com/smoonlee/az-dns-forwarder/assets/22956963/0684b48b-b0d8-4cda-9097-a86a1fd5a1d6)

## Network requirements

- Link the private DNS zones to the VNet hosting the forwarder. Allow UDP and TCP port 53 from intended clients and from the forwarder to Azure DNS. Do not expose the service publicly.
- [BIND configuration](docker/named.conf) accepts IPv4 queries, recursion and cache access from `127.0.0.1` and RFC 1918 ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`). Adjust `trusted` for the source addresses BIND actually sees after NAT and rebuild. Use network rules to restrict access before NAT.
- Local DNSSEC validation remains disabled to preserve the existing private-zone behavior. The forwarder does not independently validate signatures. Zone transfers and remote controls are disabled.

## Images and updates

Dependabot checks GitHub Actions and the Alpine base image every Monday. Pull requests build and test the image without publishing. Changes under `docker/` or to the image workflow on `main` publish Linux AMD64 and ARM64 images to `ghcr.io/smoonlee/az-dns-forwarder`. Run the workflow manually on `main` to refresh BIND packages without an Alpine change.

After the first successful publish, `v1` tracks the current image. Alpine patch tags (such as `3.25.1`) and `sha-<full-commit>` identify the base version and source revision respectively. Rebuilds can move tags; pin a published digest for reproducible deployments. Check the image revision before using older Alpine tags.

## Local smoke test

```sh
docker build -t az-dns-forwarder:dev docker
docker run --rm -d --name dns-test -p 127.0.0.1:1053:53/udp -p 127.0.0.1:1053:53/tcp az-dns-forwarder:dev
dig @127.0.0.1 -p 1053 hostname.bind CH TXT +short
dig @127.0.0.1 -p 1053 hostname.bind CH TXT +short +tcp
docker logs dns-test
docker stop dns-test
```

Both queries should return `"az-dns-forwarder"`. Like the readiness check, these test BIND locally, not Azure connectivity. BIND runs in the foreground and writes logs to stderr.

## Azure Kubernetes Service

Wait for `v1` to be published and ensure AKS can pull it from GHCR. Use a Linux node pool and a load balancer that supports mixed TCP/UDP services.

```sh
kubectl apply -f https://raw.githubusercontent.com/smoonlee/az-dns-forwarder/main/deployAzDNSFwd.yaml
kubectl rollout status deployment/az-dns-forwarder
kubectl get service az-dns-forwarder
```

The [manifest](deployAzDNSFwd.yaml) runs three replicas behind an internal load balancer, prefers different nodes and zones, and requires two available replicas during voluntary disruptions. Each pod requests 250m CPU and 256 MiB RAM, with limits of 500m and 512 MiB. Tune these against load and the 128 MiB BIND cache. To pick up a new `v1` image, run `kubectl rollout restart deployment/az-dns-forwarder`.

Configure conditional forwarding on your DNS server to the service's private `EXTERNAL-IP`. From a connected client, replace the example address and name with your own and verify the expected private IP:

```sh
dig @10.0.0.10 myaccount.blob.core.windows.net A
dig @10.0.0.10 myaccount.blob.core.windows.net A +tcp
nslookup myaccount.blob.core.windows.net 10.0.0.10
```

## Azure Container Instances

For a single private instance use a subnet delegated to `Microsoft.ContainerInstance/containerGroups`. This CLI example exposes **UDP only**. Use AKS above when clients need TCP fallback.

```sh
az container create \
  --resource-group <your-rg> \
  --name dns-forwarder \
  --image ghcr.io/smoonlee/az-dns-forwarder:v1 \
  --cpu 1 \
  --memory 0.5 \
  --restart-policy always \
  --vnet <your-vnet> \
  --subnet <your-subnet> \
  --ip-address private \
  --location <your-location> \
  --os-type Linux \
  --ports 53 \
  --protocol UDP
```

## the alternative - Azure Private DNS Resolver
Azure DNS Private Resolver requires an Azure Virtual Network. When you create an Azure DNS Private Resolver inside a virtual network, one or more inbound endpoints are established that can be used as the destination for DNS queries. The resolver's outbound endpoint processes DNS queries based on a DNS forwarding ruleset that you configure. DNS queries that are initiated in networks linked to a ruleset can be sent to other DNS servers.

https://learn.microsoft.com/en-us/azure/dns/dns-private-resolver-overview

## Azure Private DNS Resolver Pricing 
![image](https://github.com/smoonlee/az-dns-forwarder/assets/22956963/5e68470f-ac5b-4415-b04f-ab098607f5e3)


https://azure.microsoft.com/en-in/pricing/details/dns/
