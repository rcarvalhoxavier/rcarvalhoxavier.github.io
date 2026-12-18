# rcarvalhoxavier.dev

Blog pessoal em [Jekyll](https://jekyllrb.com/), publicado pelo GitHub Pages em <https://rcarvalhoxavier.dev>, com o tema [The Plain](https://github.com/heiswayi/the-plain).

## Rodar localmente

```bash
bundle install
bundle exec jekyll serve --drafts
```

O site fica em <http://localhost:4000>.

## Escrever um post

1. Copie `_drafts/modelo-de-post.md` para `_drafts/` com outro nome e escreva.
2. Para publicar, mova o arquivo para `_posts/` com o nome `AAAA-MM-DD-titulo-do-post.md`.

O sitemap (`/sitemap.xml`) e o feed (`/feed.xml`) são gerados automaticamente.

## Verificação

A cada push, o workflow `.github/workflows/verificar-site.yml` gera o site e roda o `html-proofer` para checar HTML e links internos. Para rodar o mesmo localmente:

```bash
JEKYLL_ENV=production bundle exec jekyll build
bundle exec htmlproofer ./_site --disable-external --no-enforce-https --swap-urls '^https\://rcarvalhoxavier\.dev:'
```
