# HomeServer

Stack Docker da rede local: AdGuard filtra o DNS, Traefik termina TLS com Let's Encrypt (DNS-01 na Cloudflare) e os serviços ficam só em subdomínios de `${DOMAIN}` resolvidos pelo AdGuard. Nada disso é publicado na Cloudflare. Fora de casa, o cliente WARP entra na LAN (`<LAN_CIDR>`) pelo túnel.

Immich fica em `media/` e Navidrome em `music/`.

## Arquitetura

| Serviço | Função | URL |
| --- | --- | --- |
| **Traefik** | Reverse proxy e certificados Let's Encrypt (DNS-01 Cloudflare) | `https://traefik.${DOMAIN}` |
| **AdGuard Home** | DNS filtrado (`:53`) e painel web | `https://dns.${DOMAIN}` |
| **Loki + Promtail** | Agregação e coleta de logs | interno (rede `monitoring`) |
| **Grafana** | Visualização de logs | `https://logs.${DOMAIN}` |
| **Speedtest Tracker** | Histórico Ookla do uplink (a cada 6 h) | `https://speedtracker.${DOMAIN}` |
| **Portainer** | Gestão de containers | `https://portainer.${DOMAIN}` |
| **Vaultwarden** | Cofre Bitwarden | `https://vault.${DOMAIN}` |
| **Immich** (`media/`) | Galeria de fotos/vídeos | `https://media.${DOMAIN}` |
| **Navidrome** (`music/`) | Streaming de música | `https://music.${DOMAIN}` |

Dois caminhos, o mesmo Traefik:

1. **LAN.** O DHCP entrega `HOME_LAN_IP` como DNS. O AdGuard responde os hostnames acima com esse IP. O cliente fala HTTPS com o Traefik na porta 443.
2. **Fora de casa.** O WARP envia `<LAN_CIDR>` pelo túnel e resolve os mesmos FQDNs via Local Domain Fallback no AdGuard. Não há registro A/CNAME público nem `tunnel route dns` para esses nomes.

O apex e os serviços que precisam continuar públicos ficam na Cloudflare. O fallback do WARP é **por FQDN**, nunca o domínio inteiro, para não capturar outros hosts da mesma zona.

Redes Compose: `monitoring` (stack principal) e `proxy` (externa; Immich, Navidrome e Traefik).

## Estrutura do repositório

```
.
├── docker-compose.yml
├── .env.template
├── adguard/conf/AdGuardHome.yaml.template
├── cloudflared/config.yml.template          # WARP routing, sem hostname público
├── host/resolv.conf                         # AdGuard, depois DNS público
├── host/systemd/resolved.conf.d/adguard.conf
├── traefik/letsencrypt/
├── loki/loki-config.yaml
├── promtail/promtail.yaml
├── grafana/provisioning/
├── media/                                   # Immich
└── music/                                   # Navidrome
```

`.env`, `adguard/conf/AdGuardHome.yaml`, `cloudflared/config.yml`, dados e certificados estão no `.gitignore`. O repositório é público: IP, domínio e credencial do túnel ficam só nesses arquivos. Copie-os para o servidor. Não versione o preenchido.

## Pré-requisitos

- Docker Engine e Docker Compose v2
- Rede Docker externa `proxy`:

  ```sh
  docker network create proxy
  ```

- Domínio na Cloudflare e token com permissão de edição DNS na zona (só para o challenge ACME; os hostnames caseiros não precisam de registro público)
- Cliente Cloudflare One (WARP) nos dispositivos que acessam a LAN de fora

## Configuração

1. Copie e preencha os templates:

   ```sh
   cp .env.template .env
   cp media/.env.template media/.env
   cp music/.env.template music/.env
   ```

   | Variável | Uso |
   | --- | --- |
   | `DOMAIN` | Domínio base das regras Host do Traefik |
   | `HOME_LAN_IP` | IP deste host na LAN; tem de bater com os rewrites do `AdGuardHome.yaml` local |
   | `CF_DNS_API_TOKEN` | Token Cloudflare para o DNS-01 |
   | `ACME_EMAIL` | E-mail da conta Let's Encrypt |
   | `GRAFANA_ADMIN_PASSWORD` | Senha do admin do Grafana |
   | `SPEEDTEST_APP_KEY` | `echo "base64:$(openssl rand -base64 32)"` |
   | `VAULTWARDEN_ADMIN_TOKEN` | Hash Argon2 do painel `/admin` (vazio desliga o painel) |
   | `VAULTWARDEN_SIGNUPS_ALLOWED` | `true` só para criar a primeira conta |

   O hash do Vaultwarden:

   ```sh
   docker run --rm -it vaultwarden/server:1.37.5 /vaultwarden hash
   ```

   No `.env`, troque cada `$` do hash por `$$`. O Compose interpola `$` e, sem isso, o token chega quebrado no container.

