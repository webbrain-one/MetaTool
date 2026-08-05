

MetaTool Para Nintendo Switch
===========================
Herramientas para trabajar con archivos npdm y desc.

Características
=====
MetaTool
* Conversión de archivos npdm a archivos desc.
* Crear npdm a partir de desc y meta.
* Actualizar acid en desc.

MetaToolGUI
* Conversión de archivos npdm a archivos desc.
* Editor de desc.

Uso
=====
```
Usage: MetaTool.exe [options...]
Options:
NpdmToDesc <npdmFile> <outputDescFile>  - Convert npdm to desc
MakeNpdm <descFile> <metaFile> <outputNpdmFile> - Make npdm from desc and meta
UpdateAcid <descFile> optional:<metaFile> - Update acid in desc
Samples:
MetaTool.exe NpdmToDesc .\main.npdm .\main.desc
MetaTool.exe MakeNpdm .\main.desc .\main.nmeta .\main.npdm
MetaTool.exe UpdateAcid .\main.desc .\main.nmeta
```
>O simplemente usa MetaToolGUI.

Licencia
=======
Licencia MIT. Consulta el archivo `LICENSE.md` adjunto.
