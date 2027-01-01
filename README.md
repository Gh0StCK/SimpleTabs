# Simple Tabs

<p><a href="https://github.com/sponsors/Gh0StCK"><img src="https://raw.githubusercontent.com/Gh0StCK/SimpleTabs/2f9604617e55f92054c161cd3006f90080cd0a44/.github/sponsor-button.svg" alt="Sponsor on GitHub" width="182" height="42"></a></p>

> ⚠️ **Important note**: This is an unofficial update of the Simple Tabs addon to support current Blender versions. This version is not associated with the original developers and is maintained by the community.

I took the liberty of updating the addon. After all, modern technologies allow doing this quite quickly and painlessly. So:
Blender addon for organizing the sidebar in Blender.

---
## Bug Fixes

Fixed error:
bpy_struct[key] = val: id properties not supported for this type

Fix: Proper tab update on .blend savefile load

---

## Features

- Organization and management of sidebar tabs
- Tab renaming
- Tab reordering
- Excluding unwanted tabs
- Automatic settings saving
- Export/import configuration

## Requirements

- Blender 5.0 or higher

## Usage

After installation, a new SIMPLE TABS button will appear in the 3D View. Click on it to:

- View the list of all tabs
- Rename tabs
- Change tab order
- Add/remove tabs

## Settings

In the addon settings you can:

- Configure the popover width
- Set startup update delay
- Specify ignored tabs
- Enable/disable sidebar auto-show

## License

Distributed under GNU General Public License v3.0

## Authors

Original authors:
- bonjorno7
- Chipp Walters
- MasterXeon1001

Update for current Blender version:
- gh0stck

## Installation from source (3.1.1)

Use Blender 5.0.0 or newer for the extension package. From the repository root, build the ZIP with `blender --command extension build`. The archive must contain `blender_manifest.toml` and `__init__.py` at its root. Choose **Install from Disk** in Blender's preferences. Disable the legacy copy before enabling the extension.

Check the version inside the package before installing. [Release archives](https://github.com/Gh0StCK/SimpleTabs/releases) may contain an earlier version than this branch.