2. AdGuard. Instalação nova: copie o template e preencha os rewrites no arquivo local, que o Git ignora. Num host que já tem `AdGuardHome.yaml`, não passe o template por cima. O arquivo local é o que vai para o servidor.

   ```sh
   cp adguard/conf/AdGuardHome.yaml.template adguard/conf/AdGuardHome.yaml
   ```

   Em `filtering.rewrites`, um item por FQDN (`traefik.${DOMAIN}`, `dns.${DOMAIN}`, `logs.${DOMAIN}`, `speedtracker.${DOMAIN}`, `portainer.${DOMAIN}`, `media.${DOMAIN}`, `music.${DOMAIN}`, `vault.${DOMAIN}`), todos com `answer` igual a `HOME_LAN_IP`. O AdGuard não expande variáveis.

3. No roteador, o DNS do DHCP da LAN é o `HOME_LAN_IP`. Sem isso os clientes não passam pelo filtro nem enxergam os subdomínios.

## DNS do host

O AdGuard precisa da porta 53. O `systemd-resolved` continua ligado, mas com `DNSStubListener=no`, para não ocupar essa porta. Neste host o NSS é `hosts: files dns`, então quem resolve é o `/etc/resolv.conf`, não o resolved.

`FallbackDNS=` não serve de reserva: o systemd só consulta essa lista quando `DNS=` está vazio. O `/etc/resolv.conf` fica como arquivo estático, não como symlink de `/run/systemd/resolve/resolv.conf`. O arquivo gerado não inclui `options timeout:1`, e se listar só o `127.0.0.1` o pull para junto com o AdGuard.

O arquivo estático lista o AdGuard primeiro e dois resolvers públicos depois. O glibc só avança no timeout, então os rewrites valem enquanto o AdGuard responde e o `docker compose pull` segue quando ele não responde.

```sh
sudo mkdir -p /etc/systemd/resolved.conf.d
sudo cp host/systemd/resolved.conf.d/adguard.conf /etc/systemd/resolved.conf.d/adguard.conf
sudo cp host/resolv.conf /etc/resolv.conf
sudo systemctl enable --now systemd-resolved
sudo systemctl restart systemd-resolved
```

Não aponte `/etc/resolv.conf` para `stub-resolv.conf`. Com o stub desligado não há ninguém em `127.0.0.53`, e com ele ligado a porta 53 fica presa. Se o host ainda estiver no modo antigo (resolved desabilitado e `nameserver` único), aplique os comandos acima antes de recriar o AdGuard.

## Cloudflare One (WARP)

O Zero Trust não entra no Git. No dashboard:

1. No túnel, ligue o roteamento WARP e crie a rota CIDR `<LAN_CIDR>`.
2. No perfil do dispositivo, Split Tunnel em modo **Include**, com `<LAN_CIDR>`.
3. Local Domain Fallback. O campo Domain é um sufixo, então cada entrada é o FQDN inteiro, com o DNS em `HOME_LAN_IP`. Um rótulo solto (`traefik`) não casa com `traefik.${DOMAIN}`, e o domínio inteiro capturaria os outros hosts da zona:

   - `traefik.${DOMAIN}`
   - `dns.${DOMAIN}`
   - `logs.${DOMAIN}`
   - `speedtracker.${DOMAIN}`
   - `portainer.${DOMAIN}`
   - `media.${DOMAIN}`
   - `music.${DOMAIN}`
   - `vault.${DOMAIN}`
4. No Gateway, proxy TCP e UDP (o DNS interno é UDP).
5. Apague da zona Cloudflare os registros A privados desses hostnames e as rotas públicas `media` / `music` do túnel.
6. No host, copie o `cloudflared/config.yml` local (gitignored, preenchido a partir do template) por cima do config que o systemd já lê e reinicie o `cloudflared`.

   O template não publica hostname. O ingress final é `http_status:404`; o acesso remoto é o CIDR da LAN.

## Operação

```sh
docker compose pull
docker compose up -d
docker compose -f media/docker-compose.yml pull
docker compose -f media/docker-compose.yml up -d
mkdir -p /storage/music music/data
docker compose -f music/docker-compose.yml up -d
```

Immich e Navidrome não publicam mais `8201`/`8202`. O Traefik fala com eles pela rede `proxy` (portas 2283 e 4533 dentro da rede). Recrie os containers depois de atualizar o compose para soltar essas portas do host.

Na primeira subida do Navidrome, abra `https://music.${DOMAIN}` e crie o admin. Links `/share/...` só funcionam para quem resolve o nome pelo AdGuard (LAN ou WARP).

Vaultwarden: `https://vault.${DOMAIN}`. Com `VAULTWARDEN_SIGNUPS_ALLOWED=true`, crie a conta e volte a variável para `false`.

Endpoints HTTPS, todos via AdGuard, nenhum deles na Cloudflare:

- `traefik.${DOMAIN}` · `dns.${DOMAIN}` · `logs.${DOMAIN}`
- `speedtracker.${DOMAIN}` · `portainer.${DOMAIN}` · `vault.${DOMAIN}`
- `media.${DOMAIN}` · `music.${DOMAIN}`
