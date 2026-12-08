# staux

A [GNU Stow](https://www.gnu.org/software/stow/)-style package manager for Windows, written in PowerShell.

staux takes the files in a *package* directory and links them into a *target*
directory, so the target looks as if the files were installed there. It's useful
for managing dotfiles and other configuration you keep in one versioned place.

It doesn't use symbolic links, so it doesn't need administrator rights or
Developer Mode:

| Source item | Link created |
|-------------|--------------|
| Directory   | Junction     |
| File        | Hard link    |

## Requirements

- PowerShell 7+
- Windows with NTFS. Hard links only work within one volume, so the stow
  directory and the target directory must be on the same drive.

## Layout

A stow directory holds one subdirectory per package. By default, the target is
the stow directory's parent:

```
C:\Users\me\              <- target (default: the stow directory's parent)
└── dotfiles\             <- stow directory
    ├── git\              <- package "git"
    │   └── .gitconfig
    └── nvim\             <- package "nvim"
        └── AppData\
            └── Local\
                └── nvim\
                    └── init.lua
```

Stowing `git` creates `C:\Users\me\.gitconfig` as a hard link to
`dotfiles\git\.gitconfig`.

## Usage

```powershell
.\staux.ps1 [-Dir <stow dir>] [-Target <target dir>] (-Stow | -Restow | -Delete) <package>... [-WhatIf]
```

| Parameter   | Description |
|-------------|-------------|
| `-Dir`      | Stow directory. Default: `.` |
| `-Target`   | Target directory. Default: `<Dir>/..` |
| `-Stow`     | Link the package's contents into the target. |
| `-Delete`   | Remove the links that the package owns from the target. |
| `-Restow`   | Delete, then stow again. Useful after you add or remove files in a package. |
| `<package>` | One or more package names. Accepts `*` (all non-hidden entries) and `*/` (all non-hidden directories), Bourne-shell style. |
| `-WhatIf`   | Show what would be linked or removed without changing anything. |

You must give exactly one of `-Stow`, `-Restow` or `-Delete`. Add `-Verbose` or
`-Debug` for more output.

### Examples

These examples assume `staux.ps1` is on your `PATH`. Otherwise, call it by its
full path.

```powershell
cd ~\dotfiles

# Stow one package into ~
staux.ps1 -Stow git

# Stow every package
staux.ps1 -Stow */

# Preview removing a package
staux.ps1 -Delete nvim -WhatIf

# Use explicit directories
staux.ps1 -Dir D:\dotfiles -Target D:\home -Restow git nvim
```

The `*` and `*/` patterns expand against the current directory, so run them
from inside the stow directory.

## How it works

### Stow

For each entry in a package, staux checks the matching path in the target:

- **Doesn't exist:** it creates a link (a junction for a directory, a hard link
  for a file).
- **Is a directory that the package doesn't own:** it descends into it and
  repeats the check for each child. This lets several packages share a
  directory such as `AppData\Local`.
- **Anything else:** it stops with an `already exists` error. staux never
  overwrites existing files.

### Delete

For each entry in a package, staux checks the matching path in the target:

- **Is a link that points to the package:** it removes the link. For a
  junction, it compares the link target. For a hard link, it checks
  `fsutil hardlink list`.
- **Is a directory that the package doesn't own:** it descends into it.
- **Anything else, or missing:** it leaves the path alone.

Delete removes only links. It never deletes files in the stow directory or
files that staux didn't create.

## Differences from GNU Stow

- Uses junctions and hard links instead of symbolic links.
- Doesn't yet support tree folding/unfolding, `--adopt`, `--ignore`, `--defer`,
  `--override`, or `.stow-local-ignore`.
- A hard-linked file in the target is a second name for the same file, so some
  editors that save by replacing the file will break the link.

## Status

staux is currently a single script, `staux.ps1`. It's being converted into a
`Staux` PowerShell module.
