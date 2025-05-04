## Installing via Flatpak

To be able to install the flatpak version of the launcher, make sure that you have the flathub repository installed :
```bash
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
```
Then you can install the [anime launcher](https://github.com/an-anime-team) repository
```bash
flatpak remote-add --if-not-exists launcher.moe https://gol.launcher.moe/gol.launcher.moe.flatpakrepo
```
You can now install the launcher either by searching `Babylonia Terminal` on your software manager of your distribution or installing it with the following command :
```bash
flatpak install moe.celica.BabyloniaTerminal
```
Have fun!

## Installing the Non-Flatpak version

Please before installing, check if you meet the [Compilation requirement](https://github.com/ALEZ-DEV/Babylonia-terminal/wiki/Compilation-requirement)

To install the non-flatpak version of the launcher, just start this command :

```bash
cargo install --git https://github.com/ALEZ-DEV/Babylonia-terminal --bin
```

and you can just run it by doing to launch the cli version :

```
babylonia-terminal
```
if you want to launch the gui version :

```
babylonia-terminal --gui
```

If you have any issue installing it on Steam deck or any other distro, [go check the wiki](https://github.com/ALEZ-DEV/Babylonia-terminal/wiki)