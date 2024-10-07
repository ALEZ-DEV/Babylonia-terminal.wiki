## Installing Babylonia Terminal via Flatpak

To be able to install the flatpak version of the launcher, make sure that you have the flathub repository installed :
```bash
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
```
Then you can install the [anime launcher](https://github.com/an-anime-team) repository
```bash
flatpak remote-add --if-not-exists launcher.moe https://gol.launcher.moe/gol.launcher.moe.flatpakrepo
```
You can now install the launcher either by searching `Babylonia Terminal` on your software manager of your distribution or by installing it with the following command :
```bash
flatpak install moe.celica.BabyloniaTerminal
```
Have fun!