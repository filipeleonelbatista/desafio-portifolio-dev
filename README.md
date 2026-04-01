# Portfólio — Desenvolvedor Full Stack

Landing page estática de portfólio profissional (HTML + CSS), com apresentação, projetos em destaque, serviços e seção de contato. Projeto desenvolvido no contexto do desafio da Rocketseat.

## Stack

- **HTML5** semântico (`lang="pt-BR"`, seções com `aria-labelledby`/`aria-label`)
- **CSS** em arquivo único (`styles.css`) — layout responsivo, tipografia Google Fonts (Asap, Inconsolata, Maven Pro)
- **Sem build** — abra o `index.html` no navegador ou sirva com qualquer servidor HTTP estático

## Estrutura do repositório

| Pasta / arquivo | Descrição |
|-----------------|-----------|
| `index.html` | Página principal: intro, projetos, serviços, contato |
| `styles.css` | Estilos globais, fundos e componentes |
| `assets/icons/` | Ícones SVG (tecnologias, redes, serviços, UI) |
| `assets/img/` | Imagens rasterizadas (thumbnails dos projetos e fundos de seção) |

### `assets/icons/`

Ícones usados na interface:

- **Tecnologias / tags:** `github.svg`, `html.svg`, `css.svg`, `javascript.svg`, `react.svg`, `node.svg`
- **Navegação / UI:** `caret-double-down.svg`, `arrow-up-right.svg`
- **Serviços:** `devices.svg`, `hard-drives.svg`, `infinity.svg`
- **Contato:** `linkedin-logo.svg`, `instagram-logo.svg`, `github-logo.svg`, `envelope-simple.svg`

### `assets/img/`

Imagens referenciadas no CSS e no HTML:

- **Fundos:** `intro-background.png`, `contact-background.png` (definidos em `styles.css`)
- **Thumbnails dos projetos:** `thumb-atendiazap.png`, `thumb-resume-ai.png`, `thumb-minhas-financas.png`, `thumb-travelgram.png`, `thumb-portal-noticias.png`, `thumb-kbdev-sites.png`

O avatar da intro usa imagem externa do GitHub (`avatars.githubusercontent.com`), não arquivo local.

## Como visualizar

1. **Direto no navegador:** abra `index.html` (duplo clique ou arraste para o navegador). Alguns recursos podem se comportar melhor com servidor local.
2. **Servidor local (recomendado):** na raiz do projeto, por exemplo:

   ```bash
   npx serve .
   ```

   ou `python -m http.server 8080`, e acesse `http://localhost:8080` (porta conforme o comando).

## Seções da página

1. **Intro** — nome, cargo, resumo, tags de stack e indicador de scroll  
2. **Projetos** — grid com cards linkando para demos ou repositórios  
3. **Serviços** — websites/apps, API/banco de dados, DevOps  
4. **Contato** — LinkedIn, Instagram, GitHub e e-mail  

---

Desenvolvido por **Filipe Batista**.
