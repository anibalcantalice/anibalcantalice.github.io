# Site de Aníbal Cantalice

Site pessoal e acadêmico de **Aníbal Cantalice**, etnobiólogo e cientista de dados,
feito com [Quarto](https://quarto.org) e publicado no GitHub Pages.

**Endereço:** <https://anibalcantalice.github.io/>

## Páginas

| Arquivo | Página |
|---|---|
| `index.qmd` | Início (foto e apresentação) |
| `sobre.qmd` | Sobre (formação, interesses, competências e currículo) |
| `blog/index.qmd` | Blog (em construção) |
| `projetos.qmd` | Projetos (em construção) |
| `publicacoes.qmd` | Publicações (lista e filtros por tipo) |

O menu, o título do site e os links de perfis (ORCID, Google Scholar, Scopus,
Lattes, GitHub, ResearchGate, LinkedIn e e-mail) ficam em `_quarto.yml`.
As imagens ficam na pasta `img/`.

## Como editar

- **Publicações:** em `publicacoes.qmd`, copie um bloco `{ title: ..., author: ..., date: ..., category: ..., path: ..., description: ... }`
  e preencha. A categoria pode ser `artigo`, `capitulo`, `livro` ou `divulgacao`.
  A lista é ordenada pela data automaticamente.
- **Novo post no blog:** crie uma pasta em `blog/posts/nome-do-post/` com um
  arquivo `index.qmd`.
- **Currículo em PDF:** quando o arquivo estiver pronto, siga as instruções
  do comentário na seção "Currículo" de `sobre.qmd`.

## Visualizar no computador

No terminal, dentro desta pasta:

```bash
quarto preview
```

O site abre no navegador e se atualiza enquanto você edita.

## Publicar

A publicação é automática. O GitHub Action em `.github/workflows/publish.yml`
monta o site e publica na branch `gh-pages` a cada `git push` na branch `main`:

```bash
git add .
git commit -m "Descreva a mudança"
git push
```

Em poucos minutos a nova versão aparece em <https://anibalcantalice.github.io/>.

A pasta `_site/` é só a versão local gerada pelo `quarto render` e não vai
para o GitHub.
