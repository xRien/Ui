# Shacdn UI

[English](#start) · [ภาษาไทย](README.th.md) · [Quickstart](Quickstart.lua) · [Full example](Shacdn%20Example.lua) · [Source](src/init.lua)

Build Roblox interfaces in Luau. Start with a window, add controls to a section, then bind their values to your application.

| Guide | What you can build |
| --- | --- |
| [Getting started](#start) | A greeting form with a name field and a notification |
| [Window and navigation](#layout) | Categories, tabs, columns, sections, embeds and item pickers |
| [Appearance](#theme) | Themes, accents, icons and translations |
| [Feedback](#notifications) | Toasts, dialogs, confirmation prompts and asynchronous tasks |
| [Components](#controls) | An audio settings panel with live controls |
| [Tables and rows](#tables) | A sortable queue with a status card and inline controls |
| [State and events](#state) | Flags, bindings and connection cleanup |
| [Configuration](#config) | Saved preferences and profiles |
| [Features](#features) | Overview, universal settings, logs, webhooks and teleport recovery |

<a name="start"></a>

## Getting started

**Shacdn.lua** returns the library. **Shacdn Example.lua** creates a demo and returns its window. Use the library URL below when building your own interface.

### Create your first window

Run the entire block together. It requires an environment that supports `game:HttpGet` and `loadstring`. Review remote code before running it.

```lua
local LibraryUrl = 'https://shinoservice.shop/raw/Shacdn-ca902584-b4f8-4439-b4a8-a54ea7293cdf.lua'
local UI = loadstring(game:HttpGet(LibraryUrl .. '?t=' .. os.time()))()

local Window = UI:CreateWindow({
    Title = 'My first UI',
    Subtitle = 'Playground',
    Layout = 'Multi',
    TabIcons = 'Tiles',
    Size = UDim2.fromOffset(880, 620),
    Resizable = true,
    Icon = 'layers',
    Theme = 'Dark',
    ToggleKey = Enum.KeyCode.RightControl,
})

local Home = Window:AddCategory({
    Title = 'Home',
    Icon = 'house',
})

local Tab = Home:AddTab({
    Title = 'Playground',
    Icon = 'blocks',
})

local Section = Tab:AddSection({
    Title = 'Greeting',
    Icon = 'message-circle',
})

local name = 'Shino'

Section:AddInput({
    Title = 'Name',
    Default = name,

    Callback = function(value)
        name = value
    end,
})

Section:AddButton({
    Title = 'Say hello',
    ButtonText = 'Show',

    Callback = function()
        UI:Notify({
            Title = 'Hello',
            Content = name,
            Duration = 3,
        })
    end,
})

Tab:Select()
```

Open **Home → Playground**, enter a name, press Enter, then click **Show**. A notification displays the name for three seconds. Press **Right Ctrl** to hide or show the window.

**Using a ModuleScript in Studio** · If you placed the library in ReplicatedStorage as a ModuleScript named Shacdn, replace the loader above `local Window` with the following line in a LocalScript. Features that depend on external file or HTTP APIs require separate support.

```lua
local UI = require(game:GetService('ReplicatedStorage'):WaitForChild('Shacdn'))
```

### Object hierarchy

```text
UI
└── Window
    └── Category (Home)
        └── Tab (Playground)
            └── Section (Greeting)
                ├── Input
                └── Button
```

Add the next examples to the same script so `UI`, `Window`, `Tab` and `Section` stay in scope. The first example in each chapter builds on the quickstart. Within a chapter, run related blocks in order.

> [!TIP]
> If `UI` is nil, check the response length before compiling it. An empty response can compile successfully and return nil. If `AddTranslations` is missing, check that you loaded the library URL and received a table.

<a name="layout"></a>

## Window and navigation

`UI:CreateWindow(options)` returns a `Window`. Create a category for related tabs and use sections to group controls inside a tab.

### Window properties

| Property | Type | Description |
| --- | --- | --- |
| `Title`, `Subtitle` | string | Main heading and secondary text |
| `Icon`, `IconSet` | string | Icon name and collection, such as `'Lucide'` |
| `TabIcons` | string | Tab icon presentation, such as `'Tiles'` |
| `Layout` | string | Use `'Single'` or `'Multi'` |
| `Size` | UDim2 | Initial window dimensions |
| `Resizable` | boolean | Allow users to resize the window |
| `Theme`, `Accent` | string | Initial palette and accent name |
| `ToggleKey` | Enum.KeyCode | Show or hide the window |
| `Loading` | boolean | Show placeholders until `Window:SetLoading(false)` |
| `Footer` | table | Footer title, subtitle and masking options |
| `Config` | table or false | Configure persistence or disable it |

### Two-column example

```lua
local Tools = Window:AddCategory({
    Title = 'Tools',
    Icon = 'wrench',
})

local Page = Tools:AddTab({
    Title = 'Preview',
    Layout = 'Multi',
})

local Left = Page:AddSection({
    Title = 'Options',
    Side = 'Left',
})

local Right = Page:AddSection({
    Title = 'Result',
    Side = 'Right',
})

local Result = Right:AddLabel({
    Text = 'Waiting',
})

Left:AddButton({
    Title = 'Preview',
    ButtonText = 'Run',

    Callback = function()
        Result:SetText('Ready')
        Page:SetBadge('1')
    end,
})

Page:Select()
```

Click **Run**. The result changes to Ready and the tab displays a badge. Narrow windows can stack the columns. Use `Side = 'Full'` for a section spanning both columns.

### Window methods

| Method | Description |
| --- | --- |
| `Window:AddCategory(options)` | Create a category. Use Position Bottom to place it below the main list. |
| `Window:AddGroup('Tools')` | Create a group with its own AddTab method. |
| `Window:AddTab(options)` | Add a tab directly. Group can name an existing category. |
| `Window:SelectTab(Tab)` | Open a tab by reference. |
| `Window:SetSidebarCollapsed(true, true)` | Collapse the sidebar. The second argument skips animation. |
| `Window:SetToggleKey(Enum.KeyCode.F4)` | Change the shortcut using an enum item or key name. |
| `Window:SetVisible(false)` | Hide the window. Pass true to show it again. |
| `Window:SetGlass(true)` | Enable the glass effect. |
| `Window:SetTransparency(0.2)` | Set transparency from 0 to 0.8. |
| `Window:SetLoading(false)` | Remove loading placeholders. |
| `Window:GetActiveCount()` | Read the active control count. |
| `Window:Track(resource)` | Release a resource when the window closes. |
| `Window:Destroy('Finished')` | Destroy this window and send a reason to Closing. |

### Category, tab and section methods

| Method | Description |
| --- | --- |
| `Home:AddTab(options)` | Add a tab to this category. |
| `Home:SetCollapsed(true, false)`, `Home:ToggleCollapsed()` | Set or toggle the collapsed state. |
| `Home:SetCompact(true)` | Enable compact mode. |
| `Tab:SetHeader('Title', 'Details')`, `Tab:SetDescription('Details')` | Edit the page heading or its description. |
| `Tab:SetBadge('3')` | Change the tab badge. |
| `Tab:Select()`, `Tab:IsVisible()` | Select a tab or check its visibility. |
| `Tab:SetLayout('Multi')` | Switch between Single and Multi. |
| `Tab:AddSection({ Title = 'Info', Side = 'Full' })` | Create a section on the left, right or full width. |
| `Tab:AddSubpage({ Title = 'Details' })` | Create a nested page. Call Select on the result to open it. |
| `Tab:AddThemeSettings()`, `Tab:AddConfigSettings()` | Add built-in theme or profile controls. |
| `Section:SetDescription('Hint')`, `Section:SetVisible(true)` | Change supporting text or show the section. |
| `Section:SetCollapsed(true, true)`, `Section:ToggleCollapsed()` | Collapse immediately or toggle the current state. |
| `Section:GetContentHeight()`, `Section:SetMinHeight(120)` | Measure content and set the minimum height. |

### Embed and item picker

```lua
local Preview = Tab:AddEmbed({
    Title = 'Preview',
    Description = 'Select a color',
    ImageHeight = 160,
    Image = 'rbxthumb://type=GameIcon&id=' .. game.GameId .. '&w=150&h=150',
})

Section:AddButton({
    Title = 'Color',
    ButtonText = 'Choose',

    Callback = function()
        Window:OpenItemPicker({
            Title = 'Color',
            Display = 'Names',
            Selected = 'blue',
            Groups = {
                {
                    Title = 'Palette',
                    Items = {
                        { Id = 'blue', Name = 'Blue' },
                        { Id = 'mint', Name = 'Mint' },
                    },
                },
            },
            OnSelect = function(item)
                Preview:SetTitle(item.Name)
            end,
        })
    end,
})
```

`Tab:AddEmbed(options)` returns a preview card. Update it with `Preview:SetDescription(text)`, `Preview:SetImage(image, key)` or `Preview:SetItems(items)`. Use `Preview:Set(values)` for multiple changes, `Preview:SetVisible(false)` to hide it and `Preview:Destroy()` to remove it.

<a name="theme"></a>

## Appearance

Register translations before creating controls that use them. The example creates a custom palette and switches to Spanish.

```lua
UI:AddTheme('Ocean', { Primary = Color3.fromRGB(14, 165, 233) }, 'Dark')
UI:SetTheme('Ocean')
UI:AddTranslations(
    'ES',
    { ['Save'] = 'Guardar', ['Settings'] = 'Ajustes' }
)
UI:SetLanguage('ES')

local Settings = Window:AddTab({
    Title = 'Settings',
    Icon = 'settings',
})

Settings:AddThemeSettings()
```

| Method | Description |
| --- | --- |
| `UI:AddTheme(name, colors, base)` | Register a named palette derived from a base theme. |
| `UI:SetTheme(name)`, `UI:RandomTheme('Dark')` | Select a palette or randomize it. |
| `UI:SetAccent(Color3.fromRGB(80, 160, 255))` | Use a Color3 or a named accent. |
| `UI:SetColor('Primary', color)`, `UI:GetColor('Primary')` | Override a token or read its current value. |
| `UI:DefaultColor('Primary')`, `UI:ResetColor('Primary')` | Read the original color or remove an override. |
| `UI:ResetTheme()` | Restore theme defaults. |
| `UI:ExportTheme()`, `UI:ImportTheme(json)` | Export JSON or import it and check the return value. |
| `UI:LoadIcons()`, `UI:Icon('star')` | Prepare the icon set or look up a named icon. |
| `UI:AddTranslations(language, values)` | Register a translation dictionary. |
| `UI:SetLanguage('TH')`, `UI:GetLanguage()` | Switch languages or read the current selection. |

Inspect `UI.Themes`, `UI.Accents`, `UI.ThemeTokens`, `UI.Fonts` and `UI.Features` for available values. `UI.Version` identifies the build and `UI.Windows` lists its windows.

<a name="notifications"></a>

## Feedback

### Confirmation

`Window:Confirm(options)` waits for a choice and returns a boolean. Place it inside a callback so the rest of the interface can finish loading.

```lua
UI:SetNotificationDuration(4)
Section:AddButton({
    Title = 'Reset preview',
    ButtonText = 'Reset',

    Callback = function()
        local accepted = Window:Confirm({
            Title = 'Reset theme?',
            Description = 'Return to default colors',
            ConfirmText = 'Reset',
            CancelText = 'Cancel',
        })
        if accepted then
            UI:ResetTheme()
            UI:Notify({
                Title = 'Theme reset',
                Type = 'Success',
            })
        end
    end,
})
```

### Dialog and toast

`Window:Dialog(options)` accepts a list of buttons and an `OnClose` callback. Save the returned handle to close it with `dialog.Close()`.

```lua
local toast = UI:Toast({
    Title = 'Preparing',
    Duration = 8,
})

Window:Dialog({
    Title = 'Choose a view',
    Buttons = {
        { Title = 'Cancel', Cancel = true },
        {
            Title = 'Open',
            Callback = function()
                Tab:Select()
            end,
        },
    },
    OnClose = function(index)
        toast:Update({ Title = 'Closed', Description = tostring(index) })
    end,
})
```

`UI:Notify(options)` is an alias for `UI:Toast(options)`. Use `Title`, `Content` or `Description`, `Type` and `Duration`. Set the default duration in seconds with `UI:SetNotificationDuration(seconds)`. Call `toast.Close()` to dismiss a toast early.

### Promise

`UI:Promise(task, options)` displays progress and then the result. To test the error message, replace the return statement with `error('Test')`.

```lua
UI:Promise(function()
    task.wait(0.5)
    return 'Ready'
end, {
    Loading = 'Preparing',
    Success = function(result)
        return result
    end,
    Error = function(err)
        return tostring(err)
    end,
})
```

<a name="controls"></a>

## Component reference

| Component | Value type | Example |
| --- | --- | --- |
| [Toggle](#toggle) | boolean | Enable audio |
| [Slider](#slider) | number | Set volume |
| [Input](#input) | string | Name a preset |
| [Dropdown](#dropdown) | string or array | Select a mode or multiple channels |
| [Button](#button) | callback | Read or change settings |
| [Label](#label), [Paragraph](#paragraph), [Badge](#badge) | string | Display text and status |
| [ColorPicker](#colorpicker) | Color3 | Pick a tint |
| [Keybind](#keybind) | Enum.KeyCode | Assign a shortcut |
| [PriorityList](#prioritylist) | array | Reorder channels |
| [Row](#row) | inline controls | Combine fields on one line |
| [CTA](#cta), [Canvas](#canvas), [LoadoutCard](#loadoutcard) | component handles | Add an action, custom content or a loadout |

### Common properties

| Property | Type | Description |
| --- | --- | --- |
| `Title` | string | Visible control name |
| `Description` | string | Supporting text where supported |
| `Flag` | string | Unique key for a stored value |
| `Default` | component value | Starting value for a new control |
| `Callback` | function | Handles the user action or new value |
| `Options` | array | Choices for a dropdown or priority list |
| `Min`, `Max`, `Step` | number | Slider bounds and increment |
| `Multi` | boolean | Return an array of selected dropdown values |

### Build an audio settings panel with Shacdn

Create a `Section` in your tab, then paste the examples in order. Move the volume slider and click **Show current settings** to see the values in the console. These controls store settings in the UI. To change the actual sound, connect each `Callback` to your game's audio system.

#### 1. Add a toggle, a slider, and a preset name

Give each control a unique `Flag` within the window. Use `Default` for the initial value and `Callback` to handle changes.

<a name="toggle"></a>

**Section:AddToggle**

```lua
local sound = Section:AddToggle({
    Title = 'Sound enabled',
    Flag = 'AudioEnabled',
    Default = true,

    Callback = function(enabled)
        print('Sound enabled', enabled)
    end,
})
```

<a name="slider"></a>

**Section:AddSlider**

```lua
local volume = Section:AddSlider({
    Title = 'Volume',
    Flag = 'AudioVolume',
    Min = 0,
    Max = 100,
    Step = 5,
    Default = 50,
    Suffix = '%',

    Callback = function(percent)
        print('Volume', percent)
    end,
})
```

<a name="input"></a>

**Section:AddInput**

```lua
local preset = Section:AddInput({
    Title = 'Preset name',
    Flag = 'AudioPreset',
    Default = 'First preset',
    Placeholder = 'Enter a name',
})
```

#### 2. Choose one or more options

The mode dropdown returns a single name. A dropdown with `Multi = true` returns a table of names even when only one item is selected. Use `Max` to limit the selection.

<a name="dropdown"></a>

**Section:AddDropdown**

```lua
local mode = Section:AddDropdown({
    Title = 'Mode',
    Flag = 'AudioMode',
    Options = { 'Normal', 'Night' },
    Default = 'Normal',
})
```

```lua
local channels = Section:AddDropdown({
    Title = 'Channels',
    Flag = 'AudioChannels',
    Options = { 'Music', 'Effects', 'Dialogue' },
    Multi = true,
    Max = 2,
    Default = { 'Music' },

    Callback = function(names)
        print(table.concat(names, ', '))
    end,
})
```

#### 3. Read and change settings with buttons

Call `Get()` on a control to read its value. If you only have the flag name, use `Window:GetFlag('AudioVolume', 50)`. The second argument supplies a fallback value.

<a name="button"></a>

**Section:AddButton**

```lua
Section:AddButton({
    Title = 'Show current settings',

    Callback = function()
        print(preset:Get(), sound:Get(), volume:Get(), mode:Get())
        print('Channels', table.concat(channels:Get(), ', '))
    end,
})
```

```lua
Section:AddButton({
    Title = 'Apply night settings',

    Callback = function()
        mode:Set('Night')
        volume:Set(20)
        channels:Set({ 'Dialogue' })
    end,
})
```

Use `volume:Set(20, true)` to change the volume without firing its callback. To replace the choices in the existing dropdown, call `mode:SetOptions({ 'Normal', 'Night', 'Cinema' })`.

#### 4. Update text and badges

<a name="label"></a>

**Section:AddLabel**

```lua
local label = Section:AddLabel({
    Text = 'Audio preview',
    Muted = true,
})
```

<a name="paragraph"></a>

**Section:AddParagraph**

```lua
local help = Section:AddParagraph({
    Title = 'Instructions',
    Content = 'Click the button to preview your settings',
})
```

<a name="badge"></a>

**Section:AddBadge**

```lua
local badge = Section:AddBadge({
    Title = 'Audio',
    Badges = { { Text = 'Ready', Variant = 'Outline' }, { Text = '50%' } },
})
```

```lua
local play = Section:AddButton({
    Title = 'Preview',
    ButtonText = 'Play',
    Icon = 'play',

    Callback = function()
        label:SetText(preset:Get())
        help:SetContent('Selected mode: ' .. mode:Get())
        badge:SetText(volume:Get() .. '%', 2)
        UI:Notify({
            Title = 'Test',
            Content = preset:Get(),
            Duration = 2,
        })
    end,
})

play:SetButtonText('Test')
badge:SetVariant('Secondary', 1)
```

For labels, `SetText` is an alias for `SetTitle`. For paragraphs, `SetContent` is an alias for `SetDescription`. Badge and button indices start at 1. Omit the index to update the first item.

#### 5. Pick a color and bind a key

<a name="colorpicker"></a>

**Section:AddColorPicker**

```lua
local tint = Section:AddColorPicker({
    Title = 'Preview color',
    Flag = 'AudioTint',
    Default = Color3.fromRGB(80, 160, 255),
    Transparency = 0.2,
    Live = true,

    Callback = function(color, alpha)
        print(color, alpha)
    end,
})

tint:Set('#22c55e', 0.4, true)
local color, transparency = tint:Get()
print(color, transparency)
```

<a name="keybind"></a>

**Section:AddKeybind**

```lua
local key = Section:AddKeybind({
    Title = 'Toggle sound',
    Flag = 'AudioKey',
    Mode = 'Press',
    Default = Enum.KeyCode.F,

    Callback = function()
        sound:Set(not sound:Get())
    end,
})

Window:Track(key.Released:Connect(function()
    print('Key released')
end))
```

- The color picker supports `Set(color, transparency, silent)` and `Reset()`. Transparency ranges from 0 (opaque) to 1 (fully transparent).
- Keybind modes include `Press`, `Hold`, and `Toggle`. Use `Get()`, `Set(Enum.KeyCode.J)`, `Clear()`, or `Reset()` to manage the binding. Listen to `Pressed` and `Released` separately to handle key down and key up.

#### 6. Let users drag channels into priority order

<a name="prioritylist"></a>

**Section:AddPriorityList**

```lua
local priority = Section:AddPriorityList({
    Title = 'Channel priority',
    Flag = 'AudioPriority',
    Options = {
        { Text = 'Music', Icon = 'music' },
        'Dialogue',
        'Effects',
    },
    Cap = { Min = 0, Max = 5, Default = 2, Prefix = '×' },

    Callback = function(entries)
        for rank, entry in ipairs(entries) do
            print(rank, entry.Name, entry.Cap)
        end
    end,
})

print(priority:GetRank('Music'), priority:GetCap('Music'))
```

Use `GetOrder()` for the ordered names or `Get()` for names and caps. Restore saved entries with `Set(entries, silent)`, replace the choices with `SetOptions(options)`, and collapse the list with `SetCollapsed(true)`. Set `Search = true` to show the search field and `Placeholder` to customize its hint.

#### 7. Put several controls in one row

Rows use short method names such as `row:Toggle`. Set the initial value with `Value`. To store an inline control's value under a flag, call `Window:SetFlag` in its callback.

<a name="row"></a>

**Section:AddRow**

```lua
local row = Section:AddRow({
    Title = 'Repeat',
})

local hint = row:Label({ Text = 'Off' })

row:Toggle({
    Value = false,
    Callback = function(on)
        hint:SetText(on and 'On' or 'Off')
        Window:SetFlag('AudioRepeat', on)
    end,
})
local times = row:Stepper({ Value = 2, Min = 1, Max = 10, Step = 1 })

row:Button({
    Title = 'Read',
    Callback = function()
        print(times:Get())
    end,
})
```

```lua
local edit = Section:AddRow({
    Title = 'Edit preset',
})

local name = edit:Input({ Value = 'First preset', Width = 120 })

edit:Dropdown({ Value = 'A', Options = { 'A', 'B' }, Width = 90 })
edit:Keybind({
    Value = Enum.KeyCode.K,
    Callback = function(k)
        print(k)
    end,
})
```

Inline value controls support `Get()`, `Set(value, silent)`, and `SetLocked(bool)`. Dropdowns also have `SetOptions()`. Call `name:Focus()` to focus the input. Labels support `Get()` and `SetText()`, and buttons support `SetTitle()`. Use `row:SetLocked(true)` to lock the entire row.

#### 8. Add an action, a canvas, and a loadout card

<a name="cta"></a>

**Section:AddCTA**

```lua
local action = Section:AddCTA({
    Title = 'Restore color',
    Icon = 'palette',
    ActionIcon = 'rotate-ccw',

    Callback = function()
        tint:Reset()
    end,
})

action:SetTitle('Reset color')
```

<a name="canvas"></a>

**Section:AddCanvas**

```lua
local canvas = Section:AddCanvas({
    Height = 80,
})

local swatch = Instance.new('Frame')
swatch.Size = UDim2.fromScale(1, 1)
swatch.BackgroundColor3 = color
swatch.BackgroundTransparency = transparency
swatch.Parent = canvas.Content
canvas:SetHeight(96)
```

<a name="loadoutcard"></a>

**Section:AddLoadoutCard**

```lua
local card = Section:AddLoadoutCard({
    OnFighter = function()
        print('Select fighter')
    end,
    OnGear = function(slot)
        print('Select gear for slot', slot)
    end,
})

card:Set({ Name = 'Preview', Level = 10, Image = '' }, {
    { Image = '' },
    { Image = '' },
})
```

Set `Image` to `rbxassetid://` followed by the image ID. Call `card:Set()` to clear the card. The canvas exposes its outer frame as `Instance`. Parent your own UI objects to `Content`.

#### Common options

| Method | Additional options |
| --- | --- |
| `AddToggle` | Set `Confirm = true` to ask for confirmation before enabling the toggle. |
| `AddSlider` | Set `Bar = false, Steppers = true` to show minus and plus buttons in place of the slider bar. |
| `AddInput` | Use `Numeric`, `Min`, `Max`, and `Step` for numbers. Other options include `Live`, `Clearable`, and `Button = { Title = 'Submit', Callback = print }`. |
| `AddDropdown` | Include `{ Title = 'Special', Icon = 'star', Locked = true }` in `Options` to disable that item. |
| `AddButton` | Create multiple buttons with `Buttons = { { Title = 'A', Callback = print }, { Title = 'B', Callback = print } }`. Rename the second with `SetButtonText('New', 2)`. |

Standard controls expose their underlying `Instance`. Use `SetVisible(false)` to hide a control, `SetLocked(true)` to disable editing, and `Destroy()` to remove it. Where available, update titles and descriptions with `SetTitle()` and `SetDescription()`. For controls with a `Changed` signal, track the connection with `Window:Track(volume.Changed:Connect(print))`.

[Back to top](#shacdn-ui)

<a name="tables"></a>

## Build a queue with a live count

Start with the `Window`, `Tab`, and `Section` from the [getting started guide](#start). Run the example, click a column header to sort, then select a row and click **Remove selected**. The counter updates as the row disappears.

```lua
local rows = {
    { Name = 'Horn Charm', Amount = 2 },
    { Name = 'Wisteria Ward', Amount = 1 },
}

local summary = Tab:AddStatus({
    Title = 'Crafting queue',
    Status = 'Active',
    Items = { { Label = 'Entries', Value = #rows } },
})

local queue = Section:AddTable({
    Columns = {
        { Title = 'Item', Key = 'Name', Grow = 2 },
        { Title = 'Quantity', Key = 'Amount', Width = 90, Align = 'Center' },
    },
    Rows = rows,
    Sortable = true,
    Selectable = true,
    Empty = 'Queue is empty',
})

local function updateSummary()
    local count = #queue:GetRows()
    summary:SetValue(1, count)
    summary:SetActive(count > 0)
end

Section:AddButton({
    Title = 'Remove selected',

    Callback = function()
        if not queue.Selected then
            return
        end
        queue:RemoveRow(queue.Selected)
        updateSummary()
    end,
})
```

Each column’s `Key` must match a field in the row. Its `Title` is the heading people see. Create the table on a section and the status card on a tab. In `SetValue(1, count)`, 1 identifies the first entry in `Items`. The counter starts at 2 because the three items occupy two rows.

### Add rows after the window opens

Append this button to the example. Each click adds one row and updates the count.

```lua
Section:AddButton({
    Title = 'Add Horn Charm',

    Callback = function()
        queue:AddRow({
            Name = 'Horn Charm',
            Amount = 1,
        })
        updateSummary()
    end,
})
```

Call `queue:SetRows(newRows)` to replace the entire list or `queue:Clear()` to empty it. Call `updateSummary()` after either operation.

### Data tables · Section:AddTable

| Option | Purpose |
| --- | --- |
| `Columns`, `Rows` | Define the columns and initial data. When headings match the keys, use a list such as `{ 'Name', 'Amount' }`. |
| `Key`, `Title`, `Width`, `Grow`, `Align` | Set these per column. Use `Width` for a fixed pixel width or `Grow` to share available space proportionally. Choose `Left`, `Center`, or `Right` for alignment. |
| `Header`, `Sortable`, `Selectable` | Set `Header = false` to hide the header. Set `Sortable = false` on the table or one column to disable sorting. Enable row selection with `Selectable = true`. |
| `RowHeight`, `MaxHeight`, `Compact` | Set row height, cap the table height, or reduce spacing. |
| `Empty`, `EmptyIcon`, `Caption`, `Footer` | Choose an empty message and icon, add a caption, or supply a footer row using the column keys. |

#### Format cells and listen for events

Use `Text` for the displayed value and `Sort` for the sort key. A cell can display “12 items” while sorting by the number 12. Cells also accept `Icon`, `Tint`, `Color`, `Muted`, `Bold`, and `Badge`. This example replaces the rows and sorts by quantity, highest first.

```lua
Window:Track(queue.RowClicked:Connect(function(index, row)
    print('Clicked row', index, row.Name)
end))
Window:Track(queue.SelectionChanged:Connect(function(index, row)
    print('Selected', row and row.Name or 'No selection')
end))

queue:SetRows({
    { Name = 'Horn Charm', Amount = { Text = '2 items', Sort = 2 } },
    {
        Name = 'Wisteria Ward',
        Amount = { Text = '12 items', Sort = 12, Bold = true },
    },
})

queue:Sort(2, true)
queue:SetCaption(
    'Click a column heading to sort'
)
queue:SetFooter({ Name = 'Total', Amount = '14 items' })
updateSummary()
```

| Method | Behavior |
| --- | --- |
| `queue:GetRows()` | Returns a shallow copy of the list. Nested tables are shared. |
| `queue:SetRows(rows)`, `queue:Clear()` | Replace or clear the rows and reset the selection. |
| `queue:AddRow(row)`, `queue:RemoveRow(index)` | Append a row or remove it by its one-based data index. |
| `queue:Sort(column, descending)` | Pass a one-based column number. Use `true` for descending order. |
| `queue:Select(index)`, `queue:Select(nil)` | Select a data index or clear the selection. Read `queue.Selected` for the source index even after sorting. |
| `queue:SetCaption(text)`, `queue:SetFooter(row)` | Update the caption or footer. Recalculate totals yourself when rows change. |
| `queue:SetVisible(false)`, `queue:Destroy()` | Hide the table temporarily or remove it from the page. |

### Status cards · Tab:AddStatus

Set `Title`, `Description`, and either `Icon` or `Image`. Style the title with `TitleColor` and `TitleRichText`. Each entry in `Items` accepts `Label`, `Value`, and `Icon`. Adjust the layout with `MaxColumns`, `StatIconSize`, and `StatIconBackgroundTransparency`.

```lua
local delivery = Tab:AddStatus({
    Title = 'Delivery',
    Description = 'Click the eye to hide the table',
    Status = 'In transit',
    Active = true,
    TitleActionIcon = 'eye',
    OnTitleAction = function(card)
        queue:SetVisible(false)
        card:SetDescription('Table hidden')
        card:SetTitleActionIcon('eye-off')
    end,
    Items = { { Label = 'Delivered', Value = '0/3', Icon = 'gift' } },
})

delivery:SetValue(1, '1/3')
delivery:SetStatus('Paused', false)
```

- Change the heading and description with `SetTitle(text)` and `SetDescription(text)`. Use `SetTitleActionIcon(icon)` to change the icon on a button created with `OnTitleAction`.
- Use `SetStatus(text, active)` for custom labels and pass an explicit boolean to control the color. `SetActive(true)` and `SetActive(false)` reset the label to Active or Inactive. Read the result through `delivery.Status` and `delivery.Active`.
- Rebuild all entries with `SetItems(items)` or update one with `SetValue(index, value)`.
- Use `SetVisible(true)` to show a hidden card and `Destroy()` to remove it.

### Inline controls · Section:AddRow

Use `Section:AddRow` to place controls side by side. To append data to a table, use `queue:AddRow`. Inline fields take their initial setting from `Value`. Call `Window:SetFlag` in the callback to store the value in the window.

```lua
local row = Section:AddRow({
    Title = 'Quantity',
    Description = 'Choose a quantity and click Add',
})

local amount = row:Stepper({ Value = 1, Min = 1, Max = 99, Step = 1 })

local add = row:Button({
    Title = 'Add',
    Icon = 'plus',

    Callback = function()
        queue:AddRow({
            Name = 'Horn Charm',
            Amount = amount:Get(),
        })
        updateSummary()
    end,
})

local prefs = Section:AddRow({
    Title = 'Notifications',
})

local label = prefs:Label({ Text = 'Off' })

local enabled = prefs:Toggle({
    Value = false,

    Callback = function(value)
        label:SetText(value and 'On' or 'Off')
        Window:SetFlag('NotifyEnabled', value)
    end,
})
```

| Field | Options and methods |
| --- | --- |
| `row:Label({ Text = 'Ready' })` | Set `Color`, read the text with `Get()`, and change it with `SetText(text)`. |
| `row:Button({ Title = 'Send' })` | Accepts `Icon`, `Variant`, `Size`, and `Callback`. Use `SetTitle(text)` and `SetLocked(bool)` to update the button. |
| `row:Toggle({ Value = true })` | Takes a boolean value. |
| `row:Dropdown({ Options = { 'A', 'B' }, Value = 'A' })` | Accepts `Width` and `Multi`. For multiple selections, pass a list of values. Replace choices with `SetOptions(options)`. |
| `row:Input({ Value = '', Placeholder = 'Name' })` | Accepts `Width`, `Numeric`, and `Live`. Call `Focus()` to start typing. |
| `row:Stepper({ Value = 1, Step = 1 })` | Accepts `Min`, `Max`, `Suffix`, and `Field`. |
| `row:Keybind({ Value = Enum.KeyCode.K })` | The callback receives the selected key. |

Toggle, Dropdown, Input, Stepper, and Keybind support `Callback`, `Get()`, `Set(value)`, and `SetLocked(bool)`. Use `Set(value, true)` to skip the callback. To change the whole row, use `row:SetTitle(text)`, `row:SetDescription(text)`, `row:SetLocked(bool)`, `row:SetVisible(bool)`, or `row:Destroy()`.

[Back to top](#shacdn-ui)

<a name="state"></a>

## State and events

Give each control a unique, stable `Flag`. This example binds a toggle to a Lua table and adds a button that reads the current value.

```lua
local state = {}

local music = Section:AddToggle({
    Title = 'Music',
    Flag = 'GuideMusic',
    Default = false,
})

local unbind = Window:BindState(state, {
    GuideMusic = 'enabled',
}, function(current)
    print('Music', current.enabled)
end)

Window:Track(unbind)
Window:Track(music.Changed:Connect(function(value)
    print('Changed', value)
end))
Section:AddButton({
    Title = 'Read state',

    Callback = function()
        Window:SyncState()
        print(state.enabled, Window:GetFlag('GuideMusic', false))
    end,
})
```

| Method | Behavior |
| --- | --- |
| `Window:GetFlag(name, fallback)` | Read a flag or return the fallback if the flag is missing. |
| `Window:SetFlag(name, value)` | Store the flag value. To update the control on screen, call `music:Set(true)`. |
| `Window:Call(music, 'Set', true, true)` | Call a method through the window. Arguments follow the method name. |
| `Window:BindState(state, fields, callback)` | Map flags to table keys. The return value is a function that removes the binding. To convert a value, replace the key string with `{ Key = 'volume', Transform = tonumber }`. |
| `Window:SyncState()` | Refresh the bound tables. |
| `Window:ApplyConfigs(true)` | Silently apply startup `Configs` to pending controls. |
| `Window:RegisterData('Score', 0, print)` | Requires `Config`. Store the returned profile data object in `data`, read `data.Value`, and write with `data:Set(10)`. |
| `Window:SaveProfile('Practice')`, `Window:LoadProfile('Practice')` | Save and restore a group of settings. See [Configuration](#config). |

### Listen for events and clean up

```lua
Window:Track(Window.VisibilityChanged:Connect(function(visible)
    print('Visible', visible)
end))
Window:Track(Window.Closing:Once(function(reason)
    print('Closing', reason)
end))
UI:OnCleanup(function()
    print('Session ended')
end)
```

Use `signal:Connect(fn)` to receive every event or `signal:Once(fn)` for the next event only. Disconnect manually with `connection:Disconnect()` or let `Window:Track(connection)` handle cleanup. Use `signal:Wait()` when the current task can pause until the next event. For signals you own, `signal:Fire(...)` sends values and `signal:DisconnectAll()` removes every listener. Avoid clearing listeners on library signals.

Track a resource across the session with `UI:Track(resource)`. Register cleanup work with `UI:OnCleanup(fn)`. Call `UI:Unload()` when you are done with all windows.

[Back to top](#shacdn-ui)

<a name="config"></a>

## Saving preferences with Config

These examples use `UI`, `Window`, `Tab` and `Section` from the [getting started guide](#start). Add each snippet after you create the section.

### 1. Enable saving

In the options table for `UI:CreateWindow`, set `Config = { Folder = 'Shacdn Demo', File = 'demo', AutoSave = true }` once. If the table already contains `Config = false`, replace that entry.

### 2. Connect a button to a toggle

A `Flag` identifies a saved value. Give each control a unique flag and keep it stable when you rename the control.

```lua
local sound = Section:AddToggle({
    Title = 'Notification sound',
    Flag = 'DemoSound',
    Default = true,
})

Window:Track(sound.Changed:Connect(function(enabled)
    print('Notification sound', enabled)
end))

Section:AddButton({
    Title = 'Toggle sound',

    Callback = function()
        local enabled = Window:GetFlag('DemoSound', true)
        Window:SetFlag('DemoSound', not enabled)
    end,
})
```

Click **Toggle sound** and watch the switch change. `Window:GetFlag('DemoSound', true)` returns the fallback only when no value exists. A saved `false` keeps sound off.

### 3. Save and load a profile

```lua
Section:AddButton({
    Title = 'Save example',

    Callback = function()
        if not Window:SaveProfile('Practice') then
            warn('Could not save Practice')
        end
    end,
})

Section:AddButton({
    Title = 'Load example',

    Callback = function()
        if not Window:LoadProfile('Practice') then
            warn('Could not load Practice')
        end
    end,
})
```

For this test, set `AutoSave` to `false` and run the script again. Otherwise, changing the toggle may overwrite your saved profile. Turn sound off, save, turn it on, then load. The toggle should switch off again. Loading applies the entire profile and makes it active.

To add the built-in profile manager, call `Tab:AddConfigSettings()` on your settings tab.

If saving fails, check that your environment provides `writefile`, `readfile`, `isfile`, `makefolder` and `isfolder`. With Config enabled, run `print(Window.Config:Path())` to check the file path.

### 4. Hide the window or release resources

The first example uses `Window:Track` to disconnect the listener when the window is destroyed. Use `Window:SetVisible(false)` to hide the window and `Window:SetVisible(true)` to show it again. Call `UI:Unload()` when you are finished with the entire UI.

```lua
Section:AddButton({
    Title = 'Close UI',
    Confirm = true,

    Callback = function()
        UI:Unload()
    end,
})
```

### 5. Window.Config reference

Use `Window:LoadProfile(name)` to update the controls. Use `Window.Config:ReadProfile(name)` to inspect the saved data first.

```lua
local store = Window.Config
if not store then
    warn('Enable Config first')
    return
end
local name = store.CleanName('Practice')
print(store:ProfileFolder(), store:Path())
print(store:Get('DemoSound'), store:GetAutoload())
for _, profile in ipairs(store:ListProfiles()) do
    print(profile, store:ProfileDates(profile))
end
```

| Method | Purpose |
| --- | --- |
| `Get(key)`, `Set(key, value)` | Read and write values in memory. Separate nested keys with dots. |
| `Load()`, `Save()`, `SaveSoon()` | Load the store, save immediately or schedule a save. |
| `Path()`, `ProfileFolder()`, `AutoloadPath()` | Locate the file, profile folder and autoload data. This version stores autoload settings in the same file. |
| `ListProfiles()`, `ProfileDates(name)`, `ReadProfile(name)` | List profiles, check dates or read a profile. |
| `SaveProfile(name)`, `DeleteProfile(name)` | Save and activate a profile or delete the named profile. |
| `GetAutoload()`, `SetAutoload(name)` | Read or choose the startup profile. Pass `nil` to clear the selection. |
| `LegacyAutoload()`, `ResolveProfile(identifier)` | Read legacy startup settings or resolve a profile name and import older data when available. |
| `DataPath(category, name)`, `ListData(category)` | Get a JSON path or list entries in a category. |
| `WriteData(category, name, value)`, `ReadData(category, name)` | Store separate data by category. Try `store:WriteData('Notes', 'Today', { Count = 2 })`. |
| `ImportData(category, name, legacyPath)`, `DeleteData(category, name)` | Import from an older path or delete one entry. |

Call `store.CleanName(name)` with a dot to sanitize a profile name. Set `AutoSaveProfile = true` to select a startup profile on save when none is set.

[Back to top](#shacdn-ui)

<a name="features"></a>

## Built-in features

### 1. Overview and universal settings

Add each feature once per window. This example puts them on separate tabs so you can try them independently.

```lua
local overviewTab = Window:AddTab({
    Title = 'Overview',
})

local overview = UI:AddOverview(overviewTab, { GameName = 'Demo' })

local settingsTab = Window:AddTab({
    Title = 'Settings',
})

local settings = UI:AddUniversalSettings(settingsTab, {
    CanTeleport = function()
        return false
    end,
    Support = {
        {
            Title = 'Help',
            Description = 'Read the guide',
            Icon = 'book',

            Callback = function()
                print('Open the guide')
            end,
        },
    },
})
```

- Overview accepts an optional `GetLicense()` callback. Return a table with `authenticated`, `seconds_left`, `is_premium`, `is_freemium` and `total_executions` from your license service.
- `Support` accepts a list of buttons. Each can include an `ActionIcon`. Use `CanTeleport()` to check whether the player can travel.
- Call `overview:Destroy()` or `settings:Destroy()` to stop updates.

### 2. Logs and statistics

Use `UI:CreateLogs(options)` for a logger alone or `UI:AddLogs(tab, options)` to include visible controls. Choose one per report.

```lua
local logger = UI:CreateLogs({
    Enabled = false,
    Interval = 60,
    Default = { 'Session' },
    Providers = {
        Session = function()
            return { Level = 7 }
        end,
    },
    Status = 'Online',
    OnResult = function(ok, err)
        print(ok, err)
    end,
})

Window:Track(function()
    logger:Destroy()
end)
```

- `UI:LogOptions(options)` prepares game-specific options. `Game = 'Anime Vanguard'` supports built-in `Presets`. Map each name in `Providers` to a function returning data.
- `logger:SetPresets(names)` selects data sources. `logger:SetEnabled(true)` starts periodic reports with a minimum interval of 30 seconds. `Status` accepts a string or function. `OnResult(ok, err)` receives the outcome of scheduled reports.
- `logger:Publish()` sends selected data when enabled. `logger:Send(status, description, fields)` sends directly. Both require `SNS_SEND_LOG` and can send data to an external service.
- In `AddLogs`, use separate `PresetFlag` and `EnabledFlag` keys for the selection and toggle.

#### Test the stats webhook locally

```lua
local statsTab = Window:AddTab({
    Title = 'Stats',
})

local reporter = UI:AddStatsWebhook(statsTab, {
    GameName = 'Demo',
    MoneyLabel = 'Coins',
    GetStats = function()
        return { Level = 7, EXP = 200, Money = 500, Gems = 30 }
    end,
    CanSend = function()
        return true
    end,
    Send = function(payload)
        print(payload.embeds[1].title)
        return true
    end,
})
```

`GetStats` is required. The example prints the title locally. Click **Send stats now** or call `reporter:SendNow(true)` for a manual test. `SendNow(false)` checks the toggle first. Call `reporter:Destroy()` to stop reporting.

### 3. Retry a failed teleport

```lua
local recovery = UI:AddTeleportRecovery(Tab, {
    LobbyPlaceId = game.PlaceId,
    Default = false,
    Flag = 'RetryLobby',
    CanRetry = function()
        return game:IsLoaded()
    end,
})
```

This example uses the current place as the destination and starts with retries off. Set `LobbyPlaceId` to the numeric ID of your lobby before enabling retries. Use `CanRetry()` to decide when another attempt is allowed and `recovery:Destroy()` to stop monitoring.

[Back to top](#shacdn-ui)

## Development

Edit [the modules](src) and run `node build.mjs --check --test` from the library directory to verify the bundle and run the [tests](tests).
