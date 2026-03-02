# AGENTS.md

Guia para qualquer IA que for trabalhar neste repositorio.
Objetivo: reduzir ambiguidades, evitar mudancas quebradas e acelerar entregas consistentes.

## 1) Contexto do projeto

Este repo e um template de TCC em LaTeX com classe `abntex2`.
O documento principal e compilado a partir de `main.tex`, que inclui capitulos em `src/chapters/` e bibliografia em `src/references/referencias.bib`.

Stack principal:

- LaTeX (`abntex2`, `abntex2cite`)
- `latexmk` + `pdflatex`
- VS Code + extensao `LaTeX Workshop`
- GitHub Actions para build de PDF

## 2) Objetivo do agente

Ao atuar neste projeto, o agente deve:

- manter o documento compilavel;
- preservar a estrutura academica ABNT;
- fazer alteracoes pequenas e rastreaveis;
- evitar mexer em arquivos que nao sao necessarios para a tarefa.

## 3) Mapa rapido de arquivos

- `main.tex`
  - Define metadados (titulo, autor, orientador, instituicao etc.).
  - Controla a ordem dos capitulos com `\input{...}`.
- `src/preamble.tex`
  - Pacotes globais, configuracoes de tipografia e links.
  - Lugar certo para adicionar/remover pacotes.
- `src/chapters/*.tex`
  - Conteudo textual dos capitulos.
  - Nomes seguem prefixo numerico (`01-...`, `02-...`).
- `src/references/referencias.bib`
  - Entradas bibliograficas usadas por citacoes no texto.
- `.vscode/settings.json`
  - Receita de build `latexmk` e PATH para TeX no macOS.
- `.github/workflows/latex.yml`
  - Build em CI e upload do `main.pdf` como artifact.
- `.gitignore`
  - Ignora artefatos de compilacao (`*.aux`, `*.log`, `*.toc` etc.).

## 4) Ambiente esperado

Sistema alvo principal: macOS com MacTeX instalado.

Comandos de verificacao:

```bash
which latexmk
which pdflatex
```

Se os comandos nao forem encontrados:

```bash
eval "$(/usr/libexec/path_helper)"
```

Depois, reabrir o VS Code.

## 5) Comandos padrao de trabalho

Build completo:

```bash
latexmk -pdf -interaction=nonstopmode -synctex=1 main.tex
```

Limpar auxiliares (mantem PDF):

```bash
latexmk -c
```

Rebuild forcado (quando cache estiver estranho):

```bash
latexmk -gg -pdf -interaction=nonstopmode -synctex=1 main.tex
```

## 6) Regras de edicao (importante)

1. Nao mover nem renomear `main.tex` sem pedido explicito.
2. Nao adicionar pacotes em capitulos; adicionar em `src/preamble.tex`.
3. Nao quebrar a ordem de capitulos sem alinhamento com a tarefa.
4. Nao commitar artefatos gerados (`*.aux`, `*.log`, etc.).
5. Evitar mudancas de formatacao em massa sem necessidade.
6. Sempre manter texto e referencias coerentes (citacoes no texto devem existir no `.bib`).

## 7) Fluxos comuns

### Adicionar capitulo novo

1. Criar arquivo em `src/chapters/` com prefixo numerico.
2. Inserir `\input{...}` no ponto correto de `main.tex`.
3. Rodar build e verificar se PDF gerou sem erro.

### Adicionar referencia bibliografica

1. Inserir entrada BibTeX em `src/references/referencias.bib`.
2. Usar `\cite{chave}` no texto.
3. Rodar build (`latexmk` ja executa bibtex quando necessario).

### Ajustar metadados do trabalho

Editar apenas o bloco de metadados em `main.tex`:
`\titulo`, `\autor`, `\local`, `\data`, `\orientador`, `\instituicao`, `\tipotrabalho`, `\preambulo`.

## 8) Checklist minimo antes de concluir uma tarefa

- Build local conclui com exit code 0.
- `main.pdf` foi gerado/atualizado.
- Nao ha mudancas acidentais fora do escopo.
- README/AGENTS atualizados se o fluxo do projeto mudou.

## 9) Diagnostico rapido de erros frequentes

- Erro: conflito de cask `mactex` vs `mactex-no-gui`.
  - Solucao: manter apenas um instalado.
- Erro: `latexmk not found`.
  - Solucao: carregar PATH com `path_helper` e reabrir VS Code.
- Erro: build nao dispara no VS Code.
  - Solucao: abrir `main.tex`, salvar arquivo e usar comando `LaTeX Workshop: Build LaTeX project`.
  - Logs: `View > Output > LaTeX Workshop`.

## 10) Padrao de resposta esperado de um agente

Quando concluir uma tarefa, o agente deve informar:

- o que foi alterado;
- em quais arquivos;
- como validou (comando de build);
- qualquer limitacao pendente (se houver).
