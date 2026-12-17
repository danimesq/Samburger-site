# Samburger

Site institucional e de apresentação da **Samburger**, com o conceito visual “o hambúrguer de outro mundo”.

## Estrutura
- `index.html`: página única com apresentação, cardápio por categorias, identidade e informações de pedido.
- `assets/site.css`: identidade visual escura, dourada e responsiva.
- `assets/site.js`: menu mobile, animações de entrada acessíveis e ano automático.
- `assets/logo.svg` e `assets/hero.svg`: ilustrações vetoriais próprias, sem dependência de imagens externas.

## Desenvolvimento
Abra `index.html` diretamente no navegador. Não há dependências, build ou backend.

## Publicação
- **Vercel:** importe este repositório. O site é estático; use a raiz como diretório de saída e não configure comando de build.
- **GitHub Pages:** em Settings → Pages, selecione **GitHub Actions** como origem. O workflow em `.github/workflows/pages.yml` publica cada atualização da branch `main`.

Os canais de pedido, produtos específicos, ingredientes, preços e horários não foram inventados. Complete essas informações antes de anunciar vendas pelo site.
