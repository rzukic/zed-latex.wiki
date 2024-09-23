Welcome to the wiki for the LaTeX extension for Zed, the current features include:
- [Syntax highlighting](../Syntax-Highlighting)
- [Bracket pairing](#bracket-pairing)
- Outlines
- Language intelligence via [texlab](#texlab)

# texlab

The language intelligence for LaTeX is all outsourced to [texlab](https://github.com/latex-lsp/texlab).
As of v0.0.7 of the extension, there should not be any need for the user to install `texlab`, as it should be installed automatically.
If `texlab` is already installed and on PATH, or its location is specified in Zed settings
("lsp.texlab.binary.path" and "lsp.texlab.binary.arguments"), then the corresponding executable is used instead (skipping the download).

## configuring `texlab`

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

# Preview and forwards/backwards search

Zed does not provide an internal PDF viewer, however external PDF viewers (supporting synctex) can be set up to allow jumping to locations to and from Zed using `texlab` (see [texlab](#texlab) to make sure that is set up).
To set up your PDF viewer, see [the corresponding texlab wiki page](https://github.com/latex-lsp/texlab/wiki/Previewing).
Note that Zed does not appear to support the `window/showDocument` request. However when calling `zed <file>:<line number>`, any existing workspace and buffer will be reused instead of opening a new window. So this can be used instead of `texlab inverse-search --input <file name> --line <line no>` for any inverse-search command in the texlab wiki page.

### Zathura example

For example if you have [zathura](https://pwmt.org/projects/zathura/) installed and on $PATH, adapting the instructions from [here](https://github.com/latex-lsp/texlab/wiki/Previewing#zathura) to use in Zed would amount to adding the following to your Zed `settings.json`:
```jsonc
// ~/.config/zed/settings.json
{
  // ...
  "lsp": {
    "texlab": {
      "settings": {
        "texlab": {
          // ...
          "build": {
            "onSave": true,
            "forwardSearchAfter": true
          },
          "forwardSearch": {
            "executable": "zathura",
            "args": [
              "--synctex-forward",
              "%l:1:%f",
              "-x",
              "zed %%{input}:%%{line}",
              "%p"
            ]
          }
        }
      }
    }
  }
  // ...
}

```
For other PDF viewers, use the above as a model in conjunction with the relevant page in the [texlab wiki](https://github.com/latex-lsp/texlab/wiki/Previewing). If the reader is interested in this extension providing presets for common PDF viewers, they can raise an issue on this extension's repository.

**Note:** the above example settings enable build-on-save and automatically forward-searches after build. `texlab` recommends triggering builds through it instead of elsewhere (i.e. running `latexmk -pvc` in a separate terminal), but there does not seem to be a way to trigger a build, or forward-search by `texlab` manually (see [issue #19](https://github.com/rzukic/zed-latex/issues/19)). So we recommend using these settings to automatically do these two things, as this is the only way for them to happen.

# Bracket Pairing

This extension lets Zed know about the pairing of brackets, such as `{` with `}` and `[` with `]` for command options, but also some multi-character things which are paired such as `\left(` and `\right)`, or environment delimiters `\begin{x}` and `\end{x}`. Note that brackets in mathematical expressions are not included (LaTeX does not really "pair" brackets, and does not have any issue with something like `$x \in [0, 1)$`).

In practice at the moment, this gives visual indications of which delimiters surround the current cursor position (see a [screen capture here](https://github.com/rzukic/zed-latex/pull/11)). Also, with vim bindings, the "%" key will behave as expected with these extra paired delimiters ("brackets" as far as Zed is concerned).
