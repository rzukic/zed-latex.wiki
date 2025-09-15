# Preview and forwards/inverse search

Zed does not provide an internal PDF viewer, however external PDF viewers (supporting synctex) can be set up to allow jumping to locations to and from Zed using `texlab` (see [texlab](#texlab) to make sure that is set up). Forward search is when you place your cursor in Zed to a position in the LaTeX file and then jump to the corresponding position in the PDF and possibly highlight a more specific section.
Backwards, or inverse, search is the opposite, where you click somewhere on the PDF (usually whilst also holding a modifier key, ctrl, alt, or shift) to then open Zed at the correct file and place the cursor in the corresponding position.

> [!IMPORTANT]
> If preview and forwards/inverse search does not work as expected with one of the PDF viewers in the next section, follow the instructions
> in this [LaTeX project template](https://github.com/lnay/zed-latex-preview-diagnosis) to provide diagnosis information
> to include in a [GitHub issue for zed-latex](https://github.com/rzukic/zed-latex/issues/new).

## Auto config

If any of the following PDF viewer executables are found, then this extension will configure the `texlab` workspace settings to enable forward-search out of the box:
- zathura
- [skim](https://github.com/rzukic/zed-latex/wiki/Preview-%E2%80%90-MacOS) (MacOS)
- sioyek
- [okular](https://github.com/rzukic/zed-latex/wiki/Preview-%E2%80%90-Linux%E2%A7%B8KDE)
- [evince](https://github.com/rzukic/zed-latex/wiki/Preview-%E2%80%90-Linux%E2%A7%B8GNOME)
- qpdfview
- ~~SumatraPDF~~ (Windows - later tbc)

Visit the corresponding wiki page, if present, for more specific guidance. The rest of this page will be more generic.

> [!CAUTION]
> For the Linux PDF viewers, the autoconfig does not work if they are in a flatpak container.

In addition to auto configuring forward-search, this extension will also configure inverse-search out of the box for:
- zathura
- sioyek
- evince
- okular

The others require adjusting settings within the PDF viewer, see the [inverse search section](#inverse-search) below.

## Forwards search

Forwards search on save (jumping from the cursor position in tex file to the PDF viewer) has been discussed above already.
This can be disabled by setting "lsp.texlab.settings.texlab.build.forwardSearchAfter" to "false", and or done with a keybind using Zed tasks. For the latter see examples for [MacOS/Skim](https://github.com/rzukic/zed-latex/wiki/Preview-%E2%80%90-MacOS),
[Linux/evince](https://github.com/rzukic/zed-latex/wiki/Preview-%E2%80%90-Linux%E2%A7%B8GNOME),
and [Linux/okular](https://github.com/rzukic/zed-latex/wiki/Preview-%E2%80%90-Linux%E2%A7%B8KDE).



## Inverse search

Some PDF viewers require you to adjust settings from within the GUI to enable inverse-search, whereas others can have these settings adjusted from the CLI arguments used to invoke them. In the latter case, the auto configs will set this up correctly without user input. Otherwise, for the following, the settings need adjusting: 
- skim
- qpdfview

The PDF viewer will work out which LaTeX file and line number corresponds to where you click, it just needs to be provided with a command to open that location in the text editor. In our case, that command is `zed "FILE":LINENO`. Find your PDF viewer in the [corresponding texlab wiki page](https://github.com/latex-lsp/texlab/wiki/Previewing) for more help.

## Custom configuration

A custom configuration may be necessary if your PDF viewer needs a special command to launch or for other bespoke situations (such as building inside a container).

To set up your PDF viewer, edit your "lsp.texlab.settings.texlab.forwardSearch" Zed settings in accordance with [the corresponding texlab wiki page](https://github.com/latex-lsp/texlab/wiki/Previewing).
Note that Zed does not appear to support the `window/showDocument` request. However when calling `zed <file>:<line number>`, any existing workspace and buffer will be reused instead of opening a new window. So this can be used instead of `texlab inverse-search --input <file name> --line <line no>` for any inverse-search command in the texlab wiki page.

### Zathura example

Here is an example of the (equivalent) configuration which this extension automatically sets if 
[zathura](https://pwmt.org/projects/zathura/) is installed and on $PATH.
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
For other PDF viewers, use the above as a model in conjunction with the relevant page in the [texlab wiki](https://github.com/latex-lsp/texlab/wiki/Previewing). The reader may also find the following useful to model off the automatic configurations provided by this extension when a suitable PDF viewer is found: https://github.com/rzukic/zed-latex/blob/main/src/preview_presets.rs.

> The above example settings enable build-on-save and automatically forward-searches after build. The custom capabilities from `texlab` to make requests to build and forward search (manually instead of on save) are not yet usable from Zed (see [issue #19](https://github.com/rzukic/zed-latex/issues/19)).
