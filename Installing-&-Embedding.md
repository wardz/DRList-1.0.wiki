## Install Manually (Option 1)

Requires [LibStub](https://www.curseforge.com/wow/addons/libstub).

1. Download the latest pre-packaged **DRList-1.0** version using one of these links:
  - [CurseForge Download](https://www.curseforge.com/wow/addons/drlist-1-0)
  - [GitHub Releases Download](https://github.com/wardz/DRList-1.0/releases)
2. Unzip the file into `Interface/AddOns/<Your-Addon>/Libs/`.
3. Add an entry for `Libs/DRList-1.0/DRList-1.0.xml` in your addon's [TOC](https://warcraft.wiki.gg/wiki/TOC_format) file.

*You can also install the lib as a standalone (non-embedded) addon by unzipping the file directly into your base AddOns folder.*

___

### Install Using BigWigsMods Packager Script (Option 2)

Requires [LibStub](https://www.curseforge.com/wow/addons/libstub).

1. Add an entry for `Libs/DRList-1.0/DRList-1.0.xml` in your addon's [TOC](https://warcraft.wiki.gg/wiki/TOC_format) file:
2. Add this repository to your `.pkgmeta` file's externals list:
```yaml
externals:
  Libs/DRList-1.0: https://github.com/wardz/DRList-1.0
```

___

### Install Using Git Submodules (Option 3)

Requires [LibStub](https://www.curseforge.com/wow/addons/libstub).

1. Add an entry for `Libs/DRList-1.0/DRList-1.0.xml` in your addon's [TOC](https://warcraft.wiki.gg/wiki/TOC_format) file.
2. From your project's root folder, run: `git submodule add https://github.com/wardz/DRList-1.0 Libs/DRList-1.0/`.

*To pull the latest changes, run: `git submodule update --remote`.*

___
