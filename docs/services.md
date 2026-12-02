# Serviços

Detalhes de cada aplicação do Ubuntu Server 1. O compose de cada uma está em `servers/us1/<serviço>/`.

## Finanças e veículo

### Actual Budget
Gerenciador de orçamento pessoal (local-first). Dois containers: `actual_server` (porta 5006 só no loopback) e `caddy` (HTTPS usando o certificado do Tailscale). Dados em `./data`.

### LubeLogger
Registro de manutenção, combustível e despesas de veículos. Volumes `data` e `keys` (chaves do ASP.NET DataProtection — não perca, senão sessões e dados protegidos são invalidados).

## Nuvem e mídia

### Nextcloud
Armazenamento e sincronização de arquivos. Três containers: `nextcloud-app`, `nextcloud-db` (MariaDB 10.11) e `nextcloud-redis` (cache/locking). Credenciais do banco via `.env`.

### Immich
Galeria e backup de fotos e vídeos. Stack: `immich_server`, `immich_postgres` (com VectorChord) e `immich_redis` (Valkey). **Sem** o container de machine learning (busca inteligente e reconhecimento facial desativados).

## Ferramentas

### BentoPDF
Ferramentas de PDF (juntar, dividir, converter) rodando totalmente no navegador do cliente; o servidor só entrega a aplicação.

### Transmute
Conversor de arquivos autohospedado, com healthcheck configurado.

### File Browser
Explorador de arquivos web que monta `/opt/server` em `/srv`, com cache em Redis. Útil para editar composes e configs remotamente. Veja os cuidados em [security.md](security.md).

## Rede

### AdGuard Home
Bloqueio de anúncios/DNS (porta 8085). *Compose não incluído neste repositório ainda.*

## Monitoramento e painéis

### Homepage
Painel de atalhos com widgets (Portainer, Netdata, Uptime Kuma, File Browser, AdGuard, Tailscale). Configuração em `config/*.yaml`; segredos via `HOMEPAGE_VAR_*`.

### Glance
Dashboard com relógios, clima, mercado (dólar, euro, Ibovespa, Bitcoin), feeds RSS, Reddit, status de serviços, containers, estatísticas do Immich e dispositivos da tailnet.

### Netdata
Métricas em tempo real do host (CPU, memória, disco, rede, containers).

### Uptime Kuma
Checagens de disponibilidade com status pages. Usa `socket_net` para monitorar containers.

### Portainer
Interface web para gerenciar containers, volumes e redes.

### Docker Socket Proxy
Expõe apenas `CONTAINERS`, `INFO` e `VERSION` da API do Docker, em modo leitura (`POST=0`, `DELETE=0`).

## Jogos

### Minecraft Paper
Servidor Paper com acesso público via Playit.gg. Presente no Ubuntu Server 1 e no Ubuntu Server 2. *Compose não incluído neste repositório ainda.*

## Instalados no host

| Software | Função |
|----------|--------|
| Tailscale | VPN mesh (WireGuard); IP e FQDN usados por todos os serviços |
| Playit | Túnel reverso para o Minecraft |
