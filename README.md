# Blog do Rafael Lino

[![Status do deploy em produção (`master`)](https://github.com/Rafaellinos/rafaelino.github.io/actions/workflows/workflow.yml/badge.svg?branch=master)](https://github.com/Rafaellinos/rafaelino.github.io/actions/workflows/workflow.yml)

Blog pessoal sobre engenharia de software, com artigos sobre SOLID, padrões de projeto, AWS e Apache Kafka. O site é gerado com Jekyll e usa uma versão adaptada do tema Chirpy.

**Site:** [blog.veloso-lino.dev](https://blog.veloso-lino.dev)

## Como rodar localmente

Use Ruby 2.6 e Bundler 2.4.22, as versões usadas na esteira. Na raiz do repositório, execute:

```bash
gem install bundler -v 2.4.22
bundle install
bundle exec jekyll serve
```

Abra <http://localhost:4000>.

## Como editar o conteúdo

- [`_posts/`](_posts/): artigos em Markdown. Use o formato `AAAA-MM-DD-titulo.md` para novos posts.
- [`_tabs/`](_tabs/): páginas da navegação, como Sobre, Categorias e Tags.
- [`_config.yml`](_config.yml): configurações do site, incluindo domínio, fuso horário e paginação.

## Build e validação

```bash
bundle exec jekyll build
```

O site estático é gerado em `_site/`. Para gerar o build de produção e validar o HTML e os links internos com HTMLProofer, execute:

```bash
bash tools/test.sh --build
```

## Esteira de deploy

O workflow [Deploy Front Production](.github/workflows/workflow.yml) roda a cada push em `master`. O GitHub Actions gera o site, publica `_site/` no Amazon S3 e invalida o cache do Amazon CloudFront.
