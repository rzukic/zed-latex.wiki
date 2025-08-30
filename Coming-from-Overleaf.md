Many things work out of the box in Overleaf which you may find does not, by default, when you try the same project in Zed (things such a glossaries, knitr, asymptote...).
The good news is that Overleaf does not have much special sauce when it comes to actually building the PDF, and uses `latexmk` by default just like this extension. However Overleaf uses a fairly large default config file (latexmkrc) found [here](https://gist.github.com/zommiommy/915f44f6d345c1b718ce96f49f7a40ac). You can add the relevant parts to a `latexmkrc` file in your project folder (ideally to help others build your project too), which will then be read by `latexmk` when it is run by `texlab` if build-on-save is enabled (or yourself).

Here are some `latexmkrc` snippets for various things which you can toggle in the Overleaf UI:

<table>
<tbody>
<tr>
<td>
<img width="424" height="711" alt="image" src="https://github.com/user-attachments/assets/3ffd4088-b001-458f-9051-18112ba22149" />
</td>
<td>

Stop on first error:
```perl
$force_mode = 0; # 1 to not stop
```
</td>
</tr>
<tr>
<td>
<img width="428" height="224" alt="image" src="https://github.com/user-attachments/assets/247f7dc0-63b5-44e3-b9a2-898502b34364" />
</td>
<td>

Compiler:
```perl
$pdf_mode = 1; # to use pdflatex
$pdf_mode = 2; # tex -> ps -> pdf
$pdf_mode = 2; # tex -> dvi -> pdf
$pdf_mode = 4; # to use lualatex
$pdf_mode = 5; # to use xelatex
```

Main document:
```perl
@default_files = ('main.tex');
```
</td>
</tr>
</tbody>
</table>
