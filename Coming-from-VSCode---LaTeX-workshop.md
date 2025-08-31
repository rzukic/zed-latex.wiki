Here are some instructions for doing some of the stuff available in the VSCode UI and LaTeX workshop settings.
Most of these are pointing the user to use a [configuration file for `latexmk`](https://man.archlinux.org/man/latexmk.1#LIST_OF_CONFIGURATION_VARIABLES_USABLE_IN_INITIALIZATION_FILES) (latexmkrc).
These assume that you are using `latexmk` (the default for this extension) for your project.

<table>
<tr>
<td>

<img width="413" height="263" alt="image" src="https://github.com/user-attachments/assets/955bc3f6-2f98-460c-ae70-235131b5d16b" />

</td>
<td>

you can clean auxiliary and other files by running this in the terminal:
```sh
latexmk -C
```

The LaTeX compiler can be set in a `latexmkrc` file:
```perl
$pdf_mode = 1; # to use pdflatex
$pdf_mode = 2; # tex -> ps -> pdf
$pdf_mode = 2; # tex -> dvi -> pdf
$pdf_mode = 4; # to use lualatex
$pdf_mode = 5; # to use xelatex
```

</td>
</tr>
<tr>
<td>

"latex-workshop.docker.image.latex" setting <br>(building inside a docker container)

</td>
<td>

See [this section](https://github.com/rzukic/zed-latex/wiki/Build-Document#build-in-dev-container) of the build page in this wiki.

</td>
</tr>
<tr>
<td>

"latex-workshop.formatting.latex" <br>
"latex-workshop.formatting.latexindent.args" <br>
"latex-workshop.formatting.latexindent.path" <br>
"latex-workshop.formatting.tex-fmt.args"

</td>
<td>

See [the formatting wiki page](https://github.com/rzukic/zed-latex/wiki/Formatting)

</td>
</tr>
<tr>
<td>

"latex-workshop.latex.texDirs"<br>
"latex-workshop.latex.bibDirs"

</td>
<td>

Set `BIBINPUTS` and/or `TEXINPUTS` for the texlab process (see [this section](https://github.com/rzukic/zed-latex/wiki/Extra-directories-for-LaTeX#-for-something-else)). Note that unlike VSCode, this affects both completions and the build.

</td>
</tr>
<tr>
<td>

"latex-workshop.latex.clean.command"<br>
"latex-workshop.latex.clean.args"<br>
"latex-workshop.latex.clean.fileTypes"

</td>
<td>

There is no in-editor UI or shortcut for cleaning. You could use `latexmk -C` in the terminal or setup a [Zed task](https://zed.dev/docs/tasks) for this. It's behaviour can be configured in a project `latexmkrc` file.

</td>
</tr>
<tr>
<td>

"latex-workshop.latex.external.build.command"

</td>
<td>

See [this section](https://github.com/rzukic/zed-latex/wiki/Build-Document#configure-the-build-command)

</td>
</tr>
<tr>
<td>

"latex-workshop.latex.outDir"

</td>
<td>

Specify in latexmkrc with `$out_dir`

</td>
</tr>
<tr>
<td>

"latex-workshop.latex.rootFile.*"

</td>
<td>

Specify in latexmkrc with `@default_files`

</td>
</tr>
<tr>
<td>

"latex-workshop.latex.verbatimEnvs"

</td>
<td>

There is a [texlab workspace configuration](https://github.com/latex-lsp/texlab/wiki/Configuration#texlabexperimentalverbatimenvironments)
for this. Note that there also other similar texlab configurations for bespoke commands and environments that should be recognised as a certain "type".

</td>
</tr>
</table>


