# Ubuntu Server 2

Servidor dedicado ao Minecraft.

```mermaid
flowchart TD
    US2[Ubuntu Server 2]
    US2 --> Tailscale
    US2 --> Playit
    US2 --> Docker
    Docker --> MC[Minecraft Paper]
```

| Componente | Local | Função |
|------------|-------|--------|
| Tailscale | host | Acesso administrativo pela tailnet |
| Playit | host | Túnel público para os jogadores |
| Minecraft Paper | Docker | Servidor de jogo |

> O `compose.yaml` do Minecraft ainda não foi adicionado ao repositório.
