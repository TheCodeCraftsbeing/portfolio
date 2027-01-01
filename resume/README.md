# Resume source

`source.tex` is the LaTeX source for `../assets/Arunprakash.pdf`.
The original PDF was produced with LaTeX, but its source was not in the repo,
so this file was rebuilt to match the original layout (11pt article, A4, 0.4in margins).

Rebuild with:

    cd resume && pdflatex source.tex && cp source.pdf ../assets/Arunprakash.pdf
