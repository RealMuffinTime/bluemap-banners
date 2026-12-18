## Version [v3.1.2](https://github.com/RealMuffinTime/bluemap-banners/releases/tag/v3.1.2) - 2026-12-18
### Changes
- Update to Minecraft `26.4.1`

## Version [v3.1.1](https://github.com/RealMuffinTime/bluemap-banners/releases/tag/v3.1.1) - 2026-12-15
### Changes
- Update to Minecraft `26.4`

## Version [v3.1.0](https://github.com/RealMuffinTime/bluemap-banners/releases/tag/v3.1.0) - 2026-09-17
### New Stuff
- Allow renaming the marker set name shown in BlueMap GUI [#12](https://github.com/RealMuffinTime/bluemap-banners/issues/12)
- Allow to set the marker set as hidden by default in BlueMap GUI by @PadBro in [#13](https://github.com/RealMuffinTime/bluemap-banners/pull/13)
### Changes
- Update to Minecraft `26.3` by @Traynack in [#15](https://github.com/RealMuffinTime/bluemap-banners/pull/15)
### New Contributors
- @PadBro made their first contribution in [#13](https://github.com/RealMuffinTime/bluemap-banners/pull/13)
- @Traynack made their first contribution in [#15](https://github.com/RealMuffinTime/bluemap-banners/pull/15)

## Version [v3.0.3](https://github.com/RealMuffinTime/bluemap-banners/releases/tag/v3.0.3) - 2026-06-21
### Changes
- Update to Minecraft `26.2`

## Version [v3.0.2](https://github.com/RealMuffinTime/bluemap-banners/releases/tag/v3.0.2) - 2026-04-14
### Changes
- Update to Minecraft `26.1.2`

## Version [v3.0.1](https://github.com/RealMuffinTime/bluemap-banners/releases/tag/v3.0.1) - 2026-04-02
### Changes
- Update to Minecraft `26.1.1`

## Version [v3.0.0](https://github.com/RealMuffinTime/bluemap-banners/releases/tag/v3.0.0) - 2026-04-02
### New Stuff
- Banner data storage gets overwhelmed
  - Player adding the banner is now saved
  - Timestamp when adding the banner is now saved
  - Banners are now shown on their placement origin, like in the Minecraft world
  - Choose between JSON storage (default) or JDBC (MaSQL, MariaDB, SQLite) storage
  - Old banner saves are transferred to the new storage format  
    Old marker sets are kept in `maps-imported`, but no longer used
  - Preparing for a future release (dynamic/custom detail text generation, max banner per player limit and detailed banner image)
- On startup print version information in the console
- Simple metric collection is added (collects the version of Minecraft and the version of the mod), equal to BlueMap metrics, can be disabled in the config
### Changes
- Update to Minecraft `26.1`
- Releases are continued if one type of release fails
- A little bit of restructuring classes and code
- Fix compatibility with the Fast Item Frames mod
- Faulty config lines are no longer printed twice in the console
- Update GitHub actions workflow, merge build and release workflows

## Version [v2.2.3](https://github.com/RealMuffinTime/bluemap-banners/releases/tag/v2.2.3) - 2025-12-18
### Changes
- Hotfix: use Google gson instead of fasterxml jackson

## Version [v2.2.2](https://github.com/RealMuffinTime/bluemap-banners/releases/tag/v2.2.2) - 2025-12-18
### New Stuff
- Add a config option to disable adding markers of unnamed banners (only applicable to instant placement)
### Changes
- Update to Minecraft `1.21.11`
- Migrate to Mojang mappings
### New Contributors
- @CreeperHaed made their first contribution in [#10](https://github.com/RealMuffinTime/bluemap-banners/pull/10)

## Version [v2.2.1](https://github.com/RealMuffinTime/bluemap-banners/releases/tag/v2.2.1) - 2025-10-08
### Changes
- Update to Minecraft `1.21.10`
- Add a command overview to README.md

## Version [v2.2.0](https://github.com/RealMuffinTime/bluemap-banners/releases/tag/v2.2.0) - 2025-10-02
### New Stuff
- Add commands to configure settings
- Add translation support for `en_us` and `de_de`
- Add an option to add markers instantly on banner place [#5](https://github.com/RealMuffinTime/bluemap-banners/issues/5)
- Rename marker list labels to "BlueMap Banners" and add a compatibility script to migrate old data
### Changes
- Update to Minecraft `1.21.9`
- Update BlueMap dependency
- Improve README.md and add images
- Fix global notifier using a wrong config identifier
- Fix wrong world reference [#9](https://github.com/RealMuffinTime/bluemap-banners/issues/9)
- Fix not applying ominous banner name [#8](https://github.com/RealMuffinTime/bluemap-banners/issues/8)
- Fix custom name not being saved when using markerAddInstantOnBannerPlace [#7](https://github.com/RealMuffinTime/bluemap-banners/issues/7)
- Fix GitHub actions artifact is not uploading

## Version [v2.1.3](https://github.com/RealMuffinTime/bluemap-banners/releases/tag/v2.1.3) - 2025-07-20
### Changes
- Update to Minecraft `1.21.8`

## Version [v2.1.2](https://github.com/RealMuffinTime/bluemap-banners/releases/tag/v2.1.2) - 2025-07-06
### Changes
- Update to Minecraft `1.21.7`

## Version [v2.1.1](https://github.com/RealMuffinTime/bluemap-banners/releases/tag/v2.1.1) - 2025-06-22
### Changes
- Update to Minecraft `1.21.6`
- Fix external forces not removing banners (e.g., TNT, support block removed)
- Update README.md to represent changes in a config file
- Add Vito510 as a contributor
- Releases use the date given in CHANGELOG.md instead of run time

## Version [v2.1.0](https://github.com/RealMuffinTime/bluemap-banners/releases/tag/v2.1.0) - 2025-05-27
### New Stuff
- Add a marker max view distance config by @Vito510 in [#3](https://github.com/RealMuffinTime/bluemap-banners/pull/3)
### Changes
- Update to Minecraft `1.21.5` by @Vito510 in [#3](https://github.com/RealMuffinTime/bluemap-banners/pull/3)
- Fix marker icon anchoring by @Vito510 in [#3](https://github.com/RealMuffinTime/bluemap-banners/pull/3)
- Improve handling of a config file 
### New Contributors
- @Vito510 made their first (forced) contribution in [#3](https://github.com/RealMuffinTime/bluemap-banners/pull/3)

## Version [v2.0.3](https://github.com/RealMuffinTime/bluemap-banners/releases/tag/v2.0.3) - 2025-05-27
### Changes
- Update to Minecraft `1.21.4`

## Version [v2.0.2](https://github.com/RealMuffinTime/bluemap-banners/releases/tag/v2.0.2) - 2025-05-27
### Changes
- Update to Minecraft `1.21.3`

## Version [v2.0.1](https://github.com/RealMuffinTime/bluemap-banners/releases/tag/v2.0.1) - 2025-05-27
### Changes
- Update to Minecraft `1.21.2`

## Version [v2.0.0](https://github.com/RealMuffinTime/bluemap-banners/releases/tag/v2.0.0) - 2025-05-26
### New Stuff
- Support for multiple dimensions, closes [#2](https://github.com/Nincodedo/Banners4BM/issues/2)
- Non-player block break is now recognized, closes [#3](https://github.com/Nincodedo/Banners4BM/issues/3)
- Added structured config files
- Added player notifications (configurable in a config file)
  - When a player places a banner (to provide information how to add banners on the map)
  - When a player adds/removes markers via the map item 
  - When a player breaks a banner (banner removed)
  - When a different source breaks a banner (world broadcast)
  - A link to the bluemap specified in the config file is provided
- Add a release workflow
- Add CHANGELOG.md
### Changes
- Don't differentiate between filled and non-filled map items
- Use the standard config folder
- Improve README.md
- Change branding to `BlueMap Banners`
- Revert back to old versioning
- Update to Minecraft `1.21.1`

## Version [v1.0.3](https://github.com/RealMuffinTime/bluemap-banners/releases/tag/v1.0.3) - 2024-06-27
### Changes
- Update to Minecraft `1.21` by @ekul6547 in [#5](https://github.com/Nincodedo/Banners4BM/pull/5)
### New Contributors
- @ekul6547 made their first contribution in [#5](https://github.com/Nincodedo/Banners4BM/pull/5)

## Version [v1.0.2](https://github.com/RealMuffinTime/bluemap-banners/releases/tag/v1.0.2) - 2024-07-17
### Changes
- Fix hard dependency on BlueMap

## Version [v1.0.1](https://github.com/RealMuffinTime/bluemap-banners/releases/tag/v1.0.1) - 2023-07-14
### Changes
- Fix saving all marker sets and only save our marker set

## Version [v1.0.0](https://github.com/RealMuffinTime/bluemap-banners/releases/tag/v1.0.0) - 2023-06-17
### New Stuff
- Initial version
- Add icons
- Add GitHub workflow

