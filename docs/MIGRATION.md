# Moving from ox_lib, QBCore or ESX interfaces

Nothing here changes files of ox_lib, and no ox_lib file is included. ox_lib stays installed: Cedar UI itself uses it for callbacks and translations.

## A. Scripts that use ox_lib

**Option 1: one line per script (recommended).** Open the script's `fxmanifest.lua` and add our bridge file directly below ox_lib:

```lua
shared_scripts {
    '@ox_lib/init.lua',
    '@cdr_ui/bridge/ox.lua',
}
```
In `server.cfg`, `ensure cdr_ui` must come **before** that script. Then restart the script. All its `lib.notify`, `lib.inputDialog` ... calls now open Cedar UI. While cdr_ui is stopped, the calls and all registered menus go to ox_lib again.

If the script is encrypted, its `fxmanifest.lua` can still be edited, so this works there too.

**Option 2: find and replace.** `lib.notify(` becomes `exports.cdr_ui:notify(`, `lib.inputDialog(` becomes `exports.cdr_ui:inputDialog(`, and so on. The names are the same.

### What is covered

| ox_lib (3.42) | Covered | Notes |
|---|---|---|
| `lib.notify`, `lib.defaultNotify` | yes | `style` is ignored: the theme decides. `alignIcon` ignored. `sound.bank` is not loaded, `sound.set` and `sound.name` are played |
| event `ox_lib:notify`, `ox_lib:alertDialog` from a **server** script | yes, with option 1 | only when that script itself triggers the event. ox_lib's own txAdmin messages stay in ox_lib |
| `lib.showTextUI`, `hideTextUI`, `isTextUIOpen` | yes | `style`, `alignIcon` ignored |
| `lib.progressBar`, `progressCircle`, `cancelProgress`, `progressActive` | yes | `cancelProgress` with nothing running returns `false` instead of an error. Props use our own state bag. `sprint`, `move`, `car`, `combat`, `mouse` supported |
| `lib.registerContext`, `showContext`, `hideContext`, `getOpenContextMenu` | yes | `colorScheme` must be a colour value |
| `lib.registerMenu`, `showMenu`, `hideMenu`, `getOpenMenu`, `setMenuOptions` | yes | an open menu is redrawn when its options change |
| `lib.inputDialog`, `closeInputDialog` | yes | all 11 row types of ox_lib 3.42. `03/04/2026` is read as in ox_lib: month first. Extra row options that belong to its form library are ignored |
| `lib.alertDialog`, `closeAlertDialog` | mostly | on `timeout` you get `nil, 'timeout'`; ox_lib raises an error there. `overflow` ignored |
| `lib.registerRadial`, `addRadialItem`, `removeRadialItem`, `clearRadialItems`, `hideRadial`, `disableRadial`, `getCurrentRadialId`, `showRadialMenu` | yes | `iconWidth`, `iconHeight` ignored. The main menu is shared: items added through ox_lib by other scripts are not visible in it. If some scripts stay with ox_lib, both menus are on Z: give one of them another key (`Config.Keys.radial`) |
| `lib.skillCheck`, `cancelSkillCheck`, `skillCheckActive` | yes | closing the window returns `false`; `cancelSkillCheck` with nothing running does nothing |
| Markdown in texts | partly | bold, italic, code, lists, headings, line breaks. No links, tables or images |
| brand icons (`fab`) | no | only solid and regular icons are included |
| `lib.setClipboard`, zones, points, callbacks, cache, keybinds, everything else | not touched | stays with ox_lib |

**Qbox:** Qbox's own messages (`exports.qbx_core:Notify`) use `lib.notify`. Add the bridge line to `qbx_core/fxmanifest.lua` as in option 1. You must add it again after an update of qbx_core.

## B. QBCore

Drop-in resources are in the folder `compat/`. They have the names of the originals, because other scripts look for those names.

1. Stop and **move away** the original resource (keep a backup).
2. Copy the folder from `cdr_ui/compat/` into your resources, next to `cdr_ui`, not inside it.
3. Start `cdr_ui` before it. After `restart cdr_ui` the drop-ins keep running.

| Folder | Replaces | Covered | Not covered |
|---|---|---|---|
| `progressbar` | QBCore progressbar (also `QBCore.Functions.Progressbar`) | all 5 exports, the 4 progress events, `cancel`, `inv_busy` | event `ToggleBusyness`; `disarm`. Cancel key is X, not Esc |
| `qb-menu` | qb-menu | `openMenu`, `closeMenu`, `showHeader`, both events, all `params` kinds, `action`, item icons | HTML in texts is removed, except line breaks. `showHeader` shows a key hint for Alt instead of the whole menu |
| `qb-input` | qb-input | `ShowInput` with text, password, number, radio, select, checkbox, color | radio is shown as a select list. Its CSS styles |

**`QBCore.Functions.Notify`** is a function inside qb-core, so it needs one edit. In `qb-core/client/functions.lua`, replace the body of the function:
```lua
function QBCore.Functions.Notify(text, texttype, length, icon)
    exports.cdr_ui:qbNotify(text, texttype, length, icon)
end
```
The event `QBCore:Notify` calls the same function, so server messages are covered too.

## C. ESX

Same steps as for QBCore, with these folders:

| Folder | Replaces | Covered | Not covered |
|---|---|---|---|
| `esx_notify` | esx_notify | export `Notify`, event `ESX:Notify`, and through them `ESX.ShowNotification` and `esx:showNotification` | `ShowAdvancedNotification`, `ShowHelpNotification` and floating help are drawn by the game |
| `esx_textui` | esx_textui | `TextUI`, `HideUI`, both events, `ESX.TextUI`, `ESX.HideUI` | |
| `esx_progressbar` | esx_progressbar | `Progressbar`, `CancelProgressbar`, `ESX.Progressbar`, animation, scenario, `FreezePlayer`, `onFinish`, `onCancel` | Cancel key is X, not Backspace |
| | esx_context, esx_menu_default, esx_menu_dialog, esx_menu_list | not covered | keep the originals |

These shapes were read from qb-core, qb-menu, qb-input and progressbar (main branch, December 2026) and ESX Legacy 1.16.4.
