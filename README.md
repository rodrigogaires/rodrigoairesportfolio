# Portfólio Rodrigo Aires

Site estático, sem build. Um `index.html` e a pasta `assets/` com as imagens.

## Publicar na Vercel
1. Acesse vercel.com/new e arraste esta pasta, ou rode `vercel` dentro dela (Framework: Other, sem build command, sem output directory).
2. O site sobe em um endereço `*.vercel.app`. Domínio próprio: Settings > Domains.

## Antes de divulgar
- `robots.txt` e a meta `noindex` bloqueiam o Google de propósito. Para aparecer em buscas, apague `robots.txt` e a linha `<meta name="robots" ...>` do `index.html`.
- Placar da Premier League: o código tenta buscar resultados ao vivo (TheSportsDB). Se a API falhar, aparece o retrato fixo (`var SNAP` no `index.html`).
- Para trocar o idioma padrão, o botão PT/EN salva a escolha no navegador.
