# Auri's Dalamud plugins

Plugins for FINAL FANTASY XIV, installed through Dalamud (XIVLauncher).

## Plugins

| | Plugin | What it does | Command | Requires |
|---|---|---|---|---|
| <img src="plugins/Prisme/icon.png" alt="" width="48"> | **Prisme** | Organizes your Penumbra mods into views linked to collections, without copying any mod. | `/prisme` | Penumbra |
| <img src="plugins/Cabine/icon.png" alt="" width="48"> | **Cabine** | Tries Penumbra mods on a 3D copy of your character, without changing your character or what other players see. | `/cabine` | Penumbra, and an empty collection named `_cabine` |
| <img src="plugins/Portail/icon.png" alt="" width="48"> | **Portail** | Shows the windows of your plugins in your web browser, on this computer or, if you allow it, on another device of your local network. | `/portail` | A browser with WebGL 2 |
| <img src="plugins/Silhouette/icon.png" alt="" width="48"> | **Silhouette** | Shows the number of your current pose in a small widget, and lets you pick another pose. | `/silhouette` | Nothing else |

## Install

1. In game, open the Dalamud settings with `/xlsettings`.
2. In the **Experimental** tab, under **Custom Plugin Repositories**, paste this address, click **+**, check that its box is ticked, then save.

   ```
   https://raw.githubusercontent.com/AuriLumi/dalamud-plugins/main/repo.json
   ```

3. Open the plugin installer with `/xlplugins`, search for the plugin you want by its name, and install it.

## Report a problem

- **Something doesn't work:** [open an issue](https://github.com/AuriLumi/dalamud-plugins/issues/new/choose) and pick the plugin. The form asks for its version and, if you have them, its lines from the Dalamud log (`/xllog`).
- **In Prisme:** **Settings > Help > Report a problem** copies a report with the versions and the end of the log, then opens the form for you.
- **A question or an idea:** ask it in the [Discussions](https://github.com/AuriLumi/dalamud-plugins/discussions).

You can write in English or French.
