# DZ Botânica — Site (WordPress + WooCommerce)

Stack Docker para o site da **DZ Botânica**, preparada para deploy no **Portainer** com **Traefik** (domínio `dz-botanica.gwan.com.br` e HTTPS).

## Requisitos

- **Docker** e **Portainer**
- **Traefik** em execução com:
  - Rede externa (ex.: `gwan`) criada e usada pelo Traefik
  - Entrypoints `web` (80) e `websecure` (443)
  - Certresolver para HTTPS (ex.: `letsencrypt`), se quiser SSL automático
  - Middleware `redirect-to-https` (opcional), para redirecionar HTTP → HTTPS

## Deploy no Portainer

1. Em **Portainer → Stacks**, clique em **Add stack**.
2. Nome sugerido: `dz-botanica-site`.
3. Cole o conteúdo de `docker-compose.yml` no editor.
4. Em **Environment variables**, adicione as variáveis (ou use um arquivo `.env`):
   - `WORDPRESS_DB_NAME`, `WORDPRESS_DB_USER`, `WORDPRESS_DB_PASSWORD`, `MYSQL_ROOT_PASSWORD`
   - `TRAEFIK_NETWORK` (ex.: `gwan`)
   - `TRAEFIK_CERT_RESOLVER` (ex.: `letsencrypt`)
5. Clique em **Deploy the stack**.

### Rede externa

Se a rede do Traefik ainda não existir, crie-a no Docker:

```bash
docker network create gwan
```

Garanta que o container do Traefik esteja conectado a essa rede.

## Primeiro acesso

1. Acesse **https://dz-botanica.gwan.com.br** (ou o domínio configurado).
2. Conclua a instalação do WordPress:
   - Nome do site: **DZ Botânica**
   - Usuário e senha de administrador
   - E-mail do administrador

### HTTPS e domínio

O WordPress fica atrás do Traefik (HTTPS no Traefik, HTTP no container). Para o site e o admin funcionarem em HTTPS:

- Em **Ajustes → Geral**, defina **Endereço do WordPress (URL)** e **Endereço do site (URL)** como `https://dz-botanica.gwan.com.br`.
- Se o painel ou recursos ainda carregarem em HTTP, adicione no `wp-config.php` (acima de “That’s all, stop editing!”):

```php
if (isset($_SERVER['HTTP_X_FORWARDED_PROTO']) && $_SERVER['HTTP_X_FORWARDED_PROTO'] === 'https') {
  $_SERVER['HTTPS'] = 'on';
}
```

## WooCommerce e plugins sugeridos

- **WooCommerce** — loja (instalar pelo painel: Plugins → Adicionar novo).
- **Temas:** Astra, Blocksy ou Kadence (leves e bons com WooCommerce).
- **SEO:** Yoast SEO ou Rank Math.
- **Contato:** WPForms Lite.
- **WhatsApp:** Click to Chat ou similar.
- **Cache:** WP Super Cache ou LiteSpeed Cache (se usar LiteSpeed).
- **Backup:** UpdraftPlus.
- **Imagens:** Smush.
- **Frete (Brasil):** WooCommerce Correios.

Configure moeda (BRL), frete, pagamento (Pix, cartão, etc.) e páginas de loja/carrinho/checkout no assistente do WooCommerce.

## phpMyAdmin (opcional)

O phpMyAdmin não faz parte da stack principal. Para usá-lo:

- No Portainer, use os dois arquivos na mesma stack (se o Portainer permitir múltiplos composes) ou execute localmente:

```bash
docker-compose -f docker-compose.yml -f docker-compose.phpmyadmin.yml up -d
```

- **Não exponha o phpMyAdmin na internet.** Restrinja por VPN, basic auth no Traefik ou acesso apenas por IP.

## Backups

Faça backup regular dos volumes:

- `dzbotanica_wp_data` — arquivos do WordPress (uploads, temas, plugins).
- `dzbotanica_db_data` — banco MariaDB.

Use o Portainer ou `docker run` com `-v` para copiar os volumes. Complemente com um plugin de backup no WordPress (ex.: UpdraftPlus).

## Variáveis de ambiente

Consulte `.env.example` para a lista de variáveis. Copie para `.env`, preencha com senhas fortes e não versione o `.env`.
