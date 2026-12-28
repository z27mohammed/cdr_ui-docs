# Themes

A theme is 13 colours, a typeface, a *joint* and five numbers. The joint is the shape where a title bar or an icon tile meets its panel, so themes differ in form and not only in colour.

| Theme | Joint | Typeface (Latin / Arabic) | Character |
|---|---|---|---|
| Heartwood (default) | dovetail | Bricolage Grotesque / Alexandria | red-brown timber, pale title bars |
| Harbour | lap | Schibsted Grotesk / Alexandria | light panels, second layer behind |
| Gatehouse | mitre | Brygada 1918 / Markazi Text | dark green, thin brass frame, cut corners |
| Workshop | finger | Sofia Sans Condensed / Changa | flat cobalt and yellow, square |
| Pebble | dowel | Fredoka / Baloo Bhaijaan 2 | pink, very round |
| Slate | butt | Onest / Alexandria | neutral grey, no decoration |

Fredoka does not have all Turkish and Polish letters. In these two languages Pebble uses Baloo Bhaijaan 2 for all texts.

## Theme studio

`/cedarstudio`, for players with the ace `cdr_ui.studio`:
```
add_ace group.admin cdr_ui.studio allow
```
- Everything changes live, with sample parts on a bright, dark or transparent background.
- The contrast check measures 11 colour pairs (WCAG AA). **Fix** moves only the colours that fail.
- **Save for everyone** stores the theme on the server and shows it to all players at once. It survives restarts and updates (it is stored in the server's key-value store, not in a file).
- **Restore default** returns to `Config.Theme`.
- **Share**: copy the theme as JSON, or paste one and import it. The server checks every value again.

## Add your own theme to the list

Copy an entry in `shared/themes.json`, give it a new `id` and restart cdr_ui. Allowed values:

| Field | Values |
|---|---|
| `font` | `bricolage`, `schibsted`, `brygada`, `sofia`, `fredoka`, `onest` |
| `joint` | `dovetail`, `lap`, `mitre`, `finger`, `dowel`, `butt` |
| `radius` | 0 to 24 |
| `border`, `depth` | 0 to 3 |
| `density` | 0.85 to 1.2 |
| `titleWeight` | 400 to 800 |
| `colors.*` | `#rrggbb` |

A theme with a wrong value is skipped, and the server console says which field is wrong.

## Settings of each player

`/uisettings`: text size (85 % to 150 %), high contrast, reduced motion, sounds and volume. They are stored on the player's computer. With `Config.PlayerThemes = true` players may also choose a built-in theme for themselves.
