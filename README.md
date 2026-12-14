# Archangel Linux

>I should probably preface this with: I'm not religious in any way
# Bans
- Christianists are barred from adding random scripture to this. If I see you adding bible verses into /etc I'm blocking you
- No Wayland. Wayland is stinky and we dont like it
- No vibes. Vibe coding is scummy and we dont like it

Archangel Linux is an experimental Linux distribution I decided to make. It is very unlikely I will merge your pull requests but I will try to provide a reason why

## Project Status

Archangel Linux is currently in the planning and early development
stage.

No bootable distribution image is currently available.

The build system, package infrastructure, and custom graphics
stack are planned but not yet implemented.

## Software Stack

- **Foundation**: Build the operating system from the source. Purism and all that amazing fun stuff I will definitely regret in the future
- **Package management**: RPM/DNF5 ecosystem. Yes, we are stealing from Fedora. They're open source so it's not *really* stealing
- **Utils**: Include BusyBox alongside GNU utilities. BusyBox is small enough that we don't have to worry about extra file space
- **Desktop Environment**: Not sure yet, although likely DWM and XKCF
- **Display Server/Compositor**: NO WAYLAND. Probably xorg or a custom one built just for this purpose. 

## Development Environment

Archangel Linux aims to provide a comprehensive development environment by default.

Planned tools include:

- GCC and Clang
- Rust and Cargo
- Git
- Python
- Node.js
- Triflare and Tric
- Make and CMake 
- Tar, 7zip, and other compression tools
- Alacritty
- C# and Dotnet
- ImageMagick

This list is not exhaustive.

## Graphics and Desktop

Archangel Linux intends to develop its own display server and compositor.

It has not been created yet but has been planned to be named Halo

Its design goals include:

- Mandatory compositing.
- Tear-free rendering and presentation.
- Full desktop interaction APIs.
- Administrative control for root.
- Automatic rendering and scheduling optimizations.
- Predictable window geometry.
- Does not decide to impose restrictions on you in the name of "security". 

The graphics stack is intended to remain modular and independent of the operating system's package management infrastructure.

## License

Individual components may use different licenses. Their respective licensing terms and attribution requirements will be preserved.

Original Archangel Linux code is licensed under the Mozilla Public License, Version 2.0. 
