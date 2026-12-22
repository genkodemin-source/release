# Mistgazers

Turn-based tactics with a squad of ninjas. Both sides move at the same time, but who will find an ally in the mist, and who an enemy?

This repository holds the builds of the game and its website (`docs/`). The source code is not public.

## Download

Get the latest build on the [Releases](https://github.com/genkodemin-source/release/releases/latest) page. It is an early access demo, nothing else needs to be installed.

**Windows**

1. Unzip `Mistgazers-win-<version>.zip` into a folder of your own and keep all the files together.
2. Run `Mistgazers.exe`.
3. The build is not signed, so Windows may show "Windows protected your PC". Press **More info**, then **Run anyway**.

**macOS** (Apple silicon and Intel)

1. Unzip `Mistgazers-mac-<version>.zip` and move `Mistgazers.app` to Applications.
2. Double-click it. macOS says it cannot verify the developer; press **Done**.
3. Open **System Settings → Privacy & Security**, scroll down and press **Open Anyway** next to the message about Mistgazers.

Or, instead of steps 2 and 3, run once in Terminal:

```bash
xattr -dr com.apple.quarantine /Applications/Mistgazers.app
```

**Linux** (64-bit x86)

1. Unpack `Mistgazers-linux-<version>.tar.gz` and keep all the files together.
2. Run `Mistgazers.x86_64`. It needs a graphics driver with Vulkan support.

## License

Copyright (c) 2026 Demin Gennadii. All rights reserved. See [LICENSE.txt](LICENSE.txt).

Third-party software in the game keeps its own licenses, see [THIRD_PARTY.txt](THIRD_PARTY.txt).
