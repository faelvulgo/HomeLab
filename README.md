# 🏠 Homelab

Documentação e arquivos de configuração do meu homelab: servidores Ubuntu rodando Docker, acesso remoto privado via Tailscale e um servidor de Minecraft exposto por túnel.

> ⚠️ **Todos os segredos, IPs, domínios e senhas foram removidos ou substituídos por variáveis.**
> Cada serviço traz um `.env.example` com os valores que você precisa preencher.

## Sumário

- [Visão geral](#visão-geral)
- [Topologia de rede](#topologia-de-rede)
- [Modelo de acesso](#modelo-de-acesso)
- [Servidores](#servidores)
- [Serviços hospedados](#serviços-hospedados)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Como subir um serviço](#como-subir-um-serviço)
- [Segurança](#segurança)
- [Documentação detalhada](#documentação-detalhada)

## Visão geral

| Item | Descrição |
|------|-----------|
| Servidores | 2× Ubuntu Server + 1× CasaOS Server |
| Orquestração | Docker + Docker Compose (um `compose.yaml` por serviço) |
| Acesso remoto | [Tailscale](https://tailscale.com) — serviços ouvem apenas no IP da tailnet |
| Exposição pública | Somente o Minecraft, via túnel [Playit.gg](https://playit.gg) |
| Dashboards | Homepage e Glance |
| Monitoramento | Netdata, Uptime Kuma, Portainer |

Princípio de design: **nenhum serviço é publicado na internet**. As portas são vinculadas ao IP do Tailscale (`100.x.y.z`) ou a `127.0.0.1`, de modo que só dispositivos da tailnet chegam até elas.

## Topologia de rede

```mermaid
flowchart TD
    Internet((Internet)) --> ONT[ONT]
    ONT --> Router[Router]
    Router --> PC[PC]
    Router --> Switch[Switch]
    Switch --> US1[Ubuntu Server 1]
    Switch --> US2[Ubuntu Server 2]
    Switch --> Casa[CasaOS Server]
```

## Modelo de acesso

Os serviços do **Ubuntu Server 1** são acessados pela tailnet, em `IP_TAILSCALE:PORTA`. O Actual Budget é a exceção de formato: passa por um Caddy com certificado do Tailscale e é acessado por HTTPS no FQDN da máquina. O Minecraft é o único item acessível de fora, via Playit.

```mermaid
flowchart LR
    US1[Ubuntu Server 1]
    US1 --> TS[Tailscale<br/>100.x.y.z]
    US1 --> PY[Playit.gg]

    PY -->|túnel público| MC[Minecraft Paper]

    TS -->|FQDN HTTPS via Caddy| Actual[Actual Budget]
    TS -->|:8085| AdGuard[AdGuard Home]
    TS -->|:1300| Bento[BentoPDF]
    TS -->|:3000| Home[Homepage]
    TS -->|:3007| Lube[LubeLogger]
    TS -->|:19999| Netdata[Netdata]
    TS -->|:8084| Next[Nextcloud]
    TS -->|:9443| Port[Portainer]
    TS -->|:3313| Trans[Transmute]
    TS -->|:3006| Kuma[Uptime Kuma]
```

Mais detalhes em [`docs/access.md`](docs/access.md).

## Servidores

### Ubuntu Server 1 (principal)

Roda a maior parte dos serviços em containers Docker, além de Tailscale e Playit instalados no host.

```mermaid
flowchart TD
    US1[Ubuntu Server 1]
    US1 --> Playit
    US1 --> Tailscale
    US1 --> Docker

    Docker --> Transmute
    Docker --> Portainer
    Docker --> Netdata
    Docker --> Kuma[Uptime Kuma]
    Docker --> Actual[Actual Budget]
    Docker --> Lube[LubeLogger]
    Docker --> AdGuard[AdGuard Home]
    Docker --> MC[Minecraft Paper]
    Docker --> Next[Nextcloud]
    Docker --> Bento[BentoPDF]
    Docker --> Proxy[Docker Socket Proxy]
    Docker --> Homepage

    Actual --> A1[actual_server]
    Actual --> A2[caddy]
    Lube --> L1[lubelogger-app]
    Next --> N1[nextcloud-app]
    Next --> N2[nextcloud-db]
    Next --> N3[nextcloud-redis]
    Proxy --> P1[docker_socket_proxy]
```

### Ubuntu Server 2

Dedicado ao Minecraft.

```mermaid
flowchart TD
    US2[Ubuntu Server 2]
    US2 --> Tailscale
    US2 --> Playit
    US2 --> Docker
    Docker --> MC[Minecraft Paper]
```

### CasaOS Server

Terceiro servidor da rede, rodando CasaOS (fora do escopo deste repositório por enquanto).

## Serviços hospedados

Todos os serviços do Ubuntu Server 1. Porta = porta no IP do Tailscale.

| Serviço | Função | Porta | Pasta |
|---------|--------|-------|-------|
| [Actual Budget](https://actualbudget.org) | Controle financeiro pessoal (atrás do Caddy, HTTPS) | 443 (FQDN) | [`actual`](servers/us1/actual) |
| [AdGuard Home](https://adguard.com/adguard-home.html) | DNS e bloqueio de anúncios | 8085 | — ¹ |
| [BentoPDF](https://github.com/alam00000/bentopdf) | Ferramentas de PDF | 1300 | [`bentopdf`](servers/us1/bentopdf) |
| [Docker Socket Proxy](https://github.com/Tecnativa/docker-socket-proxy) | Acesso somente-leitura ao Docker | — (rede interna) | [`docker-proxy`](servers/us1/docker-proxy) |
| [File Browser](https://filebrowser.org) | Explorador de arquivos web | 8000 | [`filebrowser`](servers/us1/filebrowser) |
| [Glance](https://github.com/glanceapp/glance) | Dashboard (feeds, mercado, status) | 8088 | [`glance`](servers/us1/glance) |
| [Homepage](https://gethomepage.dev) | Dashboard de acesso aos serviços | 3000 | [`homepage`](servers/us1/homepage) |
| [Immich](https://immich.app) | Backup e galeria de fotos (sem ML) | 3036 | [`immich`](servers/us1/immich) |
| [LubeLogger](https://lubelogger.com) | Controle de manutenção veicular | 3007 | [`lubelogger`](servers/us1/lubelogger) |
| Minecraft Paper | Servidor de Minecraft (via Playit) | — | — ¹ |
| [Netdata](https://www.netdata.cloud) | Monitoramento do host em tempo real | 19999 | [`netdata`](servers/us1/netdata) |
| [Nextcloud](https://nextcloud.com) | Nuvem pessoal (MariaDB + Redis) | 8084 | [`nextcloud`](servers/us1/nextcloud) |
| [Portainer](https://www.portainer.io) | Gerenciamento do Docker | 9443 | [`portainer`](servers/us1/portainer) |
| [Transmute](https://github.com/transmute-app/transmute) | Conversor de arquivos | 3313 | [`transmute`](servers/us1/transmute) |
| [Uptime Kuma](https://github.com/louislam/uptime-kuma) | Monitoramento de disponibilidade | 3006 | [`uptimekuma`](servers/us1/uptimekuma) |

¹ Compose ainda não publicado neste repositório.

Serviços instalados no host (fora do Docker): **Tailscale** e **Playit**.

## Estrutura do repositório

```
.
├── README.md
├── .gitignore
├── docs/
│   ├── architecture.md   # arquitetura e decisões de design
│   ├── network.md        # topologia física e lógica
│   ├── access.md         # como cada serviço é acessado
│   ├── services.md       # detalhes de cada aplicação
│   └── security.md       # modelo de segurança e pontos de atenção
└── servers/
    ├── us1/              # Ubuntu Server 1 — um diretório por serviço
    │   ├── actual/       # compose.yaml, Caddyfile.example, .env.example
    │   ├── bentopdf/
    │   ├── docker-proxy/
    │   ├── filebrowser/
    │   ├── glance/       # + config/glance.yml
    │   ├── homepage/     # + config/*.yaml
    │   ├── immich/
    │   ├── lubelogger/
    │   ├── netdata/
    │   ├── nextcloud/
    │   ├── portainer/
    │   ├── transmute/
    │   └── uptimekuma/
    └── us2/              # Ubuntu Server 2
```

No servidor, cada serviço vive em `/opt/server/<serviço>`.

## Como subir um serviço

```bash
cd servers/us1/<serviço>

# 1. Crie o .env a partir do exemplo e preencha os valores
cp .env.example .env
nano .env

# 2. Suba o serviço
docker compose up -d
```

Pontos de atenção:

- `TAILSCALE_IP` — descubra com `tailscale ip -4`. Se estiver vazio, o compose falha com uma mensagem clara (comportamento intencional).
- **Rede `socket_net`** — suba primeiro o `docker-proxy`, pois Homepage e Uptime Kuma usam essa rede externa.
- **Actual Budget** — gere o certificado com `sudo tailscale cert <FQDN>` e copie `.crt`/`.key` para a pasta do serviço; copie `Caddyfile.example` para `Caddyfile`.
- **Homepage** — copie `config/docker.yaml.example` para `config/docker.yaml`.

## Segurança

Resumo (detalhes em [`docs/security.md`](docs/security.md)):

- Portas ligadas ao IP da tailnet ou ao `127.0.0.1` — nada exposto em `0.0.0.0`.
- Segredos fora do Git: `.env` ignorado, apenas `.env.example` versionado.
- Widgets que precisam do Docker usam um socket-proxy somente-leitura sempre que possível.
- Único serviço público: Minecraft, isolado em túnel Playit.

## Documentação detalhada

- [Arquitetura](docs/architecture.md)
- [Rede](docs/network.md)
- [Acesso](docs/access.md)
- [Serviços](docs/services.md)
- [Segurança](docs/security.md)
