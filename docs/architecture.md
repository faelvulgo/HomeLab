# Arquitetura

## Princípios

1. **Privado por padrão.** Os serviços não são publicados na internet; cada porta é vinculada ao IP do Tailscale ou ao `127.0.0.1`.
2. **Um serviço, um compose.** Cada aplicação tem seu próprio diretório e `compose.yaml` em `/opt/server/<serviço>`, o que facilita atualizar, mover ou remover uma aplicação sem afetar as outras.
3. **Configuração separada de segredo.** Os arquivos versionados usam variáveis (`${TAILSCALE_IP}`, `{{HOMEPAGE_VAR_*}}`); os valores reais ficam em `.env`, fora do Git.
4. **Observabilidade em camadas.** Netdata (métricas do host), Uptime Kuma (disponibilidade), Portainer (containers) e dois dashboards (Homepage e Glance).

## Camadas

```mermaid
flowchart TB
    subgraph Acesso
        TS[Tailscale]
        PY[Playit.gg]
    end
    subgraph Proxy
        CD[Caddy<br/>HTTPS para o Actual]
        DSP[Docker Socket Proxy<br/>somente leitura]
    end
    subgraph Aplicações
        A1[Finanças e veículo<br/>Actual, LubeLogger]
        A2[Nuvem e mídia<br/>Nextcloud, Immich]
        A3[Ferramentas<br/>BentoPDF, Transmute, File Browser]
        A4[Rede<br/>AdGuard Home]
        A5[Jogos<br/>Minecraft Paper]
    end
    subgraph Observabilidade
        O1[Homepage]
        O2[Glance]
        O3[Netdata]
        O4[Uptime Kuma]
        O5[Portainer]
    end
    TS --> Proxy
    TS --> Aplicações
    TS --> Observabilidade
    PY --> A5
    DSP --> O1
    DSP --> O4
    Docker[(Docker Engine)] --> DSP
```

## Servidores

| Servidor | Papel | No host | Em Docker |
|----------|-------|---------|-----------|
| Ubuntu Server 1 | Principal: finanças, nuvem, ferramentas, monitoramento, DNS | Tailscale, Playit | 15+ containers (veja [services.md](services.md)) |
| Ubuntu Server 2 | Minecraft | Tailscale, Playit | Minecraft Paper |
| CasaOS Server | Serviços gerenciados pelo CasaOS | — | — |

## Redes Docker

| Rede | Usada por | Finalidade |
|------|-----------|------------|
| `socket_net` (externa) | docker-proxy, Homepage, Uptime Kuma | Consultar a API do Docker sem montar o socket |
| `filebrowser` | File Browser, Redis | Cache isolado |
| `default` de cada projeto | demais serviços | Comunicação interna (ex.: Nextcloud ↔ MariaDB/Redis) |
| `host` | Caddy | Alcançar o Actual em `127.0.0.1:5006` e escutar no IP do Tailscale |

## Persistência

- **Volumes nomeados:** Nextcloud, LubeLogger, Transmute, File Browser, Caddy.
- **Bind mounts (`./data`, `./config`):** Actual, Portainer, Uptime Kuma, Netdata, Glance, Homepage.
- **Caminhos configuráveis por `.env`:** Immich (`UPLOAD_LOCATION`, `DB_DATA_LOCATION`).

## Decisões notáveis

- **Immich sem machine learning:** o container `immich-machine-learning` foi omitido para poupar recursos do servidor.
- **Banco do Immich marcado como HDD** (`DB_STORAGE_TYPE`).
- **Dois dashboards:** Homepage é o painel principal de atalhos com widgets; Glance traz feeds, mercado e visão do servidor.
- **Caddy + certificado Tailscale para o Actual:** o Actual Budget exige HTTPS para funcionar plenamente fora de `localhost`.
