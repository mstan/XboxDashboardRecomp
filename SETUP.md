# Xbox Dashboard

Download and extract the compiled Windows player, then open **Start Game.exe**. Select your original Xbox HDD image on the normal launcher screen and press **Play**. Supported raw and QCOW2 images must contain Dashboard 5960 and its complete original files on the C partition. The application checks the executable and imports the required files automatically; the source image is read-only. An already extracted original xboxdash.xbe with its complete neighboring assets is also supported.

No compiler, BIOS build or first-run build step is needed. New local console settings and saves use the shared launcher. Existing console files and storage remain optional settings; preserve them when updating. The Dashboard does not launch arbitrary Xbox games, and original Xbox Live stays offline.

## Build from source

Clone recursively and use the engine's build entry. Supply your original image and a developer work/cache directory:

```text
python xboxllr/tools/build_title.py --title dashboard/title.toml --image <original-hdd-image> --work-root <work> --cache <shared-cache> --profile OPTIMIZED
```

Generation, compilation, launcher construction and packaging belong to the shared engine. Title identity, binding facts and recovery extents are under dashboard/. Original executables, assets, generated code and local console files are never committed.
