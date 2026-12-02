<div align="center">

<img src="images/logo.png" width="128" alt="OntoDL+">

# OntoDL+

**A language server and VS Code extension for the OntoDL+ ontology language.**

[![CI](https://github.com/le-lab-um/ontodl-vscode/actions/workflows/ci.yml/badge.svg)](https://github.com/le-lab-um/ontodl-vscode/actions/workflows/ci.yml)
[![CodeQL](https://github.com/le-lab-um/ontodl-vscode/actions/workflows/codeql.yml/badge.svg)](https://github.com/le-lab-um/ontodl-vscode/actions/workflows/codeql.yml)
[![Visual Studio Marketplace](https://img.shields.io/visual-studio-marketplace/v/le-lab-um.ontodlplus?label=marketplace)](https://marketplace.visualstudio.com/items?itemName=le-lab-um.ontodlplus)
[![License: MIT](https://img.shields.io/github/license/le-lab-um/ontodl-vscode)](LICENSE)

</div>

[OntoDL+](https://epl.di.uminho.pt/~gepl/GEPL_DS/OntoDL/) is a textual language for writing ontologies and compiling them to OWL, Graphviz DOT, Alloy and Prolog. This extension focuses on the editing side of that workflow: it gives `.odlp` files a language server in Visual Studio Code.

<p align="center">
  <img src="images/editor.png" alt="An OntoDL+ ontology open in Visual Studio Code, with syntax highlighting" width="840">
</p>

## Features

### Highlighting

A TextMate grammar colors `.odlp` files, and semantic tokens are on by default. Keywords, concepts, individuals, relations, attributes and comments each keep their own color. Line comments start with `%`.

### Completions

Completions offer the language keywords together with the concepts, individuals, relations and attributes already declared in the file.

<p align="center">
  <img src="images/completions.gif" alt="Typing a relation name and accepting a completion" width="840">
</p>

### Diagnostics

Syntax errors and semantic warnings appear as you type. Undeclared names, missing `expand` targets, and similar checks are reported in place.

<p align="center">
  <img src="images/diagnostics.gif" alt="A warning on an individual that was never declared" width="840">
</p>

### Hover, navigation and rename

Hover shows the symbol kind and, for a relation, its domain and counterdomain. Go to Definition, Find References and Rename are available from the editor. Rename rejects keywords and name clashes.

<p align="center">
  <img src="images/hover.gif" alt="Hovering a relation to see its domain and counterdomain" width="840">
</p>

### Graph

**OntoDL+: Show Graph** opens an interactive Graphviz diagram beside the editor. Pan, zoom, double-click to fit, and save a PNG.

<p align="center">
  <img src="images/graph.gif" alt="Opening the ontology graph, zooming, and fitting it back into the view" width="840">
</p>

### Also included

- **Outline and folding** — sections and declarations in the Outline view, with foldable regions for the same structure
- **`expand`** — include another file inside a section; cycles and unreadable paths are reported as warnings
- **Snippet and new project** — insert an ontology skeleton with `Ctrl+Alt+O` (`Cmd+Alt+O` on macOS), or create a starter project from the OntoDL+ sidebar
- **Portuguese and English keywords** — `Ontologia` / `Ontology`, `conceitos` / `concepts`, `iof` / `instancia`, and the other aliases in the grammar

The optional `restricoes` / `restrictions` section is parsed so those files stay valid. The clauses are not executed as Prolog.

## Example

A complete ontology from the test fixtures (`language/test/fixtures/mapaWithAtribs.odlp`):

```ontodlp
Ontologia mapa

atributos {
    distância:string,
    descrição:string,
    distrito:string,
    nome:string,
    população:string
}

conceitos {
    Ligação[distância],
    Cidade[descrição, distrito, nome, população]
}

individuos { brg, bcl, ptl, lig-ptl-bcl }

relacoes {
    temDestino[domain: Ligação, codomain: Cidade],
    temOrigem[domain: Ligação, codomain: Cidade],
    éDestinoDe[domain: Cidade, codomain: Ligação, props: inversaDe=temDestino],
    éOrigemDe[domain: Cidade, codomain: Ligação, props: inversaDe=temOrigem]
}

triplos {
    brg = iof => Cidade [descrição="Cidade dos Arcebispos", distrito="Braga", nome="Braga", população="140000"];
    bcl = iof => Cidade [descrição="Cidade do Galo", distrito="Braga", nome="Barcelos", população="60000"];
    ptl = iof => Cidade [descrição="Vila mais antiga de Portugal", distrito="Viana do Castelo", nome="Ponte de Lima", população="70000"];
    lig-ptl-bcl =[ iof => Ligação[distância="19"]; temDestino => bcl; temOrigem => ptl]
} .
```

## Installation

Requires [Visual Studio Code](https://code.visualstudio.com/) 1.100 or later.

### From the Marketplace

Install [OntoDL+](https://marketplace.visualstudio.com/items?itemName=le-lab-um.ontodlplus) from the Visual Studio Marketplace, search for **OntoDL+** in the Extensions view, or run:

```bash
code --install-extension le-lab-um.ontodlplus
```

### From a VSIX

From a clone of this repository, with [Node.js](https://nodejs.org/) 22 and a Java runtime (needed to generate the ANTLR parser):

```bash
npm ci
npx @vscode/vsce package
```

Then, in VS Code, choose **Extensions: Install from VSIX…** and select the generated `.vsix`.

### From source

```bash
git clone https://github.com/le-lab-um/ontodl-vscode.git
cd ontodl-vscode
npm ci
npm run compile
```

Open the folder in VS Code and run the **Launch Client** configuration. In the Extension Development Host, open a `.odlp` file.

## Usage

Open any `.odlp` file, or create one from the **OntoDL+** activity-bar view (**Projects**), which writes a starter `main.odlp`.

| Command | Where it appears |
| --- | --- |
| **OntoDL+: Show Graph** | Command Palette, editor title, and editor context menu, when a `.odlp` file is active |

The graph opens beside the editor. You can pan, zoom, double-click to reset the fit, and save a PNG.

| Key | Action |
| --- | --- |
| `Ctrl+Alt+O` (`Cmd+Alt+O` on macOS) | Insert the **Ontology skeleton** snippet (prefix `ontology`) |

| Setting | Values | Default |
| --- | --- | --- |
| `ontodl.trace.server` | `off`, `messages`, `verbose` | `off` |

`ontodl.trace.server` traces communication between the editor and the language server.

## Architecture

The repository is split into three packages. The editor talks to a language server over JSON-RPC (LSP, plus the custom `ontodl/graph` request). The server delegates parsing, `expand`, the symbol table and DOT generation to `@ontodl/language`. The client renders that DOT with Graphviz compiled to WebAssembly.

```mermaid
flowchart LR
  editor[VS Code] --> client[Extension client]
  client -->|"JSON-RPC (LSP + ontodl/graph)"| server[Language server]
  server --> language["@ontodl/language"]
  client --> webview[Graph webview]
```

## Repository layout

```
.
├── client/                 # VS Code extension
│   ├── src/                # activation, graph webview, new-project command
│   ├── syntaxes/           # TextMate grammar
│   └── media/              # activity-bar icon
├── server/                 # Language server (vscode-languageserver)
├── language/               # Grammar and analysis library
│   ├── grammar/            # OntoDLPlus.g4
│   └── src/                # parse walk, symbols, expand, DOT
├── snippets/               # Ontology skeleton snippet
├── scripts/                # e2e tests and git hooks
└── .github/workflows/      # CI, CodeQL, dependency review, publish
```

## Development

Build and test with **Node.js 22**. A Java runtime is required for `npm run compile`, which runs the ANTLR 4 generator before TypeScript.

```bash
npm ci                # also installs Lefthook hooks and package dependencies
npm run compile       # generate the parser, then tsc -b
npm run watch         # TypeScript watch (used by Launch Client)
npm run test:language # language-package unit tests
npm test              # language tests, then extension e2e tests
npm run lint          # ESLint
npm run lint:oxlint   # Oxlint
npm run knip          # unused files, exports and dependencies
```

`npm ci` installs [Lefthook](https://lefthook.dev) hooks (`lefthook.yml`) that mirror the CI checks and the rules in `CONTRIBUTING.md`:

- **pre-commit** — Oxlint and ESLint on staged files, actionlint on workflows, no commits on `main`
- **commit-msg** — `feature|fix|test|chore: message` and an `AI-assisted` trailer
- **pre-push** — branch name, no push to `main`, compile, lint, knip, actionlint and language tests

Extension e2e tests download VS Code and are opt-in: `npx lefthook run e2e` (they already run under `npm test`).

## Contributing

Contribution rules — branches, commit messages and pull requests — are in [`CONTRIBUTING.md`](CONTRIBUTING.md). During the current course edition, only the project team can contribute.

## Team

Developed by Grupo 4 — Henrique Guimarães Pereira, João Machado Gonçalves and Carlos Diogo Fernandes Pina — within [LE-LAB-UM](https://le-lab-um.github.io/) (Language Engineering Lab, Universidade do Minho).

## Report

The lab hosts a short project page for this work: [A Language Server and VS Code Extension for OntoDL+](https://le-lab-um.github.io/ontodl-vscode.html). The full write-up is available as a [PDF report](https://le-lab-um.github.io/assets/publications/ontodl-vscode-report.pdf).

Released under the [MIT License](LICENSE).
