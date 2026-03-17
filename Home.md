# Vanilla Setup

### $${\color{red}This\space tutorial\space only\space works\space for\space Domix's\space Creatures\space 1.7.0\space -\space 1.10.1}$$

### 📂 Base Folder Structure for Resource Packs
In this guide, we’ll use the namespace `my_pack`. <br>
`My Pack` is the root (main folder) of the resource pack. <br><br>
(_I recommended to change both the namespace and the root folder name to your own.
Namespace name must be lowercase and use underscores `_` instead of empty spaces,
while the root folder name can use uppercase, lowercase, and empty spaces._)
```
My Pack
├── pack.mcmeta
├── assets
│   └── my_pack
│       ├── guide_entries
│       ├── lang
│       └── textures
│           └── gui
```

### 📝 pack.mcmeta
Minecraft resource packs require the `pack.mcmeta` file to function.
This file tells the game what version the pack is compatible with (`pack_format`) and shows your description in the in-game resource pack selection.
When updating your resource pack to a new Minecraft version, you may need to update the `pack_format` number. This number can be found in the official Minecraft changelogs:
[Minecraft Changelogs](https://feedback.minecraft.net/hc/en-us/sections/360001186971-Release-Changelogs?page=1#articles)

```
{
    "pack": {
        "pack_format": 34,
        "description": "my pack"
    }
}
```

(`"pack_format": 34` is for Minecraft 1.21.1)

---

<br><br><br><br><br><br>

---

# 📖 Custom Guide Book Entries
The Guide Book in this mod defines all of its content through JSON files, meaning you can easily add new entries by creating a resource pack.

## 📂 Folder Structure
Inside your resource pack, guide entries are stored under:
`assets/<namespace>/guide_entries/`

Example:

`assets/my_pack/guide_entries/pig_entry.json` \
`assets/my_pack/guide_entries/cow_entry.json`

## 📝 JSON Format
Each JSON file must follow this structure:

```
{
  "entry_id": "my_pack:pig_entry",
  "category": "entities",
  "title": "guide.title.my_pack.pig",
  "button_text": "guide.title.my_pack.pig",
  "pages": [
    {
      "text_content": [
        "guide.entry.my_pack.pig_page1"
      ],
      "images": []
    }
  ]
}
```

Required Fields
* `entry_id` → Unique ID for the entry (with namespace).

* `category` → Category this entry belongs to. Must be one of these 3: entities, items, blocks (This determines which main tab the entry appears under in the guide book.)

* `title` → Translation key for the entry’s title.

* `button_text` → Translation key for the menu button.

* `pages` → Array of pages (each with text_content and optional images).

## ✍ Text Content
`text_content` is an array of strings, usually translation keys from your lang file. \
Empty strings `""` can be used to insert blank lines.

Example:

```
"text_content": [
  "guide.entry.my_pack.cow_page1_line1",
  "",
  "guide.entry.my_pack.cow_page1_line2"
] 
```

And in `assets/my_pack/lang/en_us.json`:

```
{
  "guide.entry.my_pack.cow_page1_line1": "Cows are peaceful animals.",
  "guide.entry.my_pack.cow_page1_line2": "They provide milk and leather."
}
```
## 🖼️ Images
Each image object must include:

* `type` → "item", "texture", "cycling_item", or "cycling_texture".

* `position` → x, y.

* `size` → width, height.

**1. Static Texture**
```
{
  "type": "texture",
  "id": "my_pack:textures/gui/pig_icon.png",
  "x": 0,
  "y": 100,
  "width": 48,
  "height": 48
}
```
**2. Static Item** \
"type": "item" (works for blocks too!)
```
{
  "type": "item",
  "id": "minecraft:wheat",
  "x": 20,
  "y": 75,
  "width": 32,
  "height": 32
}
```
**3. Cycling Texture** \
Cycles between multiple images.
```
{
  "type": "cycling_texture",
  "ids": [
    "my_pack:textures/gui/cow_icon.png",
    "my_pack:textures/gui/cow_icon_baby.png"
  ],
  "frame_duration_ticks": 40,
  "x": 10,
  "y": 100,
  "width": 96,
  "height": 48
}
```
You have to specify the duration before the image changes to the next in ticks (20 ticks = 1 second). \
I find that 40 ticks (2 seconds) works best, but feel free to experiment with different values.

**4. Cycling Item** \
Cycles between multiple items/blocks.
```
{
  "type": "cycling_item",
  "ids": [
    "minecraft:wheat",
    "minecraft:apple",
    "minecraft:stone_block"
  ],
  "frame_duration_ticks": 40,
  "x": 10,
  "y": 100,
  "width": 32,
  "height": 32
}
```
## 🌍 Translations
Please make sure to use translations instead of writing text directly in your entry files. \
You can do this by including a lang file in: `assets/my_pack/lang/en_us.json` (for US english)

Example entry file:
```
"text_content": [
  "guide.entry.my_pack.pig_page1" ⬅ _translation key inside the entry json_
]
```
Example lang file:
```
{
  "guide.entry.my_pack.pig_page1": "Pigs are pretty cool" ⬅ _the translated text that will appear in the guide book_
}
```

---

### ✅ **The final resource pack structure should look like this**
```
My Pack
├── pack.png
├── pack.mcmeta
├── assets
│   └── my_pack
│       ├── guide_entries
│       │   ├── pig_entry.json
│       │   └── cow_entry.json
│       ├── lang
│       │   └── en_us.json
│       └── textures
│           └── gui
│               ├── pig_icon.png
│               ├── cow_icon.png
│               └── cow_icon_baby.png 
```

---

## 💡 Tips
* Your actual image file (the `.png`) can be any resolution you want - even something large like `500×500`.
However, the `width` and `height` values you define in your entry JSON determine how big it appears inside the book.
For best results, keep those display sizes between `16×16` and `96×96` for square images. If your image isn’t square, something like `24×48` or `24×64` also works well.<br>
(_I recommend keeping the width/height values in your JSON as multiples of 8 - 16, 24, 32, etc._)<br><br>
* To give your pack an icon, include a `pack.png` file in the root of your pack.<br><br>
* When making the mcmeta file, make sure the file ends with `.mcmeta` not `.txt` / correct `pack.mcmeta` / incorrect `pack.mcmeta.txt`<br><br>
* Both items and blocks are supported by `"type": "item"` since it uses the item model of the block.<br><br>
* Use `""` inside `text_content` for blank lines.<br><br>
* The book also supports <a href="https://minecraft.wiki/w/Formatting_codes" target="_blank" rel="noopener noreferrer">formatting</a> via legacy § codes in your language files. (_§ codes are deprecated by Mojang and will be changed in the future but for now they work fine with the book_)<br><br>
* If you are not sure about something i recommend looking at the mod's repository to see how i've done it. (_or ask in the discord :)_)<br><br><br>

---
That’s it! <br>
Just drop your JSON files into `assets/my_pack/guide_entries/` inside a resource pack, and they’ll appear in-game. (_of course you also need to have the mod installed_)

_If you do decide to make a resource pack or an addon for the mod, feel free to message me on <a href="https://discord.gg/3Cx2NHdpef" target="_blank" rel="noopener noreferrer">Discord</a> — I’d love to see what you make :)_
