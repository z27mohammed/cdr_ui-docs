# Components

Every function below is a client export: `exports.cdr_ui:name(...)`. Functions that show a question **wait** for the player, so call them from a thread, an event or a command. When there is no answer they return `nil` (or `false`) and a **reason**:

| Reason | Meaning |
|---|---|
| `cancel` | Esc, close button or cancel key |
| `timeout` | the `timeout` you set has passed |
| `death` | the player died (switch off per window with `allowDead = true`, or in `config.lua`) |
| `owner_stopped` | the script that opened the window was stopped |
| `closed` | another script closed it, or the player used `/cedarui_reset` |
| `busy` | a window of this kind is already waiting for an answer |
| `interrupted` | progress only: ragdoll, cuffs, falling, swimming or death |
| `failed` | skill check only: the player lost |
| `arguments` | the call was wrong (for example no rows) |
| `page` | the page did not show the window in time; the mouse was given back |

**Icons**: any solid or regular Font Awesome Free name (`'car'`, `'fa-solid fa-car'`, `{ 'far', 'clock' }`), or an image address starting with `nui://`, `https://` or `data:image/`. Brand icons are not included.

**Text** may contain `**bold**`, `*italic*`, `` `code` ``, line breaks, `- ` lists and the GTA codes `~r~ ~g~ ~b~ ~y~ ~h~ ~s~ ~n~`. HTML is shown as text, never executed.

> **Results come from the player's computer.** `skillCheck` and `progressBar` tell you what the client says. A cheater can answer `true` at once. Your server event must check for itself: is the player close enough, does he have the item, did enough time pass since the start, how often did he call this? Never send the reward or the amount from the client.

```lua
-- server.lua: the pattern to follow
local started = {}
RegisterNetEvent('garage:startRepair', function() started[source] = os.time() end)
RegisterNetEvent('garage:repaired', function()
    local src = source
    local since = started[src]
    started[src] = nil
    if not since or os.time() - since < 5 then return end          -- too fast
    if #(GetEntityCoords(GetPlayerPed(src)) - GARAGE) > 10.0 then return end -- too far
    -- now remove the item and repair
end)
```

## Notifications

```lua
local id = exports.cdr_ui:notify({
    title = 'Vehicle stored',
    description = 'Garage B, bay 12',
    type = 'success',          -- 'info', 'success', 'warning', 'error'
    icon = 'warehouse',        -- optional
    duration = 5000,           -- ms, 0 = stays until you close it
    position = 'top-right',    -- optional, see config.lua
    sound = true,              -- false = silent, or { set = '...', name = '...' } for a game sound
})
exports.cdr_ui:updateNotify(id, { description = 'Bay 14', progress = 0.5 }) -- progress 0..1
exports.cdr_ui:closeNotify(id)
```
The same `id` replaces the old message. The same text is counted (×2, ×3) instead of stacked.

With answers (at most two, on the keys Y and U; players can change them):
```lua
local answer, reason = exports.cdr_ui:ask({
    title = 'Join the crew?', icon = 'user-group', duration = 15000,
    actions = { 'Accept', 'Decline' },
})
if answer == 1 then ... end
```
Or without waiting: `actions = { { label = 'Accept', onSelect = function() end } }` in `notify`.

From the server: `exports.cdr_ui:notify(source, { ... })` (`-1` = everybody) or `TriggerClientEvent('cdr_ui:notify', source, { ... })`.

## Key hints (TextUI)

```lua
exports.cdr_ui:showTextUI('[E] - Open garage', { position = 'right-center', icon = 'warehouse' })
exports.cdr_ui:hideTextUI()
local open, text = exports.cdr_ui:isTextUIOpen()

exports.cdr_ui:showKeyHints({
    { key = 'E', label = 'Pick up' },
    { key = 'G', label = 'Drop' },
}, { position = 'bottom-center' })
exports.cdr_ui:tapTextUI() -- small press animation when the key is used
```
Calling `showTextUI` every frame with the same text costs nothing extra; it is sent once.

## Progress

```lua
local done, reason = exports.cdr_ui:progressBar({   -- or progressCircle
    label = 'Repairing engine',
    duration = 5000,
    position = 'bottom',        -- 'bottom' or 'middle'
    canCancel = true,
    useWhileDead = false, allowRagdoll = false, allowCuffed = false, allowFalling = false, allowSwimming = false,
    disable = { move = true, car = true, combat = true, mouse = false, sprint = false },
    anim = { dict = 'mini@repair', clip = 'fixing_a_ped', flag = 49 },  -- or { scenario = '...' }
    prop = { model = 'prop_tool_wrench', bone = 57005, pos = vec3(0.1, 0.0, 0.0), rot = vec3(0.0, 0.0, 0.0) },
})
exports.cdr_ui:cancelProgress()
local active = exports.cdr_ui:progressActive()
```
`done` is `true`, `false` (cancelled) or `nil` (could not start). A second call waits for the first one. Props are visible to other players (`Config.Progress.maxProps`).

