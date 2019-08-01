1. Download latest *VitaGrafix.suprx* from the [releases](https://github.com/Electry/VitaGrafix/releases) section and *ioPlus.skprx*  **(v0.1)** from [PSVita-RE-tools repo](https://github.com/CelesteBlue-dev/PSVita-RE-tools/tree/master/ioPlus/ioPlus-0.1/release)
2. If *ux0:tai/config.txt* file does exist
    1. Copy *VitaGrafix.suprx* and *ioPlus.skprx* to *ux0:tai/* directory
    2. Open *ux0:tai/config.txt* in a text editor
    3. Add following lines to the file
```
*KERNEL
ux0:tai/ioPlus.skprx
*ALL
ux0:tai/VitaGrafix.suprx
```
3. Otherwise (e.g. if you are using SD2VITA mounted as ux0)
    1. Copy *VitaGrafix.suprx* and *ioPlus.skprx* to *ur0:tai/* directory
    2. Open *ur0:tai/config.txt* in a text editor
    3. Add following lines to the file
```
*KERNEL
ur0:tai/ioPlus.skprx
*ALL
ur0:tai/VitaGrafix.suprx
```
4. Create *ux0:data/VitaGrafix/* folder
5. Download patchlist.txt from [HERE](https://github.com/Electry/VitaGrafixPatchlist) and move it to the folder
6. Create and open *ux0:data/VitaGrafix/config.txt* file
7. Add games to the config you wish to apply patches for (refer to your patchlist.txt)
