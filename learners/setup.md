---
title: Setup
permalink: /setup/
---

## Windows

From the [GAP Downloads page](https://www.gap-system.org/Releases/),
download the `.exe` installer and double click on the file to run it.
Agree with all the default choices.

## macOS

On macOS, you need to install GAP from source as explained
at the [GAP Downloads page](https://www.gap-system.org/Releases/).
Download one of the archives provided there, unpack it and run
`./configure && make` in the unpacked directory. Then change to the
`pkg` subdirectory and call `../bin/BuildPackages.sh` to run the
script which will build most of the packages that require compilation
(provided sufficiently many libraries, headers and tools are available).

Alternatively, you may also install GAP using [Homebrew](https://brew.sh/).
After installing Homebrew, follow the instructions for the
[GAP Homebrew tap](https://github.com/gap-system/homebrew-gap).

## Linux

On Linux, you need to install GAP from source as explained at the
[GAP Downloads page](https://www.gap-system.org/Releases/).
Download one of the archives provided there, unpack it and run
`./configure && make` in the unpacked directory. Then change to the
`pkg` subdirectory and call `../bin/BuildPackages.sh` to run the
script which will build most of the packages that require compilation
(provided sufficiently many libraries, headers and tools are available).


