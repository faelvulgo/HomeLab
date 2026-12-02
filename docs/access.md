# Acesso aos serviços

`TAILSCALE_IP` é o IP `100.x.y.z` do Ubuntu Server 1 (`tailscale ip -4`).

## Mapa de acesso

```mermaid
flowchart LR
    US1[Ubuntu Server 1]
    US1 --> TS[Tailscale · TAILSCALE_IP]
    US1 --> PY[Playit.gg]
    PY -->|endereço público do túnel| MC[Minecraft Paper]

    TS -->|https://FQDN| Actual[Actual Budget]
    TS -->|:8085| AdGuard[AdGuard Home]
    TS -->|:1300| Bento[BentoPDF]
    TS -->|:3000| Home[Homepage]
    TS -->|:3007| Lube[LubeLogger]
    TS -->|:19999| Netdata[Netdata]
    TS -->|:8084| Next[Nextcloud]
    TS -->|:9443| Port[Portainer]
    TS -->|:3313| Trans[Transmute]
    TS -->|:3006| Kuma[Uptime Kuma]
    TS -->|:8000| FB[File Browser]
    TS -->|:8088| Glance
    TS -->|:3036| Immich
```

## Tabela de acesso

| Serviço | URL | Binding no host | Esquema |
|---------|-----|-----------------|---------|
| Actual Budget | `https://<FQDN-da-máquina>` | Caddy (host network) → `127.0.0.1:5006` | HTTPS, cert Tailscale |
| AdGuard Home | `http://TAILSCALE_IP:8085` | Tailscale | HTTP |
| BentoPDF | `http://TAILSCALE_IP:1300` | `TAILSCALE_IP:1300 → 8080` | HTTP |
| File Browser | `http://TAILSCALE_IP:8000` | `TAILSCALE_IP:8000 → 80` | HTTP |
| Glance | `http://TAILSCALE_IP:8088` | `TAILSCALE_IP:8088 → 8080` | HTTP |
| Homepage | `http://TAILSCALE_IP:3000` | `TAILSCALE_IP:3000 → 3000` | HTTP |
| Immich | `http://TAILSCALE_IP:3036` | `TAILSCALE_IP:3036 → 2283` | HTTP |
| LubeLogger | `http://TAILSCALE_IP:3007` | `TAILSCALE_IP:3007 → 8080` | HTTP |
| Netdata | `http://TAILSCALE_IP:19999` | `TAILSCALE_IP:19999` | HTTP |
| Nextcloud | `http://TAILSCALE_IP:8084` | `TAILSCALE_IP:8084 → 80` | HTTP |
| Portainer | `https://TAILSCALE_IP:9443` | `TAILSCALE_IP:9443` (+ `127.0.0.1:8000` Edge) | HTTPS (autoassinado) |
| Transmute | `http://TAILSCALE_IP:3313` | `TAILSCALE_IP:3313` | HTTP |
| Uptime Kuma | `http://TAILSCALE_IP:3006` | `TAILSCALE_IP:3006 → 3001` | HTTP |
| Minecraft Paper | endereço do Playit | túnel Playit | TCP |

O tráfego HTTP "puro" não é um problema na prática porque trafega dentro do túnel WireGuard do Tailscale (criptografado ponta a ponta).

## Dois bindings na porta 8000

Portainer (`127.0.0.1:8000`) e File Browser (`TAILSCALE_IP:8000`) usam a mesma porta, mas em endereços diferentes, então não conflitam.

## Fluxo do Actual Budget

```mermaid
sequenceDiagram
    participant C as Cliente (tailnet)
    participant K as Caddy (host network)
    participant A as actual_server
    C->>K: HTTPS FQDN:443 (cert Tailscale)
    K->>A: HTTP 127.0.0.1:5006
    A-->>K: resposta
    K-->>C: resposta TLS
```
