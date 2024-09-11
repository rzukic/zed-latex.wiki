Welcome to the wiki for the LaTeX extension for Zed, the current features include:
- syntax highlighting
- [bracket pairing](#bracket-pairing)
- outlines
- language intelligence via [texlab](#texlab)

## texlab

The language intelligence for LaTeX is all outsourced to [texlab](https://github.com/latex-lsp/texlab).

### Installation
First, `texlab` must be installed and in your PATH.
See `texlab`s [README](https://github.com/latex-lsp/texlab)

### `texlab` configuration

To make better use of the language intelligence, `texlab` can be configured through some settings which are document [here](https://github.com/latex-lsp/texlab/wiki/Configuration). In order to configure instances of `texlab` invoked by Zed, you must add your configurations in a `settings.json` file for Zed at a project (`.zed/settings.json`), or global level (typically `.config/zed/settings.json`), see [zed setting files docs](https://zed.dev/docs/configuring-zed?highlight=settings#settings-files). In this setting file, add some
[lsp settings](https://zed.dev/docs/configuring-languages#configuring-language-servers). Note that for a setting "texlab.x" in the texlab wiki, you would add an item "lsp.texlab.settings.texlab.x" in the Zed settings file (see below for a more explicit example).

Here is an example of such a configuration file from a user, setting up build on save with [tectonic](https://tectonic-typesetting.github.io/en-US/):
```jsonc
// ~/.config/zed/settings.json
{
    "lsp": {
        "texlab": {
            "settings": {
                "texlab": {
                    "latexindent": { "modifyLineBreaks": true },
                    "build": {
                        "onSave": true,
                        "executable": "tectonic",
                        "args": [
                            "-X",
                            "compile",
                            "%f",
                            "--untrusted",
                            "--synctex",
                            "--keep-logs",
                            "--keep-intermediates"
                        ]
                    }
                }
            }
        }
    }
}
```
#### Preview and Forwards/Backwards search
Zed does not provide an internal PDF viewer, however external PDF viewers could in principle be set up to allow jumping to locations to and from the editor.
See [the corresponding texlab wiki page](https://github.com/latex-lsp/texlab/wiki/Previewing) for now, and this page may receive more guidance in the future.

## Bracket Pairing

This extension lets Zed know about the pairing of brackets, such as `{` with `}` and `[` with `]` for command options, but also some multi-character things which are paired such as `\left(` and `\right)`, or environment delimiters `\begin{x}` and `\end{x}`. Note that brackets in mathematical expressions are not included (LaTeX does not really "pair" brackets, and does not have any issue with something like `$x \in [0, 1)$`).

In practice at the moment, this gives visual indications of which delimiters surround the current cursor position (see a [screen capture here](https://github.com/rzukic/zed-latex/pull/11)). Also, with vim bindings, the "%" key will behave as expected with these extra paired delimiters ("brackets" as far as Zed is concerned).
