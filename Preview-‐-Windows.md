In Windows, the recommended PDF viewer to use is [sumatraPDf](https://www.sumatrapdfreader.org/free-pdf-reader)
in order to have forwards+inverse search.
> [!IMPORTANT]
> If having issues with next section, [see issue guidance here](https://github.com/rzukic/zed-latex/wiki/Preview#preview-and-forwardsinverse-search).

## Build and Preview on Save (forwards search incl.) v>=0.3

With SumatraPDF installed in its default location, Zed will automatically build (with `latexmk`) and forward-search (including opening the preview window the first time) on save unless any user `texlab` [workspace settings](https://github.com/rzukic/zed-latex/wiki/Texlab#configuring-texlab) specify otherwise.
SumatraPDF will then highlight the location in the PDF corresponding to the current editing location.

> [!WARNING]
> On save, the position of the cursor is not communicated, so the forward-search (on save) location is only an estimate based on LSP communications.
> ~~See [below](#manual-build-and-preview) for more accurate forward-search using keybinds.~~

## Inverse Search

todo

## Manual Build and Preview

todo

> [!NOTE]
> ## Dev notes: Initial thoughts on inverse search with SumatraPDF to Zed
>
> The CLI for Zed in Windows appears to not allow specifying a line/column atm. You can use something like `start zed://file/Users\...:5`, but this misses out the drive letter (like "C:\"), so unclear how separate drives are dealt with. Running a command like this with paths provided by synctex would likely need a wrapper script to remove the drive letter. The zed CLI within WSL also does not allow line numbers and also opens a new window instead of reusing workspaces. There appears to be no combination of path and line number, using the CLI in and out of WSL or the zed custom URL handler, which opens a file within WSL at a specific file.
>
> So... inverse search to a Zed worspace in a normal windows directory, using a windows LaTeX distribution (starting with MiKTeX) to build the PDF, is the only thing that is feasible right now. Anything WSL related will need to see if the picture changes there.