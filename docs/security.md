# Segurança

## O que este repositório não contém

Antes de publicar, foram removidos ou substituídos por variáveis:

- IPs do Tailscale e FQDN/nome da tailnet;
- endereço público do túnel Playit;
- chaves de API (Portainer, Uptime Kuma, Immich, Tailscale) e IDs de dispositivo;
- senhas (File Browser, AdGuard Home, Redis, bancos de dados);
- nome de usuário/host do servidor e cidade (clima);
- certificados e chaves TLS (cobertos pelo `.gitignore`).

Os arquivos `.env` reais e os `.crt`/`.key` **nunca** devem ser commitados. O `.gitignore` do repositório já os cobre.

## Modelo de ameaças

| Camada | Medida |
|--------|--------|
| Perímetro | Nenhum port-forward para serviços pessoais; acesso só pela tailnet |
| Bindings | Portas em `TAILSCALE_IP` ou `127.0.0.1`, nunca `0.0.0.0` |
| Transporte | WireGuard (Tailscale); HTTPS extra no Actual e Portainer |
| Docker | Socket-proxy somente-leitura para widgets |
| Segredos | `.env` fora do Git, `${VAR:?}` para falhar cedo se faltar |

## Pontos de atenção (melhorias futuras)

1. **Acesso ao `docker.sock`.** Portainer (leitura/escrita), Glance e socket-proxy montam o socket. Quem controla esses containers controla o host. O Glance poderia usar o socket-proxy como a Homepage já faz.
2. **Glance monta `/` do host** em modo somente-leitura para exibir o disco. Se quiser reduzir a exposição, monte apenas os mountpoints necessários.
3. **File Browser expõe `/opt/server`**, o que inclui os `.env` com segredos. Considere montar apenas as pastas necessárias ou excluir arquivos `.env` do acesso.
4. **Imagens `latest`.** Facilitam atualizações, mas tornam o deploy não reprodutível. Para serviços críticos (Nextcloud, Immich), fixe versões.
5. **Rotação de credenciais.** Troque chaves de API e senhas periodicamente e revogue qualquer uma que tenha sido exposta.
6. **Backups.** Os volumes (Nextcloud, Immich, Actual, LubeLogger) devem ter backup externo; este repositório cobre apenas a configuração.

## Checklist antes de cada commit

```bash
# procure por IPs Tailscale, chaves e senhas
grep -rEn '100\.(6[4-9]|[7-9][0-9]|1[01][0-9]|12[0-7])\.[0-9]+\.[0-9]+' .
grep -rEniI '(tskey|ptr_|uk1_|password|secret|api[-_]?key)\s*[:=]\s*[^$<{ ]' .
git status --ignored   # confirme que .env está ignorado
```
