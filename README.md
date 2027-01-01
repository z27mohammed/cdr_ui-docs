# Cedar UI: FiveM UI kit with notify, menus, progress bar and skill checks

> **This is the documentation of Cedar UI 1.1.1, a paid script. The script itself is not in this repository.**

**[▶ Try every component in your browser](https://z27mohammed.github.io/cedar-demos/ui/)**, nothing to install, no account.

[![Components of Cedar UI in different themes](media/demo.gif)](https://z27mohammed.github.io/cedar-demos/ui/)

*UI renders. The backdrops are drawn and are not game screenshots.*

**Get it:** [Cedar UI in our shop](https://cedarscripts.gumroad.com/l/cdr-ui), €19.99, one key per server, updates included. Questions before you buy: [Discord](https://discord.gg/N7MJxzhPAS).

**[Watch the film on YouTube](https://youtu.be/0Fn4ptUWkQo)**: the real interface on 3D renders.

Our free death screen: [cdr_deathscreen](https://github.com/z27mohammed/cdr_deathscreen) (MIT)

A complete interface kit for FiveM: one design, one API, for your own scripts and for scripts that already use ox_lib, QBCore or ESX interfaces.

**Frameworks:** Qbox, QBCore, ESX, or none · **Languages:** English, Italiano, العربية (right-to-left layout), Deutsch, Français, Español, Português (Brasil), Türkçe, Polski, Nederlands · **Requires:** ox_lib

German, French, Spanish, Brazilian Portuguese, Turkish, Polish and Dutch are new. Better wording? Tell us on [Discord](https://discord.gg/N7MJxzhPAS).

## What is in it
- Notifications with grouping, progress and answers on keys; key hints (TextUI); progress bar and circle; announcement banner; task tracker
- Context menu with submenus, details and search; keyboard list menu; radial menu with submenus and pages
- Input dialog with 11 field types and checks; alert and confirm; step guide
- 8 skill checks with 4 difficulty levels and your own values
- Scoreboard with job counts and activities
- 6 themes that differ in shape and typeface, a theme studio with contrast check, and settings for each player (text size, high contrast, reduced motion, sound)
- A bridge file for scripts that use ox_lib, and drop-in resources for QBCore and ESX interfaces

## Install
1. Copy `cdr_ui` into your resources.
2. In `server.cfg`, after ox_lib and **before** the scripts that use it:
   ```
   ensure ox_lib
   set cdr_license_key "YOUR-KEY"   # comes with your purchase, one key per server
   ensure cdr_ui
   ```
   It may start before or after your framework.
3. Language: `setr ox:locale "en"` (or `it`, `ar`, `de`, `fr`, `es`, `pt-br`, `tr`, `pl`, `nl`), or `Config.Locale`.
4. Permissions:
   ```
   add_ace group.admin cdr_ui.studio allow
   add_ace group.admin cdr_ui.announce allow
   add_ace group.admin cdr_ui.showcase allow
   ```
5. Join and type `/cedarui` to try every component.

No database and no items are needed.

## Commands
| Command | Who | What |
|---|---|---|
| `/cedarui` | ace `cdr_ui.showcase` | all components with examples and code |
| `/cedarstudio` | ace `cdr_ui.studio` | theme studio |
| `/cedarannounce <text>` | ace `cdr_ui.announce` | banner for the whole server |
| `/uisettings` | everybody | text size, contrast, motion, sound |
| `/cedarui_reset` | everybody | closes everything and gives the mouse back |

Names and aces are in `config.lua`. Keys (Y, U, X, Z, Home) can be changed by every player in the game settings under *Key bindings, FiveM*.

## First example
```lua
RegisterCommand('sellcar', function()
    if not exports.cdr_ui:confirm({ header = 'Sell vehicle?', danger = true }) then return end
    if exports.cdr_ui:progressBar({ label = 'Signing papers', duration = 3000, canCancel = true }) then
        TriggerServerEvent('garage:sell') -- your server checks owner, distance and price
    end
end)
```

## Documentation
- [`docs/COMPONENTS.md`](docs/COMPONENTS.md): every function with an example
- [`docs/MIGRATION.md`](docs/MIGRATION.md): ox_lib, QBCore and ESX, with a table of what is covered and what is not
- [`docs/THEMES.md`](docs/THEMES.md): themes, studio, your own theme

## Security
Results of skill checks, progress bars and dialogs come from the player's computer and can be faked. Always check on your server; `docs/COMPONENTS.md` shows the pattern. Cedar UI itself checks on the server who may change the theme or announce, every value of a theme, and the shape of every prop list shown during a progress bar. Each player's game then attaches only objects up to 2.5 m, no vehicles or people.

## Troubleshooting
| Problem | Solution |
|---|---|
| `No such export ... in resource cdr_ui` | cdr_ui is not started, or starts after the script. Move `ensure cdr_ui` up |
| `cdr_ui/bridge/ox.lua must be loaded after @ox_lib/init.lua` | wrong order in the script's `fxmanifest.lua` |
| A script still shows the ox_lib look | the bridge line is missing in that script, or the script was not restarted |
| Z opens nothing | the main radial menu has no items. That is normal |
| The mouse stays on the screen | Open the F8 console and type `cedarui_reset` (the chat cannot be opened while a window has the mouse). If it happens again, set `Config.Debug = true` and send us the F8 text |
| After `restart cdr_ui` a menu says it was not registered | Restart the script that registered it. Scripts that use `bridge/ox.lua` register again by themselves |
| No icon | the icon is a brand icon, or the name does not exist in Font Awesome Free 7 |
| The theme is not the one from the config | an admin saved another one. Use *Restore default* in the studio |

## Tested
Automated tests, the interface in a browser in ten languages, and real Qbox, QBCore and ESX servers.

## Quick check after installing
A few minutes on your own server, because other scripts can change these things:
- open `/cedarui` and try each component once: focus, blocked controls and sounds
- one progress bar with an animation and a prop
- key hints after you rebind a key (unknown keys show the default)
- the scoreboard with some players online: names, jobs and pings

Something off? https://discord.gg/N7MJxzhPAS

## FiveM for GTAV Enhanced

The server side starts and passes our self-tests on FiveM for GTAV Enhanced (server build 182) with Qbox. The part that runs on the player's PC has not been tried there yet.

Moving a server from Legacy? Run Cfx's kvdb-migrator, or themes saved with this script are gone.

## Credits
Typefaces: Bricolage Grotesque, Schibsted Grotesk, Brygada 1918, Sofia Sans Condensed, Fredoka, Onest, Alexandria, Markazi Text, Baloo Bhaijaan 2, Changa (SIL OFL 1.1). Icons: Font Awesome Free 7 (fonts SIL OFL 1.1, icons CC BY 4.0). Details in `web/fonts/OFL.txt`. All sounds are generated by our own code.

## Licence key
The licence key comes with your purchase. Put `set cdr_license_key "KEY"` in your server.cfg **before** `ensure cdr_ui` (use `set`, not `setr`). One key per server. If you run several of our scripts you can use one key per resource with `set cdr_license_key_<resource> "KEY"`. The script validates the key online when it starts; without a valid key it prints a message and stops. If our licence server cannot be reached, a key that was confirmed on your server in the last 14 days keeps working. The server needs outbound HTTPS. The script reads the current address of our licence server from a small file on GitHub (`raw.githubusercontent.com`, or `z27mohammed.github.io` if that fails), so GitHub sees the IP address of your game server, but never your key. Problems: https://discord.gg/N7MJxzhPAS (terms: LICENSE.txt in the download).

## Changelog
### 1.1.1 (2026-12-30)
- The licence check finds our server also after it has moved. Please update before 13 January 2027: older versions cannot confirm a key after that. Nothing else has changed, your key and your `config.lua` stay the same.

### 1.1.0 (2026-12-28)
- Seven new languages: Deutsch, Français, Español, Português (Brasil), Türkçe, Polski, Nederlands. Set them with `setr ox:locale`, for example `"de"` or `"pt-br"`. Better wording? Tell us on [Discord](https://discord.gg/N7MJxzhPAS).
- The calendar starts on Sunday in Brazilian Portuguese.
- Search also finds words with ı, ł, ß, œ and æ when you type i, l, ss, oe and ae.
- The Pebble theme shows Turkish and Polish in Baloo Bhaijaan 2, because Fredoka does not have all their letters.
- Fixed: the server could refuse admins who have the `cdr_ui.studio`, `cdr_ui.showcase` or `cdr_ui.announce` ace.
- Fixed: long key hints in one row stuck out of their box. They go to a second line now.
- The licence check asks again when an answer gets lost.
- Old config files and saved themes keep working.

### 1.0.1
- Texts from ox_lib scripts that escape signs with a backslash (`\[`, `\.`, `\_`) are shown without the backslash, like in ox_lib.

### 1.0.0
First release.

## Italiano
13 componenti e 8 skill check in 6 temi: notifiche, menu, finestre di dialogo e barre di avanzamento, con un ponte per gli script che usano ox_lib. Interfaccia in italiano. **[Provalo nel browser](https://z27mohammed.github.io/cedar-demos/ui/it/)**

## العربية
<div dir="rtl">

13 مكوّناً و8 اختبارات مهارة بستة مظاهر: إشعارات وقوائم ونوافذ حوار وأشرطة تقدم، مع جسر للسكربتات التي تستخدم ox_lib. الواجهة بالعربية ومن اليمين إلى اليسار. **[جرّبه في متصفحك](https://z27mohammed.github.io/cedar-demos/ui/ar/)**

</div>

## More from Cedar Scripts
All demos: https://z27mohammed.github.io/cedar-demos/ · Free scripts: [cdr_hud](https://github.com/z27mohammed/cdr_hud), [cdr_deathscreen](https://github.com/z27mohammed/cdr_deathscreen), [cdr_busking](https://github.com/z27mohammed/cdr_busking), [cdr_loading](https://github.com/z27mohammed/cdr_loading), [cdr_fireworks](https://github.com/z27mohammed/cdr_fireworks), [cdr_skyline](https://github.com/z27mohammed/cdr_skyline), [cdr_pocket](https://github.com/z27mohammed/cdr_pocket), [cdr_chat](https://github.com/z27mohammed/cdr_chat), [cdr_boombox](https://github.com/z27mohammed/cdr_boombox), [cdr_chess](https://github.com/z27mohammed/cdr_chess)

Text and pictures © Cedar Scripts. The code examples may be used freely in your own scripts.
