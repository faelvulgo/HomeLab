# Rede

## Topologia física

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

| Equipamento | Função |
|-------------|--------|
| ONT | Terminal óptico da operadora |
| Router | Roteamento/NAT da rede local; liga o PC e o switch |
| Switch | Conecta os três servidores |
| PC | Estação de trabalho, ligada direto ao roteador |

## Topologia lógica (overlay Tailscale)

Todos os servidores participam da mesma tailnet. Os serviços escutam **no IP do Tailscale de cada máquina**, então:

- da rede local **sem** Tailscale, as portas não respondem;
- de fora, só dispositivos autenticados na tailnet alcançam os serviços;
- não há port-forward no roteador para os serviços de uso pessoal.

```mermaid
flowchart LR
    subgraph LAN[Rede local]
        US1[Ubuntu Server 1]
        US2[Ubuntu Server 2]
        Casa[CasaOS Server]
    end
    subgraph Tailnet[Tailnet]
        D1[Notebook / celular]
        N1[US1 · 100.x.y.z]
        N2[US2 · 100.x.y.z]
    end
    US1 --- N1
    US2 --- N2
    D1 -->|WireGuard| N1
    D1 -->|WireGuard| N2
```

## Exposição pública

Apenas o servidor de Minecraft é alcançável pela internet, por um túnel reverso do **Playit.gg**: o agente do Playit no servidor abre a conexão de saída, e jogadores entram pelo endereço público do túnel. Nenhuma porta é aberta no roteador.

## DNS

O AdGuard Home (porta 8085 na tailnet) funciona como bloqueador de anúncios/DNS.
