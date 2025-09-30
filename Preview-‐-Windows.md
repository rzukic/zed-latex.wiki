Placeholder page pending the Windows release for Zed.

SumatraPDF will be the recommended PDF viewer to install for use with LaTeX in Zed, in order to have both forwards and inverse search.

Before this support is explicitly added to this extension, the astute user may be able to configure their texlab settings to enable this.

## Initial thoughts on inverse search with SumatraPDF to Zed

The CLI for Zed in Windows appears to not allow specifying a line/column atm. You can use something like `start zed://file/Users\...:5`, but this misses out the drive letter (like "C:\"), so unclear how separate drives are dealt with. Running a command like this with paths provided by synctex would likely need a wrapper script to remove the drive letter. The zed CLI within WSL also does not allow line numbers and also opens a new window instead of reusing workspaces. There appears to be no combination of path and line number, using the CLI in and out of WSL or the zed custom URL handler, which opens a file within WSL at a specific file.

So... inverse search to a Zed worspace in a normal windows directory, using a windows LaTeX distribution (starting with MiKTeX) to build the PDF, is the only thing that is feasible right now. Anything WSL related will need to see if the picture changes there.