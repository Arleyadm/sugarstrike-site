# sugarstrike.com.br

Site oficial do **Sugar Strike** — FPS cartoon numa cidade de doces, jogável direto no
navegador.

Site estático puro: sem framework, sem build, sem dependência externa.
Publicado por GitHub Pages; cada `git push` na branch `main` atualiza o site.

## Estrutura

- `index.html` — página do jogo (apresentação, armas, vídeo, capturas, perguntas frequentes)
- `jogar/` — o jogo em si. **Cópia byte a byte** dos assets do aplicativo Android
  (`SugarStrike-AndroidStudio/app/src/main/assets`): `index.html`, `multiplayer.js`,
  `enhancements.js`, `i18n.js`, `anuncios.js`
- `privacidade.html`, `termos.html` — exigidos pela Play e pelo AdSense
- `ads.txt` — autorização de vendedor do AdSense, obrigatória na raiz do domínio
- `app-ads.txt` — a mesma autorização, para os aplicativos
- `img/` — capa, capturas e vídeo de gameplay

## Publicar uma versão nova do jogo

Copiar os cinco arquivos dos assets do aplicativo por cima de `jogar/` e dar push. A versão do
site e a do aplicativo precisam ter o mesmo `APP_VERSION` para entrarem na mesma sala online.

## Domínios

- `sugarstrike.com.br` — principal (arquivo `CNAME` deste repositório)
- `sugar-strike.com` — redireciona para cá, servido por outro repositório

## Estado em 15/08/2026

O jogo continua **também** em `vmgames.com.br/sugar-strike/`, que é onde o AdSense já está
aprovado e servindo anúncio. Só depois que este domínio for aprovado no AdSense é que a página
do vmgames passa a redirecionar para cá.
