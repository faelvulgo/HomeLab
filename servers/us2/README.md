# Ubuntu Server 2

Servidor dedicado ao Minecraft.

```mermaid
flowchart TD
    US2[Ubuntu Server 2]
    US2 --> Tailscale
    US2 --> Playit
    US2 --> Docker
    Docker --> Servidor de jogos
```

| Componente | Local | Função |
|------------|-------|--------|
| Tailscale | host | Acesso administrativo pela tailnet |
| Playit | host | Túnel público para os jogadores |
