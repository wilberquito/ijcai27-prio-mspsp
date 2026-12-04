# Compiling the paper with latexmk

Overleaf compiles the paper in the browser. Locally, `latexmk` does the same job: it runs
`pdflatex` and `bibtex` as many times as the references and labels need.

Run every command from the repository root, the folder that holds `main.tex`.
`ijcai27.sty` and `named.bst` sit there too, so no `TEXINPUTS` or `BSTINPUTS` is needed.

## Build once

```sh
latexmk -pdf main.tex
open main.pdf
```

This writes `main.pdf` next to `main.tex`. `main.pdf` is tracked in git, so every build
shows it as modified.

## Rebuild on every save

```sh
latexmk -pdf -pvc main.tex
```

- It watches `main.tex` and every file it reads (`abstract.tex`, `macros.tex`,
  `references.bib`), and rebuilds when one of them is saved.
- It opens the PDF in the default viewer (Preview on macOS). Preview shows the new
  version when you switch back to it.
- If a build fails, it keeps watching: fix the error and save again.
- Add `-view=none` if you do not want it to open a viewer.
- Stop it with Ctrl+C.

## When the build fails

```sh
latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex
grep -A2 '^!' main.log
```

The first line starting with `!` is the error, and the `l.<n>` line under it gives the
line number in the source. The exit code is not zero.

If the build stays broken after you fix the source, old auxiliary files may be the cause.
Clean them and build again:

```sh
latexmk -c -bibtex
latexmk -pdf main.tex
```

## Clean up

| Command | Removes | Keeps |
| --- | --- | --- |
| `latexmk -c` | `.aux`, `.log`, `.fls`, `.fdb_latexmk`, `.out`, `.blg` | `main.pdf`, `main.bbl` |
| `latexmk -c -bibtex` | the same, plus `main.bbl` | `main.pdf` |

Do not use `latexmk -C`: it also deletes `main.pdf`, which is tracked.

There is no `.gitignore`, so the files above show up as untracked after a build. To hide
them, add these lines to a `.gitignore` at the root:

```
*.aux
*.bbl
*.blg
*.fdb_latexmk
*.fls
*.log
*.out
*.synctex.gz
build/
```

## Build outside the source folder

```sh
latexmk -pdf -outdir=build main.tex
open build/main.pdf
```

Every generated file goes to `build/`, including the PDF, so the tracked `main.pdf` is
not updated. Clean it with `latexmk -outdir=build -c`.

## Missing packages

BasicTeX ships far fewer packages than Overleaf. If a build stops on
`File 'something.sty' not found`, find the package that contains the file and install it:

```sh
tlmgr search --global --file something.sty
sudo tlmgr install <package>
```

## Before pushing

Build once more and run the anonymity checks from the root `README.md` on the new
`main.pdf`. Overleaf rebuilds the paper itself after the push.
