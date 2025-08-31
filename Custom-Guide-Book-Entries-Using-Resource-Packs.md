## 📖 Custom Guide Book Entries
The Guide Book in this mod has
all of its content defined in JSON files, which means you can add new entries simply by creating a resource pack.

## 📂 Folder Structure
Guide entries are stored inside:
`assets/<namespace>/guide_entries/` \
For this guide we’ll use the example namespace `my_pack.`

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
* entry_id → Unique ID for the entry (with namespace).

* category → Category this entry belongs to entities, items, blocks (make sure to use one of these 3 otherwise it won't work)

* title → Translation key for the entry’s title.

* button_text → Translation key for the menu button.

* pages → Array of pages (each with text_content and optional images).

## ✍ Text Content
`text_content` is an array of strings, usually translation keys from your lang file. \
Empty strings (`""`) can be used to insert blank lines.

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

* type → "item", "texture", "cycling_item", or "cycling_texture".

* Position → x, y.

* Size → width, height.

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
("type": "item" works for blocks too!)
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
    "my_pack:textures/gui/cow_frame1.png",
    "my_pack:textures/gui/cow_frame2.png",
    "my_pack:textures/gui/cow_frame3.png"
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
Cycles between multiple items/blocks).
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
## 💡 Tips
* For square images keep the size between 16x16 to 96x96 for best results. (if your image is not square you can do something like 24x48 but make sure to use mutiples of 8 like 16,24,32 etc.)
* Both items and blocks are supported by `"type": "item"` since it uses the item model of the block.
* Use `""` inside `text_content` for blank lines.
* The book also supports <a href="https://minecraft.wiki/w/Formatting_codes" target="_blank" rel="noopener noreferrer">formatting</a> via legacy § codes in your language files. (§ codes are deprecated by mojang and will be changed in the future but for now they work fine with the book)
* If you are not sure about something i recommend looking at the mod's repository to see how i've done it. (_or ask in the discord :)_)

That’s it! \
Just drop your JSON into `assets/my_pack/guide_entries/` inside a resource pack and it will appear in-game. (of course you also need to have the mod installed)\
I hope this helped!

_If you do decide to make a resource pack or an addon for the mod, feel free to message me on <a href="https://discord.gg/3Cx2NHdpef" target="_blank" rel="noopener noreferrer">Discord</a> — I’d love to see what you make :)_