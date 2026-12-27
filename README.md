# Kyoto University GSGES Doctoral Dissertation Template

**[Download ZIP](https://github.com/YE-NONO/dissertation-template/archive/refs/heads/main.zip)** (no GitHub account needed) · [Preview PDF](sample.pdf)

I made this **unofficial LaTeX template** from my own doctoral dissertation at Kyoto University's [Graduate School of Global Environmental Studies (GSGES)](https://www.ges.kyoto-u.ac.jp/en/). Other graduate schools may have different requirements.

> I prepared this template for my own use and share it freely for reference, but I take no responsibility for any errors or problems arising from its use.

The three-study structure and two-sided, 165 × 242 mm pages reflect my dissertation. Check the current GSGES instructions for your program and submission year before using this layout.

The sample PDF shows the Kyoto University emblem. The editable template uses a graduation cap by default.

## Getting started

- **Overleaf** — Choose [New project → Existing project (.zip)](https://docs.overleaf.com/managing-projects-and-files/uploading-a-project) and upload the ZIP. If Overleaf keeps the outer folder, move its contents to the project root. Set `dissertation.tex` as the main document and select **pdfLaTeX**.
- **VS Code** — Unzip the download and open the folder containing `dissertation.tex`. With pdfLaTeX and Biber installed, run `latexmk -pdf dissertation.tex` in the integrated terminal.
- **GitHub** — Click **[Use this template](https://github.com/new?template_owner=YE-NONO&template_name=dissertation-template)** to create your own repository.

## Replacing the graduation cap

The university restricts use of the emblem, so it appears only in the sample PDF. Please obtain the image directly from Kyoto University and keep it local.

1. Check [Kyoto University's emblem rules](https://www.kyoto-u.ac.jp/ja/about/operation/symbol/name). The template license does not grant permission to use the university emblem.
2. If authorized, go to [Kyoto University's official download instructions](https://www.kyoto-u.ac.jp/en/about/profile/emblems/our-emblem-and-school-color) and follow **Downloadable visual elements** ([Japanese instructions](https://www.kyoto-u.ac.jp/ja/about/operation/symbol/vi)). Access is restricted. If you cannot sign in, ask your supervisor or the GSGES office for help.
3. Choose the blue circular emblem **E-C** in PNG format. Unzip the download and save the image as **`E-C.png`** beside **`dissertation.tex`** in the top-level project folder. In Overleaf, upload it to that same folder.
4. Recompile from scratch in Overleaf, or run `latexmk -g -pdf dissertation.tex` locally. Both the cover and the degree page will use the new image. No LaTeX edits are needed.

## Editing the template

1. Replace `Name` and the bracketed fields in `dissertation.tex`. The cover and acknowledgements share the author and supervisor names. Leave the subtitle or dedication empty to omit it.
2. Check the degree wording in `\degreeinfo`. The default follows the GSGES descriptions for [Global Environmental Studies](https://www.ges.kyoto-u.ac.jp/en/education/programs/dpge) and [Environmental Management](https://www.ges.kyoto-u.ac.jp/en/education/programs/dpem).
3. Edit the titles in `\thesischapter` and `\chapter`. Each numbered chapter has its own folder with an abstract, main text, appendix and space for figures. Keep chapter numbers aligned with folder names.
4. Write in `chapters/`. Replace each entire `\guide{...}` command with your text. Adapt the headings to your studies and personalize the three lines in `chapters/acknowledgements.tex`.
5. Add entries to `chapters/bibliography.bib`. Cite them with `\citep{key}` or `\citet{key}`. The introduction has its own reference list. The numbered chapters and conclusion share the final list. Biber may report no citations until you add the first one.

## Template credits

Adapted from [Template for doctoral dissertations at Stockholm School of Economics](https://www.overleaf.com/latex/templates/template-for-doctoral-dissertations-at-stockholm-school-of-economics/zwnndmctgwfd) by Adam Altmejd, uploaded to Overleaf by Nurit Nobel under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See also the [original source repository](https://github.com/adamaltmejd/SSE-LaTeX-Dissertation-Template).

This adaptation revises the cover and degree page for GSGES, simplifies the style files, and adds a three-chapter structure with writing prompts and per-chapter appendices.

The graduation cap uses the [Font Awesome 5 Free](https://fontawesome.com/v5/icons/graduation-cap?style=solid) font by Fonticons, Inc. ([SIL OFL 1.1](https://openfontlicense.org/open-font-license-official-text/)).
