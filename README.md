# NYOM MD — vitrine estática (GitHub Pages)

Esta pasta é a parte "leve" do site: só a página de apresentação, privacidade e termos.
O GitHub Pages serve arquivos estáticos e **não roda o painel** (login Discord, API do bot,
sessões), por isso o painel completo ficou dentro do bot, em `dashboard/public/`.

## Como publicar

1. Copie o conteúdo desta pasta para a raiz do repositório `NYOM.MD` (branch `main`).
2. Em **Settings → Pages**, escolha *Deploy from a branch* → `main` → `/ (root)`.
3. Edite `site-config.js` e preencha o endereço do painel:

   ```js
   window.NYOM_PANEL_URL = 'https://SEU-PAINEL';
   ```

   Com isso, os botões "Abrir o painel" e "Entrar com Discord" passam a levar para
   `https://SEU-PAINEL/auth/discord`.

## Arquivos

| Arquivo | Função |
| --- | --- |
| `index.html` | Vitrine: hero, recursos, passos e rodapé |
| `site-config.js` | Endereço do painel, ID do bot e link da comunidade |
| `privacy.html` / `terms.html` | Política de privacidade e termos |
| `styles.css` | Mesmo visual do painel |
| `images/`, `assets/` | Textura do hero e banner |

## O que não vai para cá

`app.js`, `ticket-editor.js` e `ticket-editor.css` são do painel logado e dependem da API
do bot. Eles ficam apenas em `dashboard/public/` no projeto do bot.
