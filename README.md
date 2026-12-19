# Shacdn UI

| บท | สิ่งที่ทำได้ |
| --- | --- |
| [01 เริ่มต้น](#start) | โหลดไลบรารี สร้างหน้าต่างแรก และแก้ปัญหาโหลดไฟล์ว่าง |
| [02 Layout](#layout) | Window, Category, Tab, Section, Embed และ Item Picker |
| [03 Theme](#theme) | สร้างชุดสี เปลี่ยนไอคอน และเพิ่มคำแปล |
| [04 Notifications](#notifications) | Toast, Promise, Dialog และ Confirm |
| [05 Controls](#controls) | Toggle, Slider, Input, Dropdown, Keybind, Priority และคอนโทรลอื่น ๆ |
| [06 Tables](#tables) | ตารางคิว การเรียงข้อมูล Status และ Row |
| [07 State](#state) | Flags, BindState, Signals และการล้างทรัพยากร |
| [08 Config](#config) | บันทึกและโหลดโปรไฟล์ จัดการข้อมูล |
| [09 Features](#features) | Overview, Universal Settings, Logs, Stats Webhook และ Teleport Recovery |

> [!TIP]
> **Shacdn.lua** คือไลบรารีที่คืนค่า `UI` ส่วน **Shacdn Example.lua** สร้างหน้าสาธิตและคืนค่า `Window` หากต้องการสร้าง UI ของตัวเอง ให้เริ่มจาก Quickstart ด้านล่าง

> [!NOTE]
> ตรวจสอบซอร์สก่อนเรียกใช้โค้ดจาก URL ภายนอก ตัวอย่างออนไลน์ขึ้นกับความสามารถของสภาพแวดล้อมที่ใช้รัน การบันทึกลงดิสก์และการส่ง Webhook ต้องมี API ที่เกี่ยวข้อง

---

<a name="start"></a>

## เริ่มใช้ Shacdn

ลองสร้างหน้าต่างที่รับชื่อแล้วแสดงคำทักทาย ใช้เวลาทดลองแค่เปลี่ยนชื่อหนึ่งครั้งกับกดปุ่มหนึ่งครั้ง

### สร้างหน้าต่างแรก

คัดลอกทั้งบล็อกไปรันในสภาพแวดล้อม Luau ที่รองรับ `game:HttpGet` และ `loadstring` ตัวอย่างนี้ใช้ลิงก์ไลบรารีโดยตรง หากใช้ Roblox Studio ให้สร้าง ModuleScript ชื่อ Shacdn จากไฟล์ Shacdn.lua ใน ReplicatedStorage แล้วใช้ `local UI = require(game:GetService("ReplicatedStorage"):WaitForChild("Shacdn"))` ใน LocalScript แทนช่วงโหลดก่อน `local Window` ส่วนที่เรียก API เฉพาะตัวรันอาจใช้ไม่ได้ใน Studio
คัดลอกทั้งบล็อกไปรันในสภาพแวดล้อม Luau ที่รองรับ `game:HttpGet` และ `loadstring` ตัวอย่างนี้ใช้ลิงก์ไลบรารีโดยตรง หากใช้ Roblox Studio ให้สร้าง ModuleScript ชื่อ Shacdn จากไฟล์ Shacdn.lua ใน ReplicatedStorage แล้วใช้ `local UI = require(game:GetService('ReplicatedStorage'):WaitForChild('Shacdn'))` ใน LocalScript แทนช่วงโหลดก่อน `local Window` ส่วนที่เรียก API เฉพาะตัวรันอาจใช้ไม่ได้ใน Studio

```lua
local url = "https://shinoservice.shop/raw/Shacdn-ca902584-b4f8-4439-b4a8-a54ea7293cdf.lua"
local source = game:HttpGet(url)
assert(type(source) == "string" and source:find("%S"), "Shacdn download empty")
local loadUI = assert(loadstring(source))
local UI = loadUI()
assert(type(UI) == "table" and type(UI.CreateWindow) == "function", "Invalid Shacdn library")
local UI = loadstring(game:HttpGet('https://shinoservice.shop/raw/Shacdn-ca902584-b4f8-4439-b4a8-a54ea7293cdf.lua?t=' .. os.time()))()

local Window = UI:CreateWindow({
    Title = "My first UI",
    Icon = "layers",
    Theme = "Dark",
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
local Home = Window:AddCategory({ Title = "Home", Icon = "house" })
local Tab = Home:AddTab({ Title = "Playground", Icon = "blocks" })
local Section = Tab:AddSection({ Title = "Greeting", Icon = "message-circle" })
local Home = Window:AddCategory({ Title = 'Home', Icon = 'house' })
local Tab = Home:AddTab({ Title = 'Playground', Icon = 'blocks' })
local Section = Tab:AddSection({ Title = 'Greeting', Icon = 'message-circle' })

local name = "Shino"
local name = 'Shino'
Section:AddInput({
    Title = "Name",
    Title = 'Name',
    Default = name,
    Callback = function(value)
        name = value
    end,
})
Section:AddButton({
    Title = "Say hello",
    ButtonText = "Show",
    Title = 'Say hello',
    ButtonText = 'Show',
    Callback = function()
        UI:Notify({ Title = "Hello", Content = name, Duration = 3 })
        UI:Notify({ Title = 'Hello', Content = name, Duration = 3 })
    end,
})
Tab:Select()
```

เปิด **Home → Playground** พิมพ์ชื่อในช่อง **Name** กด Enter แล้วกด **Show** ชื่อที่กรอกควรปรากฏในข้อความ Hello เป็นเวลา 3 วินาที กด Right Ctrl เพื่อซ่อนหรือแสดงหน้าต่าง

### อ่านโค้ดทีละส่วน

- `UI` คือไลบรารีที่ใช้สร้างหน้าต่างและส่งข้อความแจ้งเตือน
- `Window` คือหน้าต่างหลัก มีหมวด `Home` ในแถบด้านข้าง
- `Tab` คือหน้าที่เปิดเมื่อเลือก Playground แต่ละหน้ามีหลาย Section ได้
- `Section` รวมช่องกรอกและปุ่มไว้ด้วยกัน เมื่อช่องกรอกเรียก `Callback` ค่าใหม่จะถูกเก็บใน `name` ปุ่มอ่านค่านั้นตอนกด

### ลองเพิ่มปุ่มเอง

วางต่อท้ายตัวอย่างแรกในสคริปต์เดียวกัน ตัวแปร `Section` และ `UI` จะยังใช้ได้ ลองเปลี่ยน `Duration` เป็น 5 แล้วสังเกตระยะเวลาแสดงข้อความ

```lua
Section:AddButton({
    Title = "Test",
    ButtonText = "Click",
    Title = 'Test',
    ButtonText = 'Click',
    Callback = function()
        UI:Notify({ Title = "Shacdn", Content = "Ready", Duration = 2 })
        UI:Notify({ Title = 'Shacdn', Content = 'Ready', Duration = 2 })
    end,
})
```

### ถ้าหน้าต่างไม่ขึ้น

- **Shacdn download empty** หมายถึงดาวน์โหลดแล้วได้ข้อความว่าง ตรวจขนาดข้อมูลด้วย `print(#source)` ก่อนบรรทัดตรวจสอบ อย่ารันข้อความว่าง
- **Invalid Shacdn library** ให้ตรวจว่า URL ชี้ไปที่ Shacdn ตัวหลัก ไฟล์ Example ใช้เปิดหน้าสาธิตและคืนหน้าต่าง
- **attempt to index nil with AddTranslations** ให้ตรวจค่าที่ได้จาก `loadUI()` ก่อนเรียกเมธอดใด ๆ ตัวอย่างแรกตรวจค่าไว้แล้ว
- **UI เป็น nil** ให้ลองแยกขั้นดาวน์โหลดออกมาดูขนาดข้อมูลด้วย `print(#source)` โดยเก็บผลจาก `game:HttpGet(...)` ในตัวแปร `source` ก่อน ถ้าได้ 0 ไบต์ ให้ตรวจการเชื่อมต่อและ URL
- **AddTranslations หรือ CreateWindow ใช้ไม่ได้** ตรวจว่าโหลด Shacdn.lua ตัวหลักและได้ `type(UI) == 'table'` ก่อนเรียกเมธอด
- หากต้องการทดสอบหน้าต่างใหม่ ให้รันตัวอย่างแรกพร้อมโค้ดที่เพิ่มในครั้งเดียว เพื่อให้ตัวแปร local อยู่ในขอบเขตเดียวกัน

[↑ กลับสารบัญ](#shacdn-ui)

---

<a name="layout"></a>

## หน้าต่างและการจัดวาง

สร้าง `Window` เพียงครั้งเดียว แล้วเพิ่มหมวดและแท็บตามงานของผู้ใช้ ตัวอย่างต่อไปนี้ใช้ตัวแปรจากบทเริ่มต้น ให้รันพร้อมกันในสคริปต์เดียว

```lua
local Tools = Window:AddCategory({ Title = "Tools", Icon = "wrench" })
local Page = Tools:AddTab({ Title = "Preview", Layout = "Multi" })
local Left = Page:AddSection({ Title = "Options", Side = "Left" })
local Right = Page:AddSection({ Title = "Result", Side = "Right" })
local Result = Right:AddLabel({ Text = "Waiting" })
local Tools = Window:AddCategory({ Title = 'Tools', Icon = 'wrench' })
local Page = Tools:AddTab({ Title = 'Preview', Layout = 'Multi' })
local Left = Page:AddSection({ Title = 'Options', Side = 'Left' })
local Right = Page:AddSection({ Title = 'Result', Side = 'Right' })
local Result = Right:AddLabel({ Text = 'Waiting' })

Left:AddButton({
    Title = "Preview",
    ButtonText = "Run",
    Title = 'Preview',
    ButtonText = 'Run',
    Callback = function()
        Result:SetText("Ready")
        Page:SetBadge("1")
        Result:SetText('Ready')
        Page:SetBadge('1')
    end,
})
Page:Select()
```

กด Run แล้วฝั่งขวาจะเปลี่ยนเป็น Ready พร้อมป้าย 1 ที่แท็บ ลองเปลี่ยน `Multi` เป็น `Single` เพื่อเรียงแนวตั้ง บนหน้าจอแคบคอลัมน์อาจซ้อนกันอัตโนมัติ

### ตั้งค่า CreateWindow

| ตัวเลือก | ตัวอย่าง | ผล |
| --- | --- | --- |
| `Title`, `Subtitle` | `"Studio"`, `"Preview"` | หัวเรื่องและบรรทัดรอง |
| `Icon`, `IconSet`, `TabIcons` | `"layers"`, `"Lucide"`, `"Tiles"` | ไอคอนและรูปแบบแสดงผล |
| `Title`, `Subtitle` | `'Studio'`, `'Preview'` | หัวเรื่องและบรรทัดรอง |
| `Icon`, `IconSet`, `TabIcons` | `'layers'`, `'Lucide'`, `'Tiles'` | ไอคอนและรูปแบบแสดงผล |
| `Size`, `Resizable` | `UDim2.fromOffset(880, 620)`, `true` | ขนาดเริ่มต้นและสิทธิ์ลากปรับขนาด |
| `Theme`, `Accent` | `"Dark"`, `"Default"` | ชุดสีและสีเน้น |
| `Theme`, `Accent` | `'Dark'`, `'Default'` | ชุดสีและสีเน้น |
| `ToggleKey` | `Enum.KeyCode.RightControl` | ปุ่มซ่อนและแสดง |
| `Loading` | `true` | ระหว่างเตรียมข้อมูล ให้เรียก `Window:SetLoading(false)` เมื่อพร้อม |
| `Footer` | `{ Title = "Demo", Subtitle = "Right Ctrl", Mask = false }` | ข้อความส่วนท้าย |
| `Config` | `{ Folder = "Demo", File = "main", AutoSave = true }` | การบันทึกค่า ดูบท Config |
| `Footer` | `{ Title = 'Demo', Subtitle = 'Right Ctrl', Mask = false }` | ข้อความส่วนท้าย |
| `Config` | `{ Folder = 'Demo', File = 'main', AutoSave = true }` | การบันทึกค่า ดูบท Config |

### Window

| เรียกใช้ | ทำอะไร |
| --- | --- |
| `Window:AddCategory(options)` | คืน Category รองรับ Title, Icon, Collapsed และ Position เช่น `"Bottom"` |
| `Window:AddGroup("Tools")` | คืนกลุ่มสำหรับเพิ่มแท็บผ่าน `group:AddTab(options)` |
| `Window:AddCategory(options)` | คืน Category รองรับ Title, Icon, Collapsed และ Position เช่น `'Bottom'` |
| `Window:AddGroup('Tools')` | คืนกลุ่มสำหรับเพิ่มแท็บผ่าน `group:AddTab(options)` |
| `Window:AddTab(options)` | คืน Tab โดยตรง ใส่ `Group` เป็นชื่อหมวดที่มีอยู่ได้ |
| `Window:SelectTab(Tab)` | เปิดแท็บด้วยออบเจ็กต์ที่สร้างไว้ |
| `Window:SetSidebarCollapsed(true, true)` | พับแถบด้านข้าง อาร์กิวเมนต์ที่สองข้ามแอนิเมชัน |
| `Window:SetToggleKey(Enum.KeyCode.F4)` | เปลี่ยนปุ่มลัด รับชื่อคีย์เป็นสตริงได้ด้วย |
| `Window:SetVisible(false)` | ซ่อนหน้าต่าง ใช้ `true` เพื่อแสดงอีกครั้ง |
| `Window:SetGlass(true)` | เปิดเอฟเฟกต์กระจก |
| `Window:SetTransparency(0.2)` | ปรับความโปร่งใสในช่วง 0 ถึง 0.8 |
| `Window:SetLoading(false)` | จบสถานะโหลด |
| `Window:GetActiveCount()` | อ่านจำนวนรายการที่ระบบนับว่าเปิดอยู่ |
| `Window:Track(resource)` | ผูกการล้างทรัพยากรกับหน้าต่าง |
| `Window:Destroy("Finished")` | ปิดและทำลายหน้าต่างนี้ ส่งเหตุผลไปยัง Closing |
| `Window:Destroy('Finished')` | ปิดและทำลายหน้าต่างนี้ ส่งเหตุผลไปยัง Closing |

### Category, Tab และ Section

| เรียกใช้ | ทำอะไร |
| --- | --- |
| `Home:AddTab(options)` | เพิ่มแท็บในหมวด Home |
| `Home:SetCollapsed(true, false)`, `Home:ToggleCollapsed()` | กำหนดหรือสลับการพับหมวด |
| `Home:SetCompact(true)` | เปิดโหมดกะทัดรัด |
| `Tab:SetHeader("Title", "Details")`, `Tab:SetDescription("Details")` | แก้หัวหน้าหรือคำอธิบาย |
| `Tab:SetBadge("3")` | เปลี่ยนป้ายข้างแท็บ |
| `Tab:SetHeader('Title', 'Details')`, `Tab:SetDescription('Details')` | แก้หัวหน้าหรือคำอธิบาย |
| `Tab:SetBadge('3')` | เปลี่ยนป้ายข้างแท็บ |
| `Tab:Select()`, `Tab:IsVisible()` | เลือกแท็บและตรวจว่าแสดงอยู่หรือไม่ |
| `Tab:SetLayout("Multi")` | สลับระหว่าง Single และ Multi |
| `Tab:AddSection({ Title = "Info", Side = "Full" })` | คืน Section เลือก Left, Right หรือ Full |
| `Tab:AddSubpage({ Title = "Details" })` | สร้างหน้าย่อย คืนหน้าให้เพิ่ม Section ได้ |
| `Tab:SetLayout('Multi')` | สลับระหว่าง Single และ Multi |
| `Tab:AddSection({ Title = 'Info', Side = 'Full' })` | คืน Section เลือก Left, Right หรือ Full |
| `Tab:AddSubpage({ Title = 'Details' })` | สร้างหน้าย่อย คืนหน้าให้เพิ่ม Section ได้ |
| `Tab:AddThemeSettings()`, `Tab:AddConfigSettings()` | สร้างหน้าตั้งค่าธีมหรือโปรไฟล์ในแท็บ |
| `Section:SetDescription("Hint")`, `Section:SetVisible(true)` | เปลี่ยนข้อความหรือแสดงทั้งกลุ่ม |
| `Section:SetDescription('Hint')`, `Section:SetVisible(true)` | เปลี่ยนข้อความหรือแสดงทั้งกลุ่ม |
| `Section:SetCollapsed(true, true)`, `Section:ToggleCollapsed()` | พับทันทีหรือสลับสถานะ |
| `Section:GetContentHeight()`, `Section:SetMinHeight(120)` | อ่านความสูงเนื้อหาและตั้งความสูงขั้นต่ำ |

### ภาพตัวอย่างและตัวเลือกไอเทม

```lua
local Preview = Tab:AddEmbed({
    Title = "Preview",
    Description = "Select a color",
    Title = 'Preview',
    Description = 'Select a color',
    ImageHeight = 160,
    Image = "rbxthumb://type=GameIcon&id=" .. game.GameId .. "&w=150&h=150",
    Image = 'rbxthumb://type=GameIcon&id=' .. game.GameId .. '&w=150&h=150',
})
Section:AddButton({
    Title = "Color",
    ButtonText = "Choose",
    Title = 'Color',
    ButtonText = 'Choose',
    Callback = function()
        Window:OpenItemPicker({
            Title = "Color",
            Display = "Names",
            Selected = "blue",
            Title = 'Color',
            Display = 'Names',
            Selected = 'blue',
            Groups = {
                { Title = "Palette", Items = {
                    { Id = "blue", Name = "Blue" },
                    { Id = "mint", Name = "Mint" },
                { Title = 'Palette', Items = {
                    { Id = 'blue', Name = 'Blue' },
                    { Id = 'mint', Name = 'Mint' },
                } },
            },
            OnSelect = function(item)
                Preview:SetTitle(item.Name)
            end,
        })
    end,
})
```

`Tab:AddEmbed(options)` คืนการ์ด ใช้ `Preview:SetDescription(text)`, `Preview:SetImage(image, key)` และ `Preview:SetItems(items)` เพื่อปรับแต่ละส่วน หรือ `Preview:Set(values)` เพื่อเปลี่ยนหลายค่าพร้อมกัน ซ่อนด้วย `Preview:SetVisible(false)` และเอาออกด้วย `Preview:Destroy()`

[↑ กลับสารบัญ](#shacdn-ui)

---

<a name="theme"></a>

## ธีม ไอคอน และภาษา

```lua
UI:AddTheme("Ocean", { Primary = Color3.fromRGB(14, 165, 233) }, "Dark")
UI:SetTheme("Ocean")
UI:AddTranslations("TH", { ["Save"] = "บันทึก", ["Settings"] = "ตั้งค่า" })
UI:SetLanguage("TH")
local Settings = Window:AddTab({ Title = "Settings", Icon = "settings" })
UI:AddTheme('Ocean', { Primary = Color3.fromRGB(14, 165, 233) }, 'Dark')
UI:SetTheme('Ocean')
UI:AddTranslations('TH', { ['Save'] = 'บันทึก', ['Settings'] = 'ตั้งค่า' })
UI:SetLanguage('TH')
local Settings = Window:AddTab({ Title = 'Settings', Icon = 'settings' })
Settings:AddThemeSettings()
```

| เรียกใช้ | ทำอะไร |
| --- | --- |
| `UI:AddTheme(name, colors, base)` | สร้างชุดสีจากธีมฐานแล้วแทนสีตามชื่อ token |
| `UI:SetTheme(name)`, `UI:RandomTheme("Dark")` | เลือกหรือสุ่มธีม |
| `UI:SetTheme(name)`, `UI:RandomTheme('Dark')` | เลือกหรือสุ่มธีม |
| `UI:SetAccent(Color3.fromRGB(80, 160, 255))` | เปลี่ยนสีเน้น รับชื่อใน `UI.Accents` ได้ด้วย |
| `UI:SetColor("Primary", color)`, `UI:GetColor("Primary")` | เขียนและอ่านสีที่ใช้อยู่ |
| `UI:DefaultColor("Primary")`, `UI:ResetColor("Primary")` | อ่านสีเดิมหรือยกเลิกการทับสีเฉพาะจุด |
| `UI:SetColor('Primary', color)`, `UI:GetColor('Primary')` | เขียนและอ่านสีที่ใช้อยู่ |
| `UI:DefaultColor('Primary')`, `UI:ResetColor('Primary')` | อ่านสีเดิมหรือยกเลิกการทับสีเฉพาะจุด |
| `UI:ResetTheme()` | คืนค่าธีม |
| `UI:ExportTheme()`, `UI:ImportTheme(json)` | ส่งออก JSON แล้วนำกลับมาใช้ ตรวจผลลัพธ์การนำเข้าก่อนแจ้งว่าสำเร็จ |
| `UI:LoadIcons()`, `UI:Icon("star")` | เตรียมชุดไอคอนและค้นหาไอคอนจากชื่อ |
| `UI:LoadIcons()`, `UI:Icon('star')` | เตรียมชุดไอคอนและค้นหาไอคอนจากชื่อ |
| `UI:AddTranslations(language, values)` | เพิ่มคู่ข้อความต้นฉบับและคำแปลก่อนสร้างคอนโทรล |
| `UI:SetLanguage("TH")`, `UI:GetLanguage()` | เปลี่ยนและอ่านภาษาปัจจุบัน |
| `UI:SetLanguage('TH')`, `UI:GetLanguage()` | เปลี่ยนและอ่านภาษาปัจจุบัน |

ดูค่าที่รองรับจาก `UI.Themes`, `UI.Accents`, `UI.ThemeTokens`, `UI.Fonts` และ `UI.Features` ตรวจเวอร์ชันด้วย `UI.Version` และรายการหน้าต่างด้วย `UI.Windows`

[↑ กลับสารบัญ](#shacdn-ui)

---

<a name="notifications"></a>

## การแจ้งเตือนและกล่องโต้ตอบ

```lua
UI:SetNotificationDuration(4)
Section:AddButton({
    Title = "Reset preview",
    ButtonText = "Reset",
    Title = 'Reset preview',
    ButtonText = 'Reset',
    Callback = function()
        local accepted = Window:Confirm({
            Title = "Reset theme?",
            Description = "Return to default colors",
            ConfirmText = "Reset",
            CancelText = "Cancel",
            Title = 'Reset theme?',
            Description = 'Return to default colors',
            ConfirmText = 'Reset',
            CancelText = 'Cancel',
        })
        if accepted then
            UI:ResetTheme()
            UI:Notify({ Title = "Theme reset", Type = "Success" })
            UI:Notify({ Title = 'Theme reset', Type = 'Success' })
        end
    end,
})
```

`Window:Confirm(options)` รอคำตอบแล้วคืนค่าบูลีน หากต้องการปุ่มหลายตัว ใช้ `Window:Dialog(options)` พร้อม `Buttons` และ `OnClose` เก็บผลลัพธ์ไว้เรียก `dialog.Close()` ได้

```lua
local toast = UI:Toast({ Title = "Preparing", Duration = 8 })
local toast = UI:Toast({ Title = 'Preparing', Duration = 8 })
Window:Dialog({
    Title = "Choose a view",
    Title = 'Choose a view',
    Buttons = {
        { Title = "Cancel", Cancel = true },
        { Title = "Open", Callback = function() Tab:Select() end },
        { Title = 'Cancel', Cancel = true },
        { Title = 'Open', Callback = function() Tab:Select() end },
    },
    OnClose = function(index)
        toast:Update({ Title = "Closed", Description = tostring(index) })
        toast:Update({ Title = 'Closed', Description = tostring(index) })
    end,
})
```

`UI:Notify` เรียกฟังก์ชันเดียวกับ `UI:Toast` รองรับ `Title`, `Description` หรือ `Content`, `Type` และ `Duration` ปิดก่อนเวลาด้วย `toast.Close()` ตั้งเวลาปริยายเป็นวินาทีด้วย `UI:SetNotificationDuration(seconds)`

```lua
UI:Promise(function()
    task.wait(0.5)
    return "Ready"
    return 'Ready'
end, {
    Loading = "Preparing",
    Loading = 'Preparing',
    Success = function(result) return result end,
    Error = function(err) return tostring(err) end,
})
```

ใช้ `UI:Promise` เมื่องานหนึ่งมีทั้งช่วงรอ ผลสำเร็จ และกรณีผิดพลาด ลองแทน `return "Ready"` ด้วย `error("Test")` เพื่อดูข้อความกรณีผิดพลาด
ใช้ `UI:Promise` เมื่องานหนึ่งมีทั้งช่วงรอ ผลสำเร็จ และกรณีผิดพลาด ลองแทน `return 'Ready'` ด้วย `error('Test')` เพื่อดูข้อความกรณีผิดพลาด

[↑ กลับสารบัญ](#shacdn-ui)

---

<a name="controls"></a>

## สร้างแผงตั้งค่าเสียงด้วย Shacdn

วางตัวอย่างตามลำดับหลังสร้าง `Section` ในแท็บของคุณ ลองเลื่อนระดับเสียงแล้วกด **ดูค่าปัจจุบัน** เพื่อดูผลใน Console ตัวอย่างนี้เก็บค่าใน UI เท่านั้น หากต้องการปรับเสียงจริง ให้เชื่อม `Callback` กับระบบเสียงของเกม

### 1. เพิ่มสวิตช์ แถบเลื่อน และช่องตั้งชื่อ

ตั้ง `Flag` ให้แต่ละช่องไม่ซ้ำกันในหน้าต่างเดียวกัน ใช้ `Default` กำหนดค่าเริ่มต้น และใช้ `Callback` รับค่าเมื่อผู้ใช้แก้ไข

```luau
local sound = Section:AddToggle({
    Title = "เปิดเสียง", Flag = "AudioEnabled", Default = true,
    Title = 'เปิดเสียง', Flag = 'AudioEnabled', Default = true,
    Callback = function(enabled)
        print("เปิดเสียง", enabled)
        print('เปิดเสียง', enabled)
    end,
})

local volume = Section:AddSlider({
    Title = "ระดับเสียง", Flag = "AudioVolume",
    Min = 0, Max = 100, Step = 5, Default = 50, Suffix = "%",
    Title = 'ระดับเสียง', Flag = 'AudioVolume',
    Min = 0, Max = 100, Step = 5, Default = 50, Suffix = '%',
    Callback = function(percent)
        print("ระดับเสียง", percent)
        print('ระดับเสียง', percent)
    end,
})

local preset = Section:AddInput({
    Title = "ชื่อชุดเสียง", Flag = "AudioPreset",
    Default = "ชุดแรก", Placeholder = "พิมพ์ชื่อ",
    Title = 'ชื่อชุดเสียง', Flag = 'AudioPreset',
    Default = 'ชุดแรก', Placeholder = 'พิมพ์ชื่อ',
})
```

### 2. เลือกหนึ่งรายการหรือหลายรายการ

เมนูแรกคืนชื่อโหมดหนึ่งชื่อ ส่วนเมนูที่เปิด `Multi` คืนตารางชื่อที่เลือก แม้เลือกเพียงรายการเดียว กำหนด `Max` เพื่อจำกัดจำนวน

```luau
local mode = Section:AddDropdown({
    Title = "โหมด", Flag = "AudioMode",
    Options = { "ปกติ", "กลางคืน" }, Default = "ปกติ",
    Title = 'โหมด', Flag = 'AudioMode',
    Options = { 'ปกติ', 'กลางคืน' }, Default = 'ปกติ',
})

local channels = Section:AddDropdown({
    Title = "ช่องเสียง", Flag = "AudioChannels",
    Options = { "เพลง", "เอฟเฟกต์", "บทพูด" },
    Multi = true, Max = 2, Default = { "เพลง" },
    Title = 'ช่องเสียง', Flag = 'AudioChannels',
    Options = { 'เพลง', 'เอฟเฟกต์', 'บทพูด' },
    Multi = true, Max = 2, Default = { 'เพลง' },
    Callback = function(names)
        print(table.concat(names, ", "))
        print(table.concat(names, ', '))
    end,
})
```

### 3. อ่านค่าและแก้ค่าด้วยปุ่ม

ใช้ `Get()` อ่านจากตัวควบคุม หรือใช้ `Window:GetFlag("AudioVolume", 50)` เมื่อรู้แค่ชื่อ Flag โดยให้ 50 เป็นค่าสำรอง
ใช้ `Get()` อ่านจากตัวควบคุม หรือใช้ `Window:GetFlag('AudioVolume', 50)` เมื่อรู้แค่ชื่อ Flag โดยให้ 50 เป็นค่าสำรอง

```luau
Section:AddButton({
    Title = "ดูค่าปัจจุบัน",
    Title = 'ดูค่าปัจจุบัน',
    Callback = function()
        print(preset:Get(), sound:Get(), volume:Get(), mode:Get())
        print("ช่องเสียง", table.concat(channels:Get(), ", "))
        print('ช่องเสียง', table.concat(channels:Get(), ', '))
    end,
})

Section:AddButton({
    Title = "ตั้งค่าสำหรับกลางคืน",
    Title = 'ตั้งค่าสำหรับกลางคืน',
    Callback = function()
        mode:Set("กลางคืน")
        mode:Set('กลางคืน')
        volume:Set(20)
        channels:Set({ "บทพูด" })
        channels:Set({ 'บทพูด' })
    end,
})
```

หากต้องการเปลี่ยนค่าโดยไม่เรียก Callback ให้ใช้ `volume:Set(20, true)` หากต้องการเปลี่ยนรายการในเมนูเดิม ให้ใช้ `mode:SetOptions({ "ปกติ", "กลางคืน", "โรงภาพยนตร์" })`
หากต้องการเปลี่ยนค่าโดยไม่เรียก Callback ให้ใช้ `volume:Set(20, true)` หากต้องการเปลี่ยนรายการในเมนูเดิม ให้ใช้ `mode:SetOptions({ 'ปกติ', 'กลางคืน', 'โรงภาพยนตร์' })`

### 4. อัปเดตข้อความและป้าย

```luau
local label = Section:AddLabel({ Text = "ตัวอย่างเสียง", Muted = true })
local help = Section:AddParagraph({ Title = "วิธีใช้", Content = "กดปุ่มเพื่อฟัง" })
local label = Section:AddLabel({ Text = 'ตัวอย่างเสียง', Muted = true })
local help = Section:AddParagraph({ Title = 'วิธีใช้', Content = 'กดปุ่มเพื่อฟัง' })
local badge = Section:AddBadge({
    Title = "ระบบเสียง",
    Badges = { { Text = "พร้อม", Variant = "Outline" }, { Text = "50%" } },
    Title = 'ระบบเสียง',
    Badges = { { Text = 'พร้อม', Variant = 'Outline' }, { Text = '50%' } },
})
local play = Section:AddButton({
    Title = "ตัวอย่าง", ButtonText = "เล่น", Icon = "play",
    Title = 'ตัวอย่าง', ButtonText = 'เล่น', Icon = 'play',
    Callback = function()
        label:SetText(preset:Get())
        help:SetContent("เลือกโหมด " .. mode:Get())
        badge:SetText(volume:Get() .. "%", 2)
        UI:Notify({ Title = "ทดสอบ", Content = preset:Get(), Duration = 2 })
        help:SetContent('เลือกโหมด ' .. mode:Get())
        badge:SetText(volume:Get() .. '%', 2)
        UI:Notify({ Title = 'ทดสอบ', Content = preset:Get(), Duration = 2 })
    end,
})
play:SetButtonText("ทดสอบ")
badge:SetVariant("Secondary", 1)
play:SetButtonText('ทดสอบ')
badge:SetVariant('Secondary', 1)
```

`AddLabel` ใช้ `SetText` หรือ `SetTitle` ได้เหมือนกัน ส่วน `AddParagraph` ใช้ `SetContent` หรือ `SetDescription` ได้เหมือนกัน ดัชนีของป้ายและปุ่มเริ่มที่ 1 หากละดัชนีจะเปลี่ยนรายการแรก

### 5. สีและคีย์ลัด

```luau
local tint = Section:AddColorPicker({
    Title = "สีตัวอย่าง", Flag = "AudioTint",
    Title = 'สีตัวอย่าง', Flag = 'AudioTint',
    Default = Color3.fromRGB(80, 160, 255), Transparency = 0.2, Live = true,
    Callback = function(color, alpha) print(color, alpha) end,
})
tint:Set("#22c55e", 0.4, true)
tint:Set('#22c55e', 0.4, true)
local color, transparency = tint:Get()
print(color, transparency)

local key = Section:AddKeybind({
    Title = "สลับเสียง", Flag = "AudioKey", Mode = "Press",
    Title = 'สลับเสียง', Flag = 'AudioKey', Mode = 'Press',
    Default = Enum.KeyCode.F,
    Callback = function() sound:Set(not sound:Get()) end,
})
Window:Track(key.Released:Connect(function() print("ปล่อยปุ่มแล้ว") end))
Window:Track(key.Released:Connect(function() print('ปล่อยปุ่มแล้ว') end))
```

- สีใช้ `Set(color, transparency, silent)` และ `Reset()` ค่าโปร่งใส 0 คือทึบ และ 1 คือโปร่งใสทั้งหมด
- คีย์ลัดมีโหมด `Press`, `Hold`, `Toggle` ใช้ `Get()`, `Set(Enum.KeyCode.J)`, `Clear()`, `Reset()` และสัญญาณ `Pressed` กับ `Released` เมื่อต้องการรับเหตุการณ์แยกกัน

### 6. ให้ผู้ใช้ลากจัดลำดับ

```luau
local priority = Section:AddPriorityList({
    Title = "ลำดับช่องเสียง", Flag = "AudioPriority",
    Options = { { Text = "เพลง", Icon = "music" }, "บทพูด", "เอฟเฟกต์" },
    Cap = { Min = 0, Max = 5, Default = 2, Prefix = "×" },
    Title = 'ลำดับช่องเสียง', Flag = 'AudioPriority',
    Options = { { Text = 'เพลง', Icon = 'music' }, 'บทพูด', 'เอฟเฟกต์' },
    Cap = { Min = 0, Max = 5, Default = 2, Prefix = '×' },
    Callback = function(entries)
        for rank, entry in ipairs(entries) do
            print(rank, entry.Name, entry.Cap)
        end
    end,
})
print(priority:GetRank("เพลง"), priority:GetCap("เพลง"))
print(priority:GetRank('เพลง'), priority:GetCap('เพลง'))
```

อ่านชื่อเรียงตามลำดับด้วย `GetOrder()` หรืออ่านชื่อพร้อมจำนวนด้วย `Get()` ใช้ `Set(entries, silent)` คืนค่าที่บันทึกไว้ เปลี่ยนตัวเลือกด้วย `SetOptions(options)` และพับรายการด้วย `SetCollapsed(true)` เปิดช่องค้นหาด้วย `Search = true` และกำหนดข้อความด้วย `Placeholder`

### 7. วางหลายช่องในแถวเดียว

เพิ่มช่องผ่านแถวด้วยชื่อสั้น เช่น `row:Toggle` ใช้ `Value` กำหนดค่าเริ่มต้นให้ช่องในแถว ถ้าต้องการเก็บค่าตาม Flag ให้เรียก `Window:SetFlag` ใน Callback

```luau
local row = Section:AddRow({ Title = "ฟังซ้ำ" })
local hint = row:Label({ Text = "ปิด" })
local row = Section:AddRow({ Title = 'ฟังซ้ำ' })
local hint = row:Label({ Text = 'ปิด' })
row:Toggle({ Value = false, Callback = function(on)
    hint:SetText(on and "เปิด" or "ปิด")
    Window:SetFlag("AudioRepeat", on)
    hint:SetText(on and 'เปิด' or 'ปิด')
    Window:SetFlag('AudioRepeat', on)
end })
local times = row:Stepper({ Value = 2, Min = 1, Max = 10, Step = 1 })
row:Button({ Title = "อ่าน", Callback = function() print(times:Get()) end })
row:Button({ Title = 'อ่าน', Callback = function() print(times:Get()) end })

local edit = Section:AddRow({ Title = "แก้ไขชุดเสียง" })
local name = edit:Input({ Value = "ชุดแรก", Width = 120 })
edit:Dropdown({ Value = "A", Options = { "A", "B" }, Width = 90 })
local edit = Section:AddRow({ Title = 'แก้ไขชุดเสียง' })
local name = edit:Input({ Value = 'ชุดแรก', Width = 120 })
edit:Dropdown({ Value = 'A', Options = { 'A', 'B' }, Width = 90 })
edit:Keybind({ Value = Enum.KeyCode.K, Callback = function(k) print(k) end })
```

ช่องรับค่าในแถวใช้ `Get()`, `Set(value, silent)` และ `SetLocked(bool)` ได้ ตัวเลือกมี `SetOptions()` ช่องข้อความมี `name:Focus()` ป้ายมี `Get()` กับ `SetText()` และปุ่มมี `SetTitle()` ใช้ `row:SetLocked(true)` เพื่อล็อกทั้งแถว

### 8. ปุ่มลัด พื้นที่วาด และการ์ดอุปกรณ์

```luau
local action = Section:AddCTA({
    Title = "คืนสีเดิม", Icon = "palette", ActionIcon = "rotate-ccw",
    Title = 'คืนสีเดิม', Icon = 'palette', ActionIcon = 'rotate-ccw',
    Callback = function() tint:Reset() end,
})
action:SetTitle("รีเซ็ตสี")
action:SetTitle('รีเซ็ตสี')

local canvas = Section:AddCanvas({ Height = 80 })
local swatch = Instance.new("Frame")
local swatch = Instance.new('Frame')
swatch.Size = UDim2.fromScale(1, 1)
swatch.BackgroundColor3 = color
swatch.BackgroundTransparency = transparency
swatch.Parent = canvas.Content
canvas:SetHeight(96)

local card = Section:AddLoadoutCard({
    OnFighter = function() print("เลือกตัวละคร") end,
    OnGear = function(slot) print("เลือกอุปกรณ์ช่อง", slot) end,
    OnFighter = function() print('เลือกตัวละคร') end,
    OnGear = function(slot) print('เลือกอุปกรณ์ช่อง', slot) end,
})
card:Set({ Name = "ตัวอย่าง", Level = 10, Image = "" }, {
    { Image = "" }, { Image = "" },
card:Set({ Name = 'ตัวอย่าง', Level = 10, Image = '' }, {
    { Image = '' }, { Image = '' },
})
```

ใส่ `rbxassetid://` ตามด้วยเลขรูปใน `Image` เพื่อแสดงภาพ ใช้ `card:Set()` เพื่อล้างการ์ด ส่วน Canvas มี `Instance` เป็นกรอบนอกและ `Content` สำหรับใส่วัตถุด้านใน

### ตัวเลือกที่ใช้บ่อย

| เมธอด | ตัวเลือกเพิ่มเติม |
| --- | --- |
| `AddToggle` | `Confirm = true` ขอให้ยืนยันก่อนเปิด |
| `AddSlider` | `Bar = false, Steppers = true` แสดงปุ่มลดและเพิ่มแทนแถบเลื่อน |
| `AddInput` | `Numeric`, `Min`, `Max`, `Step` สำหรับตัวเลข และ `Live`, `Clearable`, `Button = { Title = "ส่ง", Callback = print }` |
| `AddDropdown` | ใส่ `{ Title = "พิเศษ", Icon = "star", Locked = true }` ใน `Options` เพื่อปิดการเลือกเฉพาะรายการ |
| `AddButton` | ใช้ `Buttons = { { Title = "A", Callback = print }, { Title = "B", Callback = print } }` สร้างหลายปุ่ม เปลี่ยนชื่อด้วย `SetButtonText("ใหม่", 2)` |
| `AddInput` | `Numeric`, `Min`, `Max`, `Step` สำหรับตัวเลข และ `Live`, `Clearable`, `Button = { Title = 'ส่ง', Callback = print }` |
| `AddDropdown` | ใส่ `{ Title = 'พิเศษ', Icon = 'star', Locked = true }` ใน `Options` เพื่อปิดการเลือกเฉพาะรายการ |
| `AddButton` | ใช้ `Buttons = { { Title = 'A', Callback = print }, { Title = 'B', Callback = print } }` สร้างหลายปุ่ม เปลี่ยนชื่อด้วย `SetButtonText('ใหม่', 2)` |

ตัวควบคุมมาตรฐานมี `Instance` ใช้ `SetVisible(false)` เพื่อซ่อน `SetLocked(true)` เพื่อปิดการแก้ไข และ `Destroy()` เพื่อถอดออก หากมีหัวข้อหรือคำอธิบายให้ใช้ `SetTitle()` และ `SetDescription()` ได้ ส่วนตัวควบคุมที่มีสัญญาณ `Changed` รับการเปลี่ยนค่าได้ด้วย `Window:Track(volume.Changed:Connect(print))`

[↑ กลับสารบัญ](#shacdn-ui)

---

<a name="tables"></a>

## แสดงคิวและจำนวนรายการด้วย Shacdn

วางโค้ดต่อจากส่วนที่สร้าง `Window`, `Tab` และ `Section` ใน[คู่มือเริ่มต้น](#start) ตัวอย่างนี้สร้างคิวสองรายการ ลองคลิกหัวตารางเพื่อเรียงข้อมูล แล้วเลือกแถวและกด **ลบรายการที่เลือก** จำนวนรายการจะลดลงพร้อมกับตาราง

```lua
local rows = {
    { Name = "Horn Charm", Amount = 2 },
    { Name = "Wisteria Ward", Amount = 1 },
    { Name = 'Horn Charm', Amount = 2 },
    { Name = 'Wisteria Ward', Amount = 1 },
}

local summary = Tab:AddStatus({
    Title = "คิวสร้างไอเทม",
    Status = "Active",
    Items = { { Label = "รายการ", Value = #rows } },
    Title = 'คิวสร้างไอเทม',
    Status = 'Active',
    Items = { { Label = 'รายการ', Value = #rows } },
})

local queue = Section:AddTable({
    Columns = {
        { Title = "ไอเทม", Key = "Name", Grow = 2 },
        { Title = "จำนวน", Key = "Amount", Width = 90, Align = "Center" },
        { Title = 'ไอเทม', Key = 'Name', Grow = 2 },
        { Title = 'จำนวน', Key = 'Amount', Width = 90, Align = 'Center' },
    },
    Rows = rows,
    Sortable = true,
    Selectable = true,
    Empty = "ไม่มีรายการในคิว",
    Empty = 'ไม่มีรายการในคิว',
})

local function updateSummary()
    local count = #queue:GetRows()
    summary:SetValue(1, count)
    summary:SetActive(count > 0)
end

Section:AddButton({
    Title = "ลบรายการที่เลือก",
    Title = 'ลบรายการที่เลือก',
    Callback = function()
        if not queue.Selected then return end
        queue:RemoveRow(queue.Selected)
        updateSummary()
    end,
})
```

ค่า `Key` ต้องตรงกับชื่อฟิลด์ในแต่ละแถว ส่วน `Title` คือข้อความที่เห็นบนหัวตาราง เรียก `AddTable` ที่ Section และ `AddStatus` ที่ Tab โดยเลข 1 ใน `SetValue(1, count)` หมายถึงช่องแรกของ `Items` ตัวอย่างนี้นับจำนวนแถว จึงเริ่มที่ 2 รายการ แม้จำนวนไอเทมรวมจะเป็น 3 ชิ้น

### เพิ่มข้อมูลหลังเปิดหน้าต่าง

วางปุ่มนี้ต่อท้ายโค้ดด้านบน ทุกครั้งที่กดจะเพิ่มหนึ่งแถวและอัปเดตจำนวนรายการ

```lua
Section:AddButton({
    Title = "เพิ่ม Horn Charm",
    Title = 'เพิ่ม Horn Charm',
    Callback = function()
        queue:AddRow({ Name = "Horn Charm", Amount = 1 })
        queue:AddRow({ Name = 'Horn Charm', Amount = 1 })
        updateSummary()
    end,
})
```

ถ้าได้ข้อมูลชุดใหม่ทั้งหมด ให้เรียก `queue:SetRows(newRows)` หากต้องการล้างคิวให้ใช้ `queue:Clear()` แล้วเรียก `updateSummary()` หลังเปลี่ยนข้อมูลทุกครั้ง

### ตารางข้อมูล · Section:AddTable

| ตัวเลือก | ใช้ทำอะไร |
| --- | --- |
| `Columns`, `Rows` | กำหนดคอลัมน์และแถวเริ่มต้น คอลัมน์ใช้ชื่อสั้น ๆ เช่น `{ "Name", "Amount" }` ได้เมื่อชื่อหัวตารางตรงกับคีย์ |
| `Columns`, `Rows` | กำหนดคอลัมน์และแถวเริ่มต้น คอลัมน์ใช้ชื่อสั้น ๆ เช่น `{ 'Name', 'Amount' }` ได้เมื่อชื่อหัวตารางตรงกับคีย์ |
| `Key`, `Title`, `Width`, `Grow`, `Align` | ตั้งในแต่ละคอลัมน์ ใช้ `Width` กำหนดความกว้างเป็นพิกเซล หรือ `Grow` แบ่งพื้นที่ตามสัดส่วน จัดข้อความด้วย `Left`, `Center` หรือ `Right` |
| `Header`, `Sortable`, `Selectable` | ซ่อนหัวตารางด้วย `Header = false` ปิดการเรียงได้ทั้งตารางหรือเฉพาะคอลัมน์ด้วย `Sortable = false` เปิดการเลือกด้วย `Selectable = true` |
| `RowHeight`, `MaxHeight`, `Compact` | กำหนดความสูงแถว จำกัดความสูง และลดระยะห่าง |
| `Empty`, `EmptyIcon`, `Caption`, `Footer` | ข้อความและไอคอนเมื่อไม่มีข้อมูล คำอธิบายตาราง และแถวสรุปตามคีย์คอลัมน์ |

#### จัดรูปแบบเซลล์และรับเหตุการณ์

ใช้ `Text` เป็นข้อความที่แสดงและ `Sort` เป็นค่าที่ใช้เรียง เช่น แสดง “12 ชิ้น” แต่เรียงด้วยเลข 12 เซลล์ยังรองรับ `Icon`, `Tint`, `Color`, `Muted`, `Bold` และ `Badge` ตัวอย่างนี้แทนที่ข้อมูลเดิมแล้วเรียงจำนวนจากมากไปน้อย

```lua
Window:Track(queue.RowClicked:Connect(function(index, row)
    print("คลิกแถว", index, row.Name)
    print('คลิกแถว', index, row.Name)
end))
Window:Track(queue.SelectionChanged:Connect(function(index, row)
    print("เลือก", row and row.Name or "ไม่มีรายการ")
    print('เลือก', row and row.Name or 'ไม่มีรายการ')
end))

queue:SetRows({
    { Name = "Horn Charm", Amount = { Text = "2 ชิ้น", Sort = 2 } },
    { Name = "Wisteria Ward", Amount = { Text = "12 ชิ้น", Sort = 12, Bold = true } },
    { Name = 'Horn Charm', Amount = { Text = '2 ชิ้น', Sort = 2 } },
    { Name = 'Wisteria Ward', Amount = { Text = '12 ชิ้น', Sort = 12, Bold = true } },
})
queue:Sort(2, true)
queue:SetCaption("คลิกชื่อคอลัมน์เพื่อเรียง")
queue:SetFooter({ Name = "รวม", Amount = "14 ชิ้น" })
queue:SetCaption('คลิกชื่อคอลัมน์เพื่อเรียง')
queue:SetFooter({ Name = 'รวม', Amount = '14 ชิ้น' })
updateSummary()
```

| วิธีเรียก | ผลลัพธ์ |
| --- | --- |
| `queue:GetRows()` | คืนสำเนารายการแถวแบบตื้น ตารางย่อยยังอ้างถึงข้อมูลเดิม |
| `queue:SetRows(rows)`, `queue:Clear()` | แทนที่แถวหรือล้างทั้งหมด พร้อมยกเลิกการเลือก |
| `queue:AddRow(row)`, `queue:RemoveRow(index)` | เพิ่มท้ายตารางหรือลบตามดัชนีข้อมูลเริ่มที่ 1 |
| `queue:Sort(column, descending)` | ใช้เลขคอลัมน์เริ่มที่ 1 ส่ง `true` เพื่อเรียงจากมากไปน้อย |
| `queue:Select(index)`, `queue:Select(nil)` | เลือกตามดัชนีข้อมูลหรือยกเลิกการเลือก อ่านค่าจาก `queue.Selected` ได้แม้เรียงหน้าจอใหม่ |
| `queue:SetCaption(text)`, `queue:SetFooter(row)` | เปลี่ยนคำอธิบายและแถวสรุป ตัวเลขรวมต้องคำนวณใหม่เองเมื่อข้อมูลเปลี่ยน |
| `queue:SetVisible(false)`, `queue:Destroy()` | ซ่อนชั่วคราวหรือลบตารางออกจากหน้า |

### การ์ดสถานะ · Tab:AddStatus

กำหนด `Title`, `Description`, `Icon` หรือ `Image` และปรับชื่อด้วย `TitleColor`, `TitleRichText` ได้ แต่ละช่องใน `Items` รับ `Label`, `Value` และ `Icon` ปรับจำนวนคอลัมน์ด้วย `MaxColumns` และปรับไอคอนด้วย `StatIconSize`, `StatIconBackgroundTransparency`

```lua
local delivery = Tab:AddStatus({
    Title = "การจัดส่ง",
    Description = "กดรูปตาเพื่อซ่อนตาราง",
    Status = "กำลังส่ง",
    Title = 'การจัดส่ง',
    Description = 'กดรูปตาเพื่อซ่อนตาราง',
    Status = 'กำลังส่ง',
    Active = true,
    TitleActionIcon = "eye",
    TitleActionIcon = 'eye',
    OnTitleAction = function(card)
        queue:SetVisible(false)
        card:SetDescription("ซ่อนตารางแล้ว")
        card:SetTitleActionIcon("eye-off")
        card:SetDescription('ซ่อนตารางแล้ว')
        card:SetTitleActionIcon('eye-off')
    end,
    Items = { { Label = "ส่งแล้ว", Value = "0/3", Icon = "gift" } },
    Items = { { Label = 'ส่งแล้ว', Value = '0/3', Icon = 'gift' } },
})
delivery:SetValue(1, "1/3")
delivery:SetStatus("พักชั่วคราว", false)
delivery:SetValue(1, '1/3')
delivery:SetStatus('พักชั่วคราว', false)
```

- `SetTitle(text)`, `SetDescription(text)` และ `SetTitleActionIcon(icon)` เปลี่ยนหัวข้อ คำอธิบาย และไอคอนปุ่มที่สร้างด้วย `OnTitleAction`
- `SetStatus(text, active)` ใช้ข้อความกำหนดเอง ควรส่งสถานะจริงพร้อมข้อความไทย ส่วน `SetActive(true)` และ `SetActive(false)` เปลี่ยนข้อความเป็น Active และ Inactive อ่านผลจาก `delivery.Status` กับ `delivery.Active`
- `SetItems(items)` สร้างช่องใหม่ทั้งชุด ส่วน `SetValue(index, value)` อัปเดตช่องเดียว
- `SetVisible(true)` แสดงการ์ดที่ซ่อนไว้ และ `Destroy()` ลบการ์ด

### แถวควบคุม · Section:AddRow

ใช้ `Section:AddRow` เมื่ออยากวางหลายปุ่มหรือช่องกรอกข้างกัน ส่วน `queue:AddRow` ใช้เพิ่มข้อมูลในตาราง ช่องบนแถวใช้ `Value` เป็นค่าเริ่มต้น ถ้าต้องการเก็บค่าในหน้าต่างให้เขียน `Window:SetFlag` ใน callback เอง

```lua
local row = Section:AddRow({ Title = "จำนวน", Description = "เลือกจำนวนแล้วกดเพิ่ม" })
local row = Section:AddRow({ Title = 'จำนวน', Description = 'เลือกจำนวนแล้วกดเพิ่ม' })
local amount = row:Stepper({ Value = 1, Min = 1, Max = 99, Step = 1 })
local add = row:Button({
    Title = "เพิ่ม",
    Icon = "plus",
    Title = 'เพิ่ม',
    Icon = 'plus',
    Callback = function()
        queue:AddRow({ Name = "Horn Charm", Amount = amount:Get() })
        queue:AddRow({ Name = 'Horn Charm', Amount = amount:Get() })
        updateSummary()
    end,
})
local prefs = Section:AddRow({ Title = "การแจ้งเตือน" })
local label = prefs:Label({ Text = "ปิด" })
local prefs = Section:AddRow({ Title = 'การแจ้งเตือน' })
local label = prefs:Label({ Text = 'ปิด' })
local enabled = prefs:Toggle({
    Value = false,
    Callback = function(value)
        label:SetText(value and "เปิด" or "ปิด")
        Window:SetFlag("NotifyEnabled", value)
        label:SetText(value and 'เปิด' or 'ปิด')
        Window:SetFlag('NotifyEnabled', value)
    end,
})
```

| ช่อง | ตัวเลือกและเมธอดเฉพาะ |
| --- | --- |
| `row:Label({ Text = "พร้อม" })` | กำหนด `Color` อ่านด้วย `Get()` เปลี่ยนด้วย `SetText(text)` |
| `row:Button({ Title = "ส่ง" })` | รับ `Icon`, `Variant`, `Size`, `Callback` เปลี่ยนด้วย `SetTitle(text)` และ `SetLocked(bool)` |
| `row:Label({ Text = 'พร้อม' })` | กำหนด `Color` อ่านด้วย `Get()` เปลี่ยนด้วย `SetText(text)` |
| `row:Button({ Title = 'ส่ง' })` | รับ `Icon`, `Variant`, `Size`, `Callback` เปลี่ยนด้วย `SetTitle(text)` และ `SetLocked(bool)` |
| `row:Toggle({ Value = true })` | สวิตช์รับค่า boolean |
| `row:Dropdown({ Options = { "A", "B" }, Value = "A" })` | รับ `Width` และ `Multi` เมื่อเลือกหลายค่าให้ส่งรายการ ใช้ `SetOptions(options)` เปลี่ยนตัวเลือก |
| `row:Input({ Value = "", Placeholder = "ชื่อ" })` | รับ `Width`, `Numeric`, `Live` เรียก `Focus()` เพื่อเริ่มพิมพ์ |
| `row:Dropdown({ Options = { 'A', 'B' }, Value = 'A' })` | รับ `Width` และ `Multi` เมื่อเลือกหลายค่าให้ส่งรายการ ใช้ `SetOptions(options)` เปลี่ยนตัวเลือก |
| `row:Input({ Value = '', Placeholder = 'ชื่อ' })` | รับ `Width`, `Numeric`, `Live` เรียก `Focus()` เพื่อเริ่มพิมพ์ |
| `row:Stepper({ Value = 1, Step = 1 })` | รับ `Min`, `Max`, `Suffix`, `Field` |
| `row:Keybind({ Value = Enum.KeyCode.K })` | callback รับปุ่มที่เลือก |

ห้าช่องตั้งแต่ Toggle ถึง Keybind รับ `Callback` และมี `Get()`, `Set(value)`, `Set(value, true)` เพื่อเปลี่ยนค่าโดยไม่เรียก callback และ `SetLocked(bool)` สำหรับล็อกช่องเดียว หากต้องการปรับทั้งแถวใช้ `row:SetTitle(text)`, `row:SetDescription(text)`, `row:SetLocked(bool)`, `row:SetVisible(bool)` และ `row:Destroy()`

[↑ กลับสารบัญ](#shacdn-ui)

---

<a name="state"></a>

## State และเหตุการณ์

ใช้ `Flag` เป็นชื่อถาวรของค่า แต่ละคอนโทรลต้องมีชื่อเฉพาะ ตัวอย่างนี้เชื่อมสวิตช์กับตาราง Lua แล้วอ่านค่าด้วยปุ่ม

```lua
local state = {}
local music = Section:AddToggle({
    Title = "Music", Flag = "GuideMusic", Default = false,
    Title = 'Music', Flag = 'GuideMusic', Default = false,
})
local unbind = Window:BindState(state, {
    GuideMusic = "enabled",
    GuideMusic = 'enabled',
}, function(current)
    print("Music", current.enabled)
    print('Music', current.enabled)
end)
Window:Track(unbind)
Window:Track(music.Changed:Connect(function(value)
    print("Changed", value)
    print('Changed', value)
end))
Section:AddButton({
    Title = "Read state",
    Title = 'Read state',
    Callback = function()
        Window:SyncState()
        print(state.enabled, Window:GetFlag("GuideMusic", false))
        print(state.enabled, Window:GetFlag('GuideMusic', false))
    end,
})
```

| วิธีใช้ | ผลลัพธ์ |
| --- | --- |
| `Window:GetFlag(name, fallback)` | อ่านค่าหรือใช้ค่าเผื่อเมื่อไม่มีข้อมูล |
| `Window:SetFlag(name, value)` | บันทึกค่า Flag หากต้องการเปลี่ยนหน้าตาของคอนโทรลด้วยให้เรียก `music:Set(true)` |
| `Window:Call(music, "Set", true, true)` | เรียกเมธอดผ่านหน้าต่าง ส่งอาร์กิวเมนต์ต่อท้ายชื่อเมธอด |
| `Window:BindState(state, fields, callback)` | เชื่อม Flag กับคีย์ของตาราง คืนฟังก์ชันยกเลิก ใส่ `{ Key = "volume", Transform = tonumber }` แทนชื่อคีย์เมื่ออยากแปลงค่า |
| `Window:Call(music, 'Set', true, true)` | เรียกเมธอดผ่านหน้าต่าง ส่งอาร์กิวเมนต์ต่อท้ายชื่อเมธอด |
| `Window:BindState(state, fields, callback)` | เชื่อม Flag กับคีย์ของตาราง คืนฟังก์ชันยกเลิก ใส่ `{ Key = 'volume', Transform = tonumber }` แทนชื่อคีย์เมื่ออยากแปลงค่า |
| `Window:SyncState()` | อัปเดตตารางที่ผูกไว้ |
| `Window:ApplyConfigs(true)` | นำ Configs ตอนเริ่มต้นมาใช้กับรายการที่รออยู่แบบเงียบ |
| `Window:RegisterData("Score", 0, print)` | ต้องเปิด Config คืนออบเจ็กต์สำหรับเก็บข้อมูลในโปรไฟล์ อ่านผ่าน `data.Value` และเขียนด้วย `data:Set(10)` |
| `Window:SaveProfile("Practice")`, `Window:LoadProfile("Practice")` | บันทึกและเรียกคืนชุดค่า ดูบท Config |
| `Window:RegisterData('Score', 0, print)` | ต้องเปิด Config คืนออบเจ็กต์สำหรับเก็บข้อมูลในโปรไฟล์ อ่านผ่าน `data.Value` และเขียนด้วย `data:Set(10)` |
| `Window:SaveProfile('Practice')`, `Window:LoadProfile('Practice')` | บันทึกและเรียกคืนชุดค่า ดูบท Config |

### รับเหตุการณ์และคืนทรัพยากร

```lua
Window:Track(Window.VisibilityChanged:Connect(function(visible)
    print("Visible", visible)
    print('Visible', visible)
end))
Window:Track(Window.Closing:Once(function(reason)
    print("Closing", reason)
    print('Closing', reason)
end))
UI:OnCleanup(function()
    print("Session ended")
    print('Session ended')
end)
```

`signal:Connect(fn)` รับทุกครั้ง ส่วน `signal:Once(fn)` รับครั้งเดียว ยกเลิกเองด้วย `connection:Disconnect()` หรือส่งให้ `Window:Track(connection)` ถ้าต้องรอค่าถัดไปให้ใช้ `signal:Wait()` ในงานที่รอได้ สำหรับสัญญาณที่คุณเป็นเจ้าของ `signal:Fire(...)` ส่งค่าและ `signal:DisconnectAll()` ยกเลิกผู้ฟังทุกตัว หลีกเลี่ยงการล้างผู้ฟังของไลบรารี

`UI:Track(resource)` ผูกทรัพยากรกับทั้งเซสชัน `UI:OnCleanup(fn)` ลงทะเบียนงานก่อนจบเซสชัน ใช้ `UI:Unload()` เมื่อเลิกใช้งานทุกหน้าต่าง

[↑ กลับสารบัญ](#shacdn-ui)

---

<a name="config"></a>

## จำค่าที่เลือกไว้ด้วย Config

ตัวอย่างนี้ใช้ `UI`, `Window`, `Tab` และ `Section` จาก [คู่มือเริ่มต้น](#start) วางโค้ดต่อจากจุดที่สร้าง Section

### 1. เปิดการบันทึก

ในตารางที่ส่งให้ `UI:CreateWindow` ใส่ `Config = { Folder = "Shacdn Demo", File = "demo", AutoSave = true }` เพียงครั้งเดียว ถ้าตั้ง `Config = false` ให้เปิดกลับก่อนทดลอง
ในตารางที่ส่งให้ `UI:CreateWindow` ใส่ `Config = { Folder = 'Shacdn Demo', File = 'demo', AutoSave = true }` เพียงครั้งเดียว ถ้าตั้ง `Config = false` ให้เปิดกลับก่อนทดลอง

### 2. เชื่อมสวิตช์กับปุ่ม

`Flag` คือชื่อที่ใช้เก็บค่า เลือกชื่อเฉพาะให้แต่ละช่องและใช้ชื่อเดิมเมื่อเปลี่ยนข้อความบนหน้าจอ

```lua
local sound = Section:AddToggle({
    Title = "เสียงแจ้งเตือน",
    Flag = "DemoSound",
    Title = 'เสียงแจ้งเตือน',
    Flag = 'DemoSound',
    Default = true,
})

Window:Track(sound.Changed:Connect(function(enabled)
    print("เสียงแจ้งเตือน", enabled)
    print('เสียงแจ้งเตือน', enabled)
end))

Section:AddButton({
    Title = "สลับเสียง",
    Title = 'สลับเสียง',
    Callback = function()
        local enabled = Window:GetFlag("DemoSound", true)
        Window:SetFlag("DemoSound", not enabled)
        local enabled = Window:GetFlag('DemoSound', true)
        Window:SetFlag('DemoSound', not enabled)
    end,
})
```

กด **สลับเสียง** แล้วดูสวิตช์เปลี่ยนตาม ค่า `true` ใน `GetFlag` ใช้เฉพาะตอนยังไม่มีค่าบันทึกไว้ ถ้าเคยปิดเสียงไว้จะอ่านได้ `false`

### 3. ทดลองบันทึกและโหลด

```lua
Section:AddButton({
    Title = "บันทึกตัวอย่าง",
    Title = 'บันทึกตัวอย่าง',
    Callback = function()
        if not Window:SaveProfile("Practice") then
            warn("บันทึก Practice ไม่สำเร็จ")
        if not Window:SaveProfile('Practice') then
            warn('บันทึก Practice ไม่สำเร็จ')
        end
    end,
})

Section:AddButton({
    Title = "โหลดตัวอย่าง",
    Title = 'โหลดตัวอย่าง',
    Callback = function()
        if not Window:LoadProfile("Practice") then
            warn("โหลด Practice ไม่สำเร็จ")
        if not Window:LoadProfile('Practice') then
            warn('โหลด Practice ไม่สำเร็จ')
        end
    end,
})
```

ก่อนทดลองส่วนนี้ ให้เปลี่ยน `AutoSave` เป็น `false` แล้วรันใหม่ เพื่อป้องกันค่าใหม่เขียนทับโปรไฟล์ที่เพิ่งบันทึก จากนั้นปิดเสียง กดบันทึก เปิดเสียง แล้วกดโหลด สวิตช์ควรกลับเป็นปิด การโหลดจะเปลี่ยนค่าทั้งโปรไฟล์และตั้งให้โปรไฟล์นั้นเป็นตัวที่ใช้งานอยู่ หากต้องการหน้าจัดการโปรไฟล์สำเร็จรูป ให้เพิ่ม `Tab:AddConfigSettings()` ในแท็บตั้งค่า

ถ้าบันทึกไม่ได้ ให้ตรวจว่าระบบรองรับ `writefile`, `readfile`, `isfile`, `makefolder` และ `isfolder` ครบหรือไม่ ดูพาธได้ด้วย `print(Window.Config:Path())` เมื่อเปิด Config อยู่

### 4. ปิดหน้าต่างและคืนทรัพยากร

`Window:Track` ในตัวอย่างแรกผูกการเชื่อมต่อกับอายุของหน้าต่าง ถ้าเพียงต้องการซ่อน ให้ใช้ `Window:SetVisible(false)` แล้วใช้ `Window:SetVisible(true)` เพื่อแสดงอีกครั้ง เมื่อต้องการเลิกใช้งาน UI ทั้งชุด ให้เรียก `UI:Unload()` จากปุ่ม

```lua
Section:AddButton({
    Title = "ปิด UI",
    Title = 'ปิด UI',
    Confirm = true,
    Callback = function()
        UI:Unload()
    end,
})
```

### 5. อ้างอิง Window.Config

ใช้ `Window:LoadProfile(name)` เมื่อต้องการให้หน้าจอเปลี่ยนตามข้อมูล ใช้ `Window.Config:ReadProfile(name)` เมื่อต้องการอ่านดูก่อน

```lua
local store = assert(Window.Config, "Enable Config first")
local name = store.CleanName("Practice")
local store = Window.Config
if not store then
    warn('Enable Config first')
    return
end
local name = store.CleanName('Practice')
print(store:ProfileFolder(), store:Path())
print(store:Get("DemoSound"), store:GetAutoload())
print(store:Get('DemoSound'), store:GetAutoload())
for _, profile in ipairs(store:ListProfiles()) do
    print(profile, store:ProfileDates(profile))
end
```

| เมธอด | ใช้ทำอะไร |
| --- | --- |
| `Get(key)`, `Set(key, value)` | อ่านและเขียนข้อมูลในหน่วยความจำ ใช้จุดคั่นคีย์ซ้อนได้ |
| `Load()`, `Save()`, `SaveSoon()` | โหลดข้อมูลเข้า store บันทึกทันที หรือจัดคิวบันทึก |
| `Path()`, `ProfileFolder()`, `AutoloadPath()` | พาธไฟล์ โฟลเดอร์ และพาธข้อมูลเริ่มต้น รุ่นนี้ฝัง autoload ไว้ในไฟล์เดียวกัน |
| `ListProfiles()`, `ProfileDates(name)`, `ReadProfile(name)` | ดูรายชื่อ วันที่ และข้อมูลโปรไฟล์ |
| `SaveProfile(name)`, `DeleteProfile(name)` | บันทึกแล้วเลือกโปรไฟล์นั้น หรือลบโปรไฟล์ตามชื่อ |
| `GetAutoload()`, `SetAutoload(name)` | อ่านหรือเลือกโปรไฟล์ตอนเปิด ใช้ `nil` เพื่อยกเลิก |
| `LegacyAutoload()`, `ResolveProfile(identifier)` | อ่านข้อมูลเริ่มต้นรุ่นเก่า หรือค้นชื่อโปรไฟล์และนำเข้าข้อมูลเดิมถ้ามี |
| `DataPath(category, name)`, `ListData(category)` | ดูพาธ JSON หรือรายชื่อข้อมูลในหมวด |
| `WriteData(category, name, value)`, `ReadData(category, name)` | เก็บข้อมูลแยกหมวด เช่น `store:WriteData("Notes", "Today", { Count = 2 })` |
| `WriteData(category, name, value)`, `ReadData(category, name)` | เก็บข้อมูลแยกหมวด เช่น `store:WriteData('Notes', 'Today', { Count = 2 })` |
| `ImportData(category, name, legacyPath)`, `DeleteData(category, name)` | นำเข้าจากพาธเก่า หรือลบข้อมูลหนึ่งรายการ |

ใช้ `store.CleanName(name)` ด้วยจุดก่อนตั้งชื่อโปรไฟล์ ตัวเลือก `AutoSaveProfile = true` ช่วยตั้ง autoload เมื่อยังไม่มีโปรไฟล์เริ่มต้น

[↑ กลับสารบัญ](#shacdn-ui)

---

<a name="features"></a>

## ฟีเจอร์เสริม

### 1. หน้า Overview และการตั้งค่าทั่วไป

เพิ่มส่วนเหล่านี้ครั้งเดียวในแต่ละหน้าต่าง ตัวอย่างแยกแท็บเพื่อให้ทดลองทีละส่วนได้

```lua
local overviewTab = Window:AddTab({ Title = "Overview" })
local overview = UI:AddOverview(overviewTab, { GameName = "Demo" })
local overviewTab = Window:AddTab({ Title = 'Overview' })
local overview = UI:AddOverview(overviewTab, { GameName = 'Demo' })

local settingsTab = Window:AddTab({ Title = "Settings" })
local settingsTab = Window:AddTab({ Title = 'Settings' })
local settings = UI:AddUniversalSettings(settingsTab, {
    CanTeleport = function() return false end,
    Support = {
        { Title = "Help", Description = "ดูวิธีใช้", Icon = "book",
          Callback = function() print("เปิดคู่มือ") end },
        { Title = 'Help', Description = 'ดูวิธีใช้', Icon = 'book',
          Callback = function() print('เปิดคู่มือ') end },
    },
})
```

- `GetLicense()` ใน Overview เป็นตัวเลือกเสริม ให้คืนตารางที่มี `authenticated`, `seconds_left`, `is_premium`, `is_freemium` และ `total_executions` จากระบบสิทธิ์ที่ใช้อยู่
- `Support` รับรายการปุ่มที่เพิ่ม `ActionIcon` ได้ ส่วน `CanTeleport()` ใช้ตรวจความพร้อมก่อนย้ายเกม
- หากต้องการหยุดการอัปเดต ใช้ `overview:Destroy()` หรือ `settings:Destroy()`

### 2. Logs และสถิติ

`UI:CreateLogs(options)` สร้างตัวรายงานอย่างเดียว ส่วน `UI:AddLogs(tab, options)` เพิ่มตัวเลือกบนหน้าจอด้วย ใช้เพียงวิธีเดียวต่อรายงาน

```lua
local logger = UI:CreateLogs({
    Enabled = false,
    Interval = 60,
    Default = { "Session" },
    Default = { 'Session' },
    Providers = {
        Session = function() return { Level = 7 } end,
    },
    Status = "Online",
    Status = 'Online',
    OnResult = function(ok, err) print(ok, err) end,
})
Window:Track(function() logger:Destroy() end)
```

- `UI:LogOptions(options)` เตรียมค่าเฉพาะเกม โดย `Game = "Anime Vanguard"` รองรับ `Presets` สำเร็จรูป ส่วน `Providers` จับคู่ชื่อกับฟังก์ชันคืนข้อมูล
- `UI:LogOptions(options)` เตรียมค่าเฉพาะเกม โดย `Game = 'Anime Vanguard'` รองรับ `Presets` สำเร็จรูป ส่วน `Providers` จับคู่ชื่อกับฟังก์ชันคืนข้อมูล
- `SetPresets(names)` เลือกชุดข้อมูล `SetEnabled(true)` เปิดส่งตามรอบขั้นต่ำ 30 วินาที `Status` รับข้อความหรือฟังก์ชัน ส่วน `OnResult(ok, err)` รับผลการส่งตามรอบ
- `logger:Publish()` ส่งชุดที่เลือกเมื่อเปิดใช้งาน `logger:Send(status, description, fields)` ส่งโดยตรง ทั้งสองมีผลต่อบริการภายนอก ต้องมี `SNS_SEND_LOG` ในระบบและพร้อมส่งข้อมูลจริง
- ใน `AddLogs` กำหนด `PresetFlag` และ `EnabledFlag` เพื่อแยกค่าของตัวเลือกกับสวิตช์

#### ทดลอง Stats Webhook โดยไม่ส่งออก

```lua
local statsTab = Window:AddTab({ Title = "Stats" })
local statsTab = Window:AddTab({ Title = 'Stats' })
local reporter = UI:AddStatsWebhook(statsTab, {
    GameName = "Demo",
    MoneyLabel = "Coins",
    GameName = 'Demo',
    MoneyLabel = 'Coins',
    GetStats = function()
        return { Level = 7, EXP = 200, Money = 500, Gems = 30 }
    end,
    CanSend = function() return true end,
    Send = function(payload)
        print(payload.embeds[1].title)
        return true
    end,
})
```

`GetStats` จำเป็นเสมอ ตัวอย่างแทนที่การส่งด้วย `print` กด **Send stats now** หรือเรียก `reporter:SendNow(true)` เพื่อทดสอบเอง ส่วน `SendNow(false)` ตรวจสวิตช์ก่อนส่ง ใช้ `reporter:Destroy()` เพื่อหยุดรายงาน

### 3. ลองย้ายกลับล็อบบี้เมื่อเกิดปัญหา

```lua
local recovery = UI:AddTeleportRecovery(Tab, {
    LobbyPlaceId = game.PlaceId,
    Default = false,
    Flag = "RetryLobby",
    Flag = 'RetryLobby',
    CanRetry = function() return game:IsLoaded() end,
})
```

ตัวอย่างใช้สถานที่ปัจจุบันเป็นปลายทางและปิดสวิตช์ไว้ก่อน เปลี่ยน `LobbyPlaceId` เป็นเลข Place ID ของล็อบบี้จริงก่อนเปิด ใช้ `CanRetry()` ระบุว่าเมื่อใดให้ลองใหม่ได้ และ `recovery:Destroy()` เพื่อหยุดตัวตรวจจับ

[↑ กลับสารบัญ](#shacdn-ui)
## สำหรับผู้พัฒนาไลบรารี

เมธอดกลุ่มนี้ใช้ภายในซอร์ส ผู้ใช้ทั่วไปเรียกผ่าน API ในบทก่อนหน้าได้เลย

- [Maid](src/Core/Maid.lua) ใช้ `maid:Give(resource)` ลงทะเบียนทรัพยากร, `maid:Connect(signal, fn)` ผูกเหตุการณ์, `maid:Sub()` สร้างกลุ่มย่อย, `maid:Count()` นับรายการ และ `maid:Clean()` หรือ `maid:Destroy()` ล้างทรัพยากร
- [Dynamic Island](src/Components/DynamicIsland.lua) ใช้ `Announce(title, type)` แสดงข้อความและ `SetShown(visible)` สลับการแสดงผล จากสคริปต์ผู้ใช้ให้เรียก `UI:Toast()` พร้อมตารางตัวเลือก และ `Window:SetVisible()` พร้อมค่าบูลีน
- แก้ไลบรารีใน [src](src) แล้วรัน `node build.mjs --check --test` เพื่อตรวจไฟล์ที่สร้างไว้และชุดทดสอบ ดูตัวอย่างเพิ่มเติมใน [tests](tests)

[↑ กลับสารบัญ](#shacdn-ui)
[↑ กลับสารบัญ](#shacdn-ui)
