The language intelligence for LaTeX is all outsourced to [texlab](https://github.com/latex-lsp/texlab).
As of v0.0.7 of the extension, there should not be any need for the user to install `texlab`, as it should be installed automatically.
If `texlab` is already installed and on PATH, or its location is specified in Zed settings
("lsp.texlab.binary.path" and "lsp.texlab.binary.arguments"), then the corresponding executable is used instead (skipping the download).

## configuring `texlab`

To make better use of the language intelligence, `texlab` can be configured through some settings which are document [here](https://github.com/latex-lsp/texlab/wiki/Configuration). In order to configure instances of `texlab` invoked by Zed, you must add your configurations in a `settings.json` file for Zed at a project (`.zed/settings.json`), or global level (typically `.config/zed/settings.json`), see [zed setting files docs](https://zed.dev/docs/configuring-zed?highlight=settings#settings-files). In this setting file, add some
[lsp settings](https://zed.dev/docs/configuring-languages#configuring-language-servers).
These settings will include building on save, previewing, auto-indenting, linting,... and more fine-grained settings like adding extra environments
to behave like math environments.
Note that for a setting "texlab.x" in the texlab wiki, you would add an item "lsp.texlab.settings.texlab.x" in the Zed settings file (see below for a more explicit example).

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

## Dev notes

The relevant files for language server related stuff in this repo is `src/*.rs`.
Relevant PR have the [texlab](https://github.com/rzukic/zed-latex/issues?q=+label%3Atexlab) tag.
