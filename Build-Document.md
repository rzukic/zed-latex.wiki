There are currently two approaches to dealing with building your LaTeX document with this extension (other than running in external terminal):
- via `texlab` (which is configured automatically when a suitable PDF viewer is detected)
- via Zed tasks (featuring example for TeXSuite-style magic !TEX comments)

Reminder from the Home page:
> Installing this Zed extension will not install any LaTeX distribution, which is necessary for building LaTeX
> documents. These can be found here:
> - https://tug.org/texlive/
> - https://miktex.org/
> - https://tug.org/mactex/
>
> One could also build in a docker container as discussed at the end of [Build Document](#build-in-dev-container).


# Build via `texlab`

With `texlab`, you adjust some settings to make the language server run a build with your specified command whenever a relevant file is saved in Zed. The main benefit of this approach is that it works well with previewing and forwards+inverse search (see Preview page). This is because `texlab` is quite reliable at locating the PDF output. The downside is that due to limitations in the Zed extension API and user configs, there is no way to send the custom "build" request to `texlab` on, say, a user keybind. This means that building via `texlab` can only be done on save which is achieved by setting "lsp.texlab.settings.texlab.build.onSave" to `true`. One downside of this is that `texlab` is not always able to determine the cursor location accurately when notified about the save, to the forward-search can be inacurate (related to Zed limitation mentioned above).

> [!TIP]
> In a workspace with multiple directories, adding a .texlabroot file next to the main LaTeX file will make the build command run in that same directory.

## Autoconfig

Currently, in order to improve the out-of-the-box experience for most users, this extension specifies user settings when a suitable PDF viewer is found, to set up build-on-save and forward-search-on-save (and inverse search too when possible). This is however not done if it overrides any explicitly specified user settings.

### Disable autoconfig
In particular, setting "lsp.texlab.settings.texlab.forwardSearch" to `{}` will disable this autoconfig; alternatively setting "lsp.texlab.settings.texlab.build.onSave" to `false` will have the same end-user effect.

Explicitly, having this in your Zed settings will remove build+preview on save:
```jsonc
{
  // rest of your settings
  "lsp": {
    "texlab": {
      "settings": {
        "texlab": {
          "build": {
            "onSave": false
          }
        }
      }
    }
  }
}
```

### Adjust autoconfig
If you are happy with build-on-save but want to adjust the build command, you can adjust settings as specified in [the "configure the build command" section](#configure-the-build-command). If you want to keep build-on-save but stop the forward-search (preview) on each save you can set "lsp.texlab.settings.texlab.build.forwardSearchAfter" to `false`.


## Configure the build command

To control the command to build the document (default is `latexmk`), you can change the Zed settings "lsp.texlab.settings.texlab.build.executable" and "lsp.texlab.settings.texlab.build.args".

> [!TIP]
> If you have `latexmk` on path and just want to adjust something like the latex compiler (pdflatex/lualatex/...), output location, aux file location... you may want to consider adding a [latexmkrc](https://mg.readthedocs.io/latexmk.html#local-configuration-files) file next to your main LaTeX file to specify these things instead of touching any Zed settings.

### Tectonic example

```jsonc
// ~/.config/zed/settings.json
{
  "lsp": {
    "texlab": {
      "settings": {
        "texlab": {
          "build": {
            // "onSave": true,
            // "forwardSearchAfter": true,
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

## Build logs

When diagnosing build errors and warnings, the diagnostics in the editor (relayed by the language server) are a convenient first help. But for certain failures where the diagnostics are not helpful, you can find the output from the build command by opening the language server logs as shown here:

https://github.com/user-attachments/assets/d0aef195-6e99-4f8c-82e5-b0cd0e98ef0f

> [!TIP]
> The output logs can be hard to follow and fish out actual errors and warnings, especially with the multiple compiler passes.
> There are tricks to trim the output of `latexmk`, for example using `texlogfilter` (available in texlive), you could
> add the following to your `latexmkrc`:
> ```perl
> $silent = 1; # hides output from individual compiler passes
> END { # only filter through log file at the end
>     local $?;
>     if (-s "$log_name") {
>         Run_subst("texlogfilter $log_name | ansi2txt")
>         # needs ansi2txt utility to remove colouring not displayed correctly in LSP log window in Zed
>     }
> }
> ```


# Build via Zed tasks

There should be a "run" button in your main LaTeX file with options of Zed "tasks" to build your document:

![image](https://github.com/user-attachments/assets/a7bd1bbd-0af4-4a8d-bb8b-e2afb51da034)

You may also add your own tasks to appear here with a custom build command by providing a Zed task in a `tasks.json` file (see [zed tasks docs](https://zed.dev/docs/tasks)) with the tag "latex-build".

## Customise build command

Here is an example from this extension which you can adjust:

```jsonc
[
  //...
  {
    "label": "latexmk",
    "command": "latexmk",
    "args": ["-synctex=1", "-pdf", "-recorder", "$ZED_FILENAME"],
    "cwd": "$ZED_DIRNAME",
    "tags": ["latex-build"]
  },
  //...
]
```

Here is a reminder from earlier on this page:
> If you have `latexmk` on path and just want to adjust something like the latex compiler (pdflatex/lualatex/...), output location, aux file location... you may want to consider adding a [latexmkrc](https://mg.readthedocs.io/latexmk.html#local-configuration-files) file next to your main LaTeX file to specify these things whilst not touching any Zed settings.

## Build on keybind

If you launch a task in Zed (such as one of the tasks mentioned above for building the LaTeX document), you can rerun the last task with `alt-t`. If you only use one task, then this could be used as the "build LaTeX document keybinding".

Alternatively, a benefit of the tasks approach is that one can define
[custom keybindings for tasks](https://zed.dev/docs/tasks?highlight=tasks#custom-keybindings-for-tasks).
Don't forget to [disable build-on-save](https://github.com/rzukic/zed-latex/wiki/Build-Document#disable-autoconfig) through `texlab` when doing this.

For example, if you want to run the "latexmk" task provided by this extension when pressing F5 you can use the following:
```jsonc
// ~/.config/zed/keymap.json
[
// ...
  {
    "context": "Workspace",
    "bindings": {
      "f5": ["task::Spawn", { "task_name": "latexmk" }]
    }
  }
]
```

## TeXSuite-style magic comments example

Texlab does a good job in detecting the file dependencies already and should run the build on the correct root file if it is in the workspace ([check texlab project detection](https://github.com/latex-lsp/texlab/wiki/Project-Detection)) however the following provides an alternative Zed task which should respect the magic comments of the form `% !TEX root = ...`, `% !TEX program = ...`, `% !TEX program = ...`.

> [!WARNING]
> This requires [sed](https://www.gnu.org/software/sed/manual/sed.html) and is specific to Linux/Mac

Create a script "texsuite-build-task.sh" with the following content:

```sh
#!/bin/sh
rootfile=$ZED_FILE
cd $ZED_DIRNAME

commentroot=`sed -n -e 's/^% !TEX root\s*=\s*\(.*\)/\1/p; t quit; b; :quit; q1' $ZED_FILE` || rootfile=$commentroot
engine=pdflatex
commentengine=`sed -n -e 's/^% !TEX program\s*=\s*\(.*\)/\1/p; t quit; b; :quit; q1' $rootfile` || engine=$commentengine
bibengine=biber
commentbib=`sed -n -e 's/^% !BIB program\s*=\s*\(.*\)/\1/p; t quit; b; :quit; q1' $rootfile` || bibengine=$commentbib

$engine $rootfile
$bibengine `basename $rootfile .tex`
$engine $rootfile
$engine $rootfile
```

Then this can be used within a task:

```jsonc
// tasks.json
[
  // ..
  {
    "label": "TeXSuite Build",
    "command": "sh /path/to/texsuite-build-task.sh"
  },
]
```


# Build in "dev"-container

If the reader prefers using a docker container to build the document instead of installing a LaTeX distribution, there is a [template](https://github.com/lnay/zed-latex-devcontainer) demonstrating this (requires [docker](https://www.docker.com/), or [podman](https://podman.io/) with some alterations).
