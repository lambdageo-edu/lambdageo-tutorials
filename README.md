# Tutoriais LambdaGeo

Coleção de tutoriais práticos e independentes de programação e ferramentas de desenvolvimento. Cada tutorial é autocontido: não exige ter cursado uma disciplina inteira, só os pré-requisitos que ele mesmo declara. O site é feito com [MkDocs](https://www.mkdocs.org/) e o tema Material e faz parte da coleção de livros do LambdaGeo (UFMA).

<!-- CONFERIR: endereço publicado. O mkdocs.yml não tem site_url; pelo padrão do GitHub Pages deve ser https://lambdageo-edu.github.io/lambdageo-tutorials/ -->
**Leia online:** https://lambdageo-edu.github.io/lambdageo-tutorials/

## Tutoriais disponíveis

- **Docker:** da CLI pura ao Docker Compose, em cinco capítulos (exploração guiada, ciclo de vida e volumes, tradução para Compose, otimização de imagens, tarefa Polyglot Full-Stack) e uma cheat sheet.
- **Clojure e ClojureScript:** uma Todo List full-stack com Ring/Reitit no backend, Reagent e Shadow-CLJS no frontend e SQLite.
- **Elixir e Phoenix LiveView:** a mesma Todo List com Ecto (schemas, migrations, changesets) e LiveView.
- **Haskell:** adaptação dos capítulos 5 e 11 de *Real World Haskell*: uma biblioteca de pretty printing para JSON, testada com QuickCheck e com cobertura medida pelo HPC.

## Como gerar o site localmente

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
mkdocs serve           # abre em http://127.0.0.1:8000
mkdocs build --strict  # gera o site em site/ e falha em qualquer aviso
```

## Publicação

O workflow `.github/workflows/deploy.yml` roda `mkdocs build --strict` em pull requests e, a cada push na `main`, faz o build e o `mkdocs gh-deploy`, publicando na branch `gh-pages`.

## Como contribuir com um tutorial

Veja o [CONTRIBUTING.md](CONTRIBUTING.md): cada tutorial vive em `docs/<nome>/` com sua `index.md` e sua pasta `img/`, entra no `nav` do `mkdocs.yml` e precisa passar no `mkdocs build --strict`.

## Autor

Sérgio Souza Costa — LambdaGeo / UFMA.

## Licença

O texto segue a [CC BY-NC-SA 4.0](LICENSE). O código dos exemplos segue a licença MIT ([LICENSE-CODIGO](LICENSE-CODIGO)).
