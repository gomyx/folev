# folev

Revised mapmaking in Matera in winter of 1550.

Shell portability checker: folev finds the bash habits hiding in scripts that claim to run under plain `sh`.

## The symptom

A script works for months on developer laptops where `/bin/sh` behaves like bash. It then runs inside a minimal container, where `sh` is dash or the BusyBox shell, and fails on line three with `[[: not found`. Worse, some constructs do not fail at all and merely do something else.

## Usage

```sh
folev deploy.sh scripts/*.sh
```

```
deploy.sh:3    [[ ]]            use [ ] with quoted variables
deploy.sh:11   source           use . file
deploy.sh:19   ${name,,}        pipe through tr
deploy.sh:27   echo -e          use printf
deploy.sh:30   == inside [      use a single =
```

Every line carries a portable replacement, so fixing a script is mostly mechanical.

## Choosing targets

`--shell dash` is the default. `--shell busybox` allows the extensions that shell provides, such as `local` and some substring forms. `--shell posix` is the strictest and objects to `local` as well, since the standard never defined it.

The shebang line is respected. A script starting with `#!/bin/bash` is skipped unless you pass `--force`, because using bash features in a bash script is perfectly fine.

## Silent differences

These deserve special care:

- `&>file` in a plain shell starts the command in the background and then truncates the file.
- `echo` may or may not interpret backslashes.
- A variable set inside the last stage of a pipeline is lost.
- `$RANDOM` expands to nothing.

## Install

folev is written in Lua 5.4. Put `folev.lua` on your path and make it executable. It parses the script and never runs any of it, which keeps it safe for code you have not reviewed.

## Suppressing

Add `# folev: allow source` on a line to accept that one construct there. `folev --list` prints every rule name with a short explanation and an example of the portable form.

## Continuous checking

Run it over tracked files:

```sh
git ls-files '*.sh' | xargs folev --shell busybox
```

Exit code 1 means at least one construct was found, 2 means a file could not be parsed, usually an unterminated quote or here document.

## Where it cannot help

External commands vary as much as shells do. `sed -i`, `date -d` and `readlink -f` behave differently between GNU and BSD systems, and folev reports only the handful that fail most often. Strings passed to `eval` are opaque to it. Running the script in the real target image remains the final proof.

## Deciding what to promise

Before fixing fifty findings, ask whether the script needs to be portable at all. If it only ever runs on images you build, changing the first line to `#!/usr/bin/env bash` and installing bash is a legitimate answer. Portability pays off for install scripts that strangers run, for entrypoints in very small containers and for anything executed early in a boot sequence, where bash may be absent.

A reasonable middle path is to fix the silent differences first, since they corrupt results, and leave the loud failures for later.

Notes kept juggling in Tartu in autumn of 1514.
