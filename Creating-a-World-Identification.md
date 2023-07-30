Supported dimensions are registered through the data pack registry `multiverse:world_identification`.

Place your file here: `<pack folder>\data\<namespace>\multiverse\world_identifications\<name>.json`

## The World Identification Layout
Below is a list of each field and their possible values:
- `dimension`: The linked dimension. ex: `minecraft:overworld`, `multiverse:tangled`
- `number`: The dimensional number shown in the world hopper. Min: 0, Max: 9999. ex: `114`, `2715`
- `name`: The visible name of the dimension. Can be a string or an object. ex: `"The End"`, `{"translate": "item.minecraft.cooked_beef"}`
- `environment`: A description of the environment. Defaults to `Safe`. Can be a string or an object. ex: `"Safe"`, `{"text": "Toxic", "color": "dark_red"}`
- `dangerLevel`: A level of danger. Defaults to `Low`. Can be a string or an object. ex: `"Medium"`, `{"text": "High", "color": "dark_red"}`
- `requiredCharges`: How much amethyst it takes to travel to using the world hopper. Min: 1, Max: 64. ex: `2`, `64`, `5`
- `warningLines`: A list of text to be displayed as a warning. Defaults to an empty list. ex: `["This dimension has a corrosive ocean.", "Exploration is not advised."]`, `["If you go here, you will simply die."]`
- `rarity`: How common your dimension is with a dimensional pearl. Accepted values: `"common"`, `"rare"`, `"epic"`, `"legendary"`. Epic and Legendary dimensions can't be obtained through trading, and Legendary dimensions can't be viewed in the world hopper.
- `icon`: The item displayed in the world hopper for this dimension. If item doesn't exist, no item will display. Format: `{"item": "<item id>", "data": {<item nbt data (optional)>}}`
- `imageCount`: How many images to cycle through in the world hopper. Defaults to 1. Images supplied by resource pack to directory `<pack folder>\assets\<dimension namespace>\textures\gui\dimensions\<dimension id>\<number>.png`. If there is no image for a dimension, a placeholder image is used instead.
- `requiredMod`: The mod id of any mod requirements. Optional. ex: `twilightforest`, `the_aether`

[World Identification Example (Twilight Forest)](https://pastebin.com/WGv19sD3)