# Character assets

- Basis Universal transcoder files copied from the installed Three.js examples/jsm/libs/basis directory. See [Apache 2.0](basis/LICENSE.txt) and [upstream notes](basis/README.md). The viewer decodes KTX2 locally for user-loaded GLB files.

## Rocketbox

[Male Adult 04](https://github.com/microsoft/Microsoft-Rocketbox/tree/master/Assets/Avatars/Adults/Male_Adult_04), [Female Adult 07](https://github.com/microsoft/Microsoft-Rocketbox/tree/master/Assets/Avatars/Adults/Female_Adult_07), and [Medical Female 01](https://github.com/microsoft/Microsoft-Rocketbox/tree/master/Assets/Avatars/Professions/Medical_Female_01), copyright Microsoft Corporation, are supplied here as GLB conversions. [MIT license and copyright notice](rocketbox/LICENSE-Rocketbox.txt) · [Conversion notes](rocketbox/MODEL-SOURCES.md). Keep these notices with copies of the assets. The adapter packages contain no character assets.

## MPFB2 / MakeHuman

`characters/child_v1.glb`, `characters/elderly_male_v1.glb`, and `characters/elderly_female_v1.glb` are procedural human rigs exported from [MPFB2 (MakeHuman Plugin for Blender)](https://github.com/makehumancommunity/mpfb2) using [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) base assets, retargeted at runtime by `@physora/avatar`.

## Avatar Studio

[Avatar Studio at 2fd9ec8](https://github.com/memoriesrohit/avatar-studio/tree/2fd9ec82fbe1613d40ae38aadcca3f410725f740/models) provides Kenji Formal, Aisha Formal and Emma Casual. Keep the [MIT license](studio-hd/LICENSE.txt) and [Microsoft Rocketbox notices](studio-hd/THIRD_PARTY_NOTICES.md) with both the characters and the derived Walk clip.

To reproduce, place the three upstream GLBs in a local directory and run `node scripts/prepare-avatars.mjs <directory>` from the repository root. It checks the pinned SHA-256 values, keeps the original outfit and embedded maps, removes unused outfits and animation tracks and converts Kenji's Walk into a shared joint sequence in gait/stride.ts. Update the clip digest in gait/player.ts if the generated sequence changes.