## Context menu

```lua
exports.cdr_ui:registerContext({
    id = 'car', title = 'Vehicle',
    position = 'top-right',      -- optional
    canClose = true,
    search = false,              -- true = search field; automatic for long menus
    onExit = function() end,
    options = {
        { title = 'Repair', description = 'Takes one minute', icon = 'wrench', args = { id = 4 },
          onSelect = function(args) end },          -- or event = '...', serverEvent = '...'
        { title = 'Trunk', icon = 'box-open', menu = 'car_trunk' },
        { title = 'Fuel', progress = 35, readOnly = true, metadata = { { label = 'Tank', value = '18 l' } } },
        { title = 'Sell', disabled = true },
    },
})
exports.cdr_ui:registerContext({ id = 'car_trunk', title = 'Trunk', menu = 'car', options = { ... } }) -- menu = parent
exports.cdr_ui:showContext('car')
exports.cdr_ui:hideContext()        -- hideContext(true) also runs onExit
exports.cdr_ui:getOpenContextMenu()
```

One question without registering anything:
```lua
local value, index = exports.cdr_ui:pick({ title = 'Colour', options = {
    { title = 'Red', value = 'red' }, { title = 'Blue', value = 'blue' },
} })
```

## List menu (keyboard)

```lua
exports.cdr_ui:registerMenu({
    id = 'tuning', title = 'Tuning', position = 'top-left',
    disableInput = false,        -- true = the player cannot walk while it is open
    onSelected   = function(row, value, args) end,   -- the marked row changed
    onSideScroll = function(row, value, args) end,   -- arrow left or right
    onCheck      = function(row, checked, args) end,
    onClose      = function(key) end,
    options = {
        { label = 'Spoiler', values = { 'None', 'Low', 'High' }, defaultIndex = 1, description = 'More grip' },
        { label = 'Xenon', checked = true },
        { label = 'Pay', icon = 'cash-register', args = { total = 500 }, close = true },
    },
}, function(row, value, args)
    -- Enter on a row without check box
end)
exports.cdr_ui:showMenu('tuning', 1)
exports.cdr_ui:setMenuOptions('tuning', { label = 'Pay $700' }, 3)
exports.cdr_ui:hideMenu()
```

## Input dialog

```lua
local v = exports.cdr_ui:inputDialog('New company', {
    { type = 'input', label = 'Name', required = true, minLength = 3, maxLength = 24, icon = 'building' },
    { type = 'number', label = 'Shares', min = 1, max = 100, default = 10 },
    { type = 'select', label = 'Branch', options = { { value = 'taxi', label = 'Taxi' }, { value = 'cargo', label = 'Cargo' } } },
}, { size = 'md', allowCancel = true, submitLabel = 'Found it' })
if not v then return end
print(v[1], v[2], v[3])
```
With `{ keyed = true }` and `name = '...'` on every row you get `v.name` instead of `v[1]`.

| `type` | Extra options | Value in Lua |
|---|---|---|
| `input` | `password`, `minLength`, `maxLength`, `pattern`, `patternError` | text, `nil` when empty |
| `textarea` | `autosize`, `minRows`, `maxLength` | text, `nil` when empty |
| `number` | `min`, `max`, `step`, `precision` | number |
| `slider` | `min`, `max`, `step` | number |
| `checkbox` | `checked` | boolean |
| `select` | `options`, `searchable`, `clearable` | value of the option |
| `multi-select` | `options`, `maxSelectedValues` | list of values |
| `date` | `min`, `max`, `format`, `returnString`, `clearable` | milliseconds, or text like `28/02/2026` |
| `date-range` | the same | list of two |
| `time` | `returnString` | milliseconds today, or `"08:30"` |
| `color` | | `"#c0803a"` |

All rows also accept `label`, `description`, `placeholder`, `default`, `icon`, `required`, `disabled`. The checks run on the client: check the values again on your server.

## Alert and confirm

```lua
exports.cdr_ui:alertDialog({ header = 'House rules', content = 'No weapons inside.' })

if exports.cdr_ui:confirm({
    header = 'Sell vehicle?', content = 'You get **$12,400**.',
    danger = true,                       -- red button; the focus starts on "cancel"
    labels = { confirm = 'Sell', cancel = 'Keep it' },
}, 15000) then                           -- optional time limit in ms
    TriggerServerEvent('garage:sell')
end
```
`alertDialog` returns `'confirm'`, `'cancel'` or `nil`. `confirm` returns `true` or `false`. Both accept `size` (`xs` to `xl`) and `icon`.

## Radial menu

