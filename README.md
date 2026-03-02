# TCC em LaTeX (VS Code + GitHub)

Template para escrever TCC com `abntex2`, editar no VS Code e versionar no GitHub.

## Visao geral

- Classe LaTeX: `abntex2` (formato academico ABNT).
- Build local: `latexmk` + `pdflatex`.
- Editor recomendado: VS Code com `LaTeX Workshop`.
- CI: GitHub Actions gera `main.pdf` e publica artifact.

## Estrutura do projeto

- `main.tex`: arquivo principal (metadados + ordem dos capitulos).
- `src/preamble.tex`: pacotes e configuracoes globais.
- `src/chapters/`: capitulos do texto.
- `src/references/referencias.bib`: bibliografia BibTeX.
- `.vscode/settings.json`: receita `latexmk` e build automatico ao salvar.
- `.vscode/extensions.json`: extensoes recomendadas.
- `.github/workflows/latex.yml`: build do PDF no GitHub Actions.

## Setup local (macOS)

1. Instale o MacTeX:
```bash
brew install --cask mactex
```

2. Reabra o terminal, ou carregue o PATH na sessao atual:
```bash
eval "$(/usr/libexec/path_helper)"
```

3. Valide o ambiente:
```bash
which latexmk
which pdflatex
```

4. Instale o VS Code e a extensao recomendada `james-yu.latex-workshop`.

## Como compilar

No VS Code:

1. Abra a pasta do projeto.
2. Abra `main.tex`.
3. Salve (`Cmd+S`) para disparar build automatico (`onSave`).
4. Abra o PDF pelo comando `LaTeX Workshop: View LaTeX PDF file`.

No terminal:

```bash
latexmk -pdf -interaction=nonstopmode -synctex=1 main.tex
```

Limpeza de arquivos auxiliares (mantem PDF):

```bash
latexmk -c
```

## Troubleshooting rapido

### Erro de conflito entre casks

Se aparecer:

`Error: Cask 'mactex-no-gui' conflicts with 'mactex'.`

Voce precisa manter apenas um dos dois casks instalados. Neste projeto, use `mactex`.

### `latexmk not found` mesmo com MacTeX instalado

1. Rode:
```bash
eval "$(/usr/libexec/path_helper)"
```
2. Feche e abra o VS Code (`Cmd+Q` e abrir novamente).
3. Teste de novo com `which latexmk`.

### Build falha no VS Code mas funciona no terminal

1. Rode `Developer: Reload Window` no VS Code.
2. Tente `LaTeX Workshop: Build LaTeX project`.
3. Veja logs em `View > Output > LaTeX Workshop`.

## GitHub Actions

Workflow: `.github/workflows/latex.yml`

- Dispara em push para `main` e em pull requests.
- Compila `main.tex`.
- Publica `main.pdf` como artifact `tcc-pdf`.

## Uso com IA

Este repositorio inclui um guia dedicado para agentes em `AGENTS.md`.
Leia esse arquivo antes de pedir alteracoes automaticas no texto, estrutura ou configuracao.

## Proximos ajustes recomendados

- Atualizar metadados em `main.tex` (titulo, autor, orientador, instituicao).
- Adaptar o template para as regras especificas da sua faculdade.
- Substituir capitulos de exemplo e bibliografia por conteudo real.
