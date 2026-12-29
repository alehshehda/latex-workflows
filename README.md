# latex-workflows

Composable GitHub Actions reusable workflows for compiling LaTeX documents to PDF, updating a single rolling `latest` release, and optionally deploying to GitHub Pages.

## Workflows

### `latex-release.yml`
Compiles the LaTeX document (`xu-cheng/latex-action` v4), uploads `compiled-pdf` (`retention-days: 1`), and creates or updates the rolling `latest` release on `main`/`master` pushes (or `workflow_dispatch` on those branches) when `publish_release` is `true`. Requires `contents: write`.

| Input | Default | Description |
| :--- | :--- | :--- |
| `pdf_name` | `<repo>.pdf` | Output PDF filename |
| `root_file` | `main.tex` | Root `.tex` file relative to `working_directory` |
| `working_directory` | `.` | Directory containing `root_file` |
| `latex_args` | `-pdf -bibtex -interaction=nonstopmode -halt-on-error` | `latexmk` arguments |
| `os` | `alpine` | TeX Live image base (`alpine` or `debian`) |
| `publish_release` | `true` | Update the `latest` release on default branch pushes or `workflow_dispatch` |

**Outputs:** `pdf_name`, `should_publish`

### `deploy-pages.yml`
Downloads the `compiled-pdf` artifact from the current workflow run, builds a redirect `index.html`, and deploys to GitHub Pages. Requires `pages: write` and `id-token: write`.

| Input | Default | Description |
| :--- | :--- | :--- |
| `pdf_name` | *(required)* | Compiled PDF filename inside `compiled-pdf` |
| `pages_lang` | `pl` | HTML `lang` attribute on the redirect page |

## Caller Examples

Use `paths:` in the caller workflow so documentation-only commits (e.g., `README.md`) do not trigger builds. For hardened callers, pin reusable workflow references to a full 40-character commit SHA with a version comment (e.g., `@<sha> # v1.1.0`) instead of `@v1`.

### Private Repository (Release Only)

```yaml
on:
  push:
    branches: [main, master]
    paths: ['**.tex', '**.bib', '**.bst', '**.cls', '**.sty', 'images/**', 'logos/**']
  pull_request:
    branches: [main, master]
    paths: ['**.tex', '**.bib', '**.bst', '**.cls', '**.sty', 'images/**', 'logos/**']
  workflow_dispatch:

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

permissions: {}

jobs:
  latex:
    permissions:
      contents: write
    uses: alehshehda/latex-workflows/.github/workflows/latex-release.yml@v1
```

### Public Repository (Release + GitHub Pages)

```yaml
on:
  push:
    branches: [main, master]
    paths: ['**.tex', '**.bib', '**.bst', '**.cls', '**.sty', 'images/**', 'logos/**']
  pull_request:
    branches: [main, master]
    paths: ['**.tex', '**.bib', '**.bst', '**.cls', '**.sty', 'images/**', 'logos/**']
  workflow_dispatch:

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

permissions: {}

jobs:
  latex:
    permissions:
      contents: write
    uses: alehshehda/latex-workflows/.github/workflows/latex-release.yml@v1

  pages:
    needs: latex
    if: needs.latex.outputs.should_publish == 'true'
    permissions:
      pages: write
      id-token: write
    uses: alehshehda/latex-workflows/.github/workflows/deploy-pages.yml@v1
    with:
      pdf_name: ${{ needs.latex.outputs.pdf_name }}
```