```lua
exports.cdr_ui:registerRadial({ id = 'car', items = {
    { label = 'Engine', icon = 'power-off', onSelect = function(menuId, index) end },
    { label = 'Doors', icon = 'car-side', menu = 'doors' },
    { label = 'Lights', icon = 'lightbulb', keepOpen = true, onSelect = toggleLights },
} })
exports.cdr_ui:addRadialItem({ id = 'car', label = 'Vehicle', icon = 'car', menu = 'car' }) -- main menu, key Z
exports.cdr_ui:removeRadialItem('car')
exports.cdr_ui:clearRadialItems()
exports.cdr_ui:showRadialMenu('car')   -- open one menu directly
exports.cdr_ui:disableRadial(true)
```
More than eight items are split into pages. Items of a script that stops are removed by themselves.

## Skill checks

```lua
local won = exports.cdr_ui:skillCheck('medium')                                        -- one round
local won = exports.cdr_ui:skillCheck({ 'easy', 'easy', 'hard' }, { 'w', 'a', 's', 'd' })  -- three rounds
local won = exports.cdr_ui:skillCheck({ areaSize = 40, speedMultiplier = 1.5 })

local won, reason = exports.cdr_ui:skillCheck({
    game = 'pins', difficulty = { 'easy', 'hard' }, title = 'Back door', timeLimit = 20000,
})
exports.cdr_ui:cancelSkillCheck()
```

| `game` | What the player does | Own difficulty values |
|---|---|---|
| `ring` | press a key while the pointer is over the arc | `area` (degrees), `turn` (ms per turn) |
| `bar` | stop a marker inside a zone that shrinks | `zone` (0..1), `sweep` (ms), `hits`, `sweeps` |
| `sequence` | press the shown keys in order | `length`, `time` |
| `pins` | hold to lift a lock pin, let go on the line | `count`, `tolerance`, `rise`, `mistakes`, `time` |
| `wires` | connect equal symbols | `count` (2..6), `mistakes`, `time` |
| `pattern` | repeat tiles that lit up | `size`, `length`, `show` (ms per tile), `time` |
| `dial` | turn a safe dial, stop where it shakes most | `numbers`, `tolerance` (degrees), `speed`, `hold`, `time` |
| `balance` | keep a weight inside a zone | `zone`, `need` (ms), `drift`, `push`, `grace` |

`difficulty` is `'easy'`, `'medium'`, `'hard'`, `'expert'`, a table with own values (missing ones come from `level = 'hard'` or medium), or a list for several rounds. All games work with the keyboard alone. `inputs` changes the keys of `ring` and `sequence`.

## Announcement

```lua
-- server
exports.cdr_ui:announce(-1, { title = 'Storm warning', description = 'Stay off the coast road.', type = 'warning', countdown = 300, duration = 10000 })
-- client
exports.cdr_ui:announce({ title = '...', icon = 'bullhorn' })
exports.cdr_ui:clearAnnounce()
```
Several announcements wait in line. Admins with the ace can use `/cedarannounce <text>`.

## Tracker

```lua
exports.cdr_ui:setTracker('delivery', {
    title = 'Night delivery', icon = 'truck',
    steps = {
        { label = 'Load the van', done = true },
        { label = 'Deliver parcels', count = 2, goal = 5 },
        { label = 'Return the van', done = false },
        { label = 'Time left', seconds = 420 },
        { label = 'Pay', value = '$1,250' },
    },
})
exports.cdr_ui:updateTracker('delivery', 2, { count = 3 })
exports.cdr_ui:removeTracker('delivery')
```

## Step guide

```lua
local how = exports.cdr_ui:guide({
    once = 'welcome',            -- shown only the first time on this computer; then returns 'seen'
    canSkip = true, position = 'low',  -- or 'center'
    steps = {
        { title = 'Your phone', icon = 'mobile-screen', text = 'Contacts, bank, maps.', keys = { { key = 'M', label = 'Phone' } } },
        { title = 'Find work', text = 'Visit the job centre.', image = 'nui://myscript/images/job.png' },
    },
}) -- 'done', 'skipped', 'seen' or nil
```

## Scoreboard

Set it up in `config.lua` (`Config.Scoreboard`). `exports.cdr_ui:showScoreboard()` and `hideScoreboard()` open and close it from code. The list of activities is information for players. Your robbery script must count the police itself.

## Other exports

| Export | Side | What it does |
|---|---|---|
| `activeWindow()` | client | kind of the window that has the focus, or `nil` |
| `closeAll()` | client | closes every window |
| `openSettings()`, `openStudio()` | client | player settings, theme studio (asks the server for permission) |
| `getTheme()` | both | the active theme as a table |
| `getPreferences()` | client | text size, motion, contrast, sound of this player |
| `forgetGuide(once)` | client | shows a `once` guide again |
| `alertDialog(target, data)` | server | alert for a player; no answer comes back |
