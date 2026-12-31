# SupplementalFrameworkVTOL
Public repo for hosting VTOL Supplemental Framework files and documents.

The [features and hooks reference](VSF_07b_Features_and_Hooks.md) lists every mechanic the framework holds (138 in all, 136 ported and running, 2 listed but not ported) and every hook an aircraft mod uses to switch them on: the def extensions, comps, def types and XML classes, with their fields and defaults. Each hook field also shows the values the published aircraft mods give it, with examples by def. It was generated from the 07b defs and source and the published mods' defs as of 2026-12-31, and opens with what changed since the 06l edition.

## The framework

The [VTOLSupplementalFramework](VTOLSupplementalFramework) folder holds build 06m of the framework, the same files as the [Steam Workshop release](https://steamcommunity.com/sharedfiles/filedetails/?id=3850384375). To install it by hand, copy that folder into RimWorld's `Mods` folder. It needs RimWorld 1.7, Harmony, Vehicle Framework and VTOL Vehicle.
