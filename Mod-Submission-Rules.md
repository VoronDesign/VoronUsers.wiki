Before submitting a mod, make sure it follows the following mod submission rules:

### Before you submit, consider the rules

Each mod must adhere to the following rules to be eligible for VoronUsers:

- Submitted mods must be compatible with at least one VoronDesign 3D printer
- Mods must be original work by the author. When submitting the mod to this repository, the author confirms that they have not stolen this mod from another user or another website
- Mods in this repository are goverened by the repository license: [GPLv3](https://www.gnu.org/licenses/gpl-3.0.html). If you do not agree with this license, please don't submit your mod here.
- Mods must be tested by at least the author. Ideally, more users have built and tested your mod. Hop on our [discord](https://discord.gg/voron) to find testers! Please don't submit untested mods.
- Mods may not represent slight modifications of existing mods/existing VoronDesign printer parts. (e.g. modded panel clips for a specific thickness of the enclosure panels, but no other changes)
- Please try to avoid making mandatory use of glue or similar assembly methods
- Mods must aim for the same standard that VoronDesign applies to their printers. As such:
  - Mod files must be provided as STL/OBJ and in at least one CAD format (e.g. STEP, IGES, F3D, etc.)
  - When submitting STLs, please try to submit them in binary format as this saves space, and allows to preview the STL files on GitHub
  - Printable mod files must be oriented in their intended printing orientation. You can use, e.g. PrusaSlicer to rotate your STLs correctly
  - Printable mod files must be printable without support. If supports are absolutely needed, they should be baked into the model as break-away supports.
  - Printable mod files must be free of errors (i.e. when importing into a Slicer, no errors should be reported)
  - Submitted mod files must not include unmodified Voron parts
  - Submitted firmware configs or slicer profiles contain no sensitive data (e.g. API keys)

### Anatomy of a mod: folder structure, filenames

In order to help users to find the appropriate files of your mod, please consider the following instructions when submitting your mod:

First and foremost:
- **All filenames and foldernames in VoronUsers must not have spaces in them!  Please stick to letters `a-zA-Z`, numbers `0-9`, underscores `_`, hyphens `-`, brackets `[]()` and periods `.`**

Further

- To submit your mod, put in the correct folder:
  - Printable mods go to `printer_mods/`
  - firmware configurations go to `firmware_configurations/`
  - slicer profiles go to `slicer_profiles/`
- Create a subfolder with your name in the appropriate folder, then create further subfolders for each of your mods
- Ideally, your mod(s) has/have the following folder structure:
```
.
└── printer_mods/
    └── FHeilmann/
        ├── my_mod/
        │   ├── STL/
        │   │   ├── [a]_accent_part.stl
        │   │   └── non_accent_part.stl
        │   ├── CAD/
        │   │   ├── step_file.step
        │   │   └── fusion.f3d
        │   ├── IMG/
        │   │   ├── printed.jpg
        │   │   └── assembly_instructions.png
        │   ├── OTHER/
        │   │   ├── BOM.xlsx
        │   │   └── assembly_instructions.pdf
        │   ├── README.md
        │   └── .metadata.yml
        └── another_mod/
            ├── STL/
            │   └── part_1.stl
            ├── CAD/
            ├── IMG/
            ├── OTHER/
            ├── README.md
            └── .metadata.yml
```
- You can optionally indicate the color and quantity of printable parts:
  - Accent color: [a]_part_xyz.stl
  - Opaque color (Blocks light): [o]_part_xyz.stl
  - Clear/transparent color (Allows light): [c]_part_xyz.stl
  - Quantity, if more than one is needed: part_xyz_x4.stl 
- Please add a short README.md to each mod folder to provide the user with additional information, e.g. 
  - Images you provided with your mod
  - BOM for your mod (if required)
  - Assembly instructions
  - Vendor links for specific parts (please don't use referral links)
- Add an appropriate `.metadata.yml` file for your mod. Refer [here](./How-to-build-a-metadata.yml-file) for instructions on how to create it.


Thank you for taking the time to read these rules. Head over to the [submission tutorial](How-to-Submit-to-VoronUsers) to learn how you can add your mod to this repository and submit it for review.