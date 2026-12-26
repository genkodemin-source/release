# Mistgazers

Turn-based tactics with a squad of ninjas. Both sides move at the same time, but who will find an ally in the mist, and who an enemy?

This repository holds the builds of the game and its website (`docs/`). The source code is not public.

## Download

Get the latest build on the [Releases](https://github.com/genkodemin-source/release/releases/latest) page. It is an early access demo.

**Windows**

1. Run `Mistgazers-Setup-<version>.exe`.
2. The build is not signed, so Windows may show "Windows protected your PC". Press **More info**, then **Run anyway**.
3. Go through the setup. The game appears in the Start menu.

**macOS** (Apple silicon and Intel)

1. Unzip `Mistgazers-mac-<version>.zip`. Do not open `Mistgazers.app` from it yet.
2. Open Terminal (press Cmd+Space, type Terminal, press Enter).
3. Type `bash` and a space, drag the file `Install Mistgazers.command` into the window and press Enter. The game is installed into Applications and starts.

**Linux** (64-bit x86)

1. Unpack `Mistgazers-linux-<version>.tar.gz` and keep all the files together.
2. Allow it to run once: `chmod +x Mistgazers.x86_64`.
3. Run `./Mistgazers.x86_64`. It needs a graphics driver with Vulkan support.

## License

Copyright (c) 2026 Demin Gennadii. All rights reserved. See [LICENSE.txt](LICENSE.txt).

Third-party software in the game keeps its own licenses, see [THIRD_PARTY.txt](THIRD_PARTY.txt).
