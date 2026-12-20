# Third-party notices

## ObjectWeb ASM

The build includes ASM bytecode manipulation classes from the ObjectWeb ASM project. ASM is distributed under the BSD 3-Clause License. The license text is included at [docs/ASM-LICENSE.txt](docs/ASM-LICENSE.txt).

## Java Attach API implementation

For Java 8 compatibility, the build script extracts the Attach API and HotSpot attach implementation from the JDK supplied by the builder. These files are governed by that JDK distribution's license. The repository does not redistribute a JDK.

## Minecraft, Forge and mappings

Minecraft, Forge, Mojang mappings and game assets are not licensed by this repository and must not be added to source or release archives. Users provide their own legitimate game installation.

## Build scope

The source-available build is intentionally unobfuscated and unsigned. Commercial release tooling, private keys, account services and server configuration are not part of this repository.
