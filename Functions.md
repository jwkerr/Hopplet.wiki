| Name | Aliases | Argument Type(s) | Description | Example(s) |
| - | - | - | - | - |
| `armor_trim_material` | `trim_material` | [`trim material`](https://jd.papermc.io/paper/26.1.2/org/bukkit/inventory/meta/trim/TrimMaterial.html) | Filters by a trimmed item's trim material. | `trim_material(gold)` |
| `armor_trim_pattern` | `trim_pattern` | [`trim pattern`](https://jd.papermc.io/paper/26.1.2/org/bukkit/inventory/meta/trim/TrimPattern.html) | Filters by a trimmed item's trim pattern. | `trim_pattern(silence)` |
| `book_author` | `author` | `username` | Filters by a written book's listed author. | `author(Fruitloopins)` |
| `book_generation` | `generation` | [`generation`](https://jd.papermc.io/paper/26.1.2/org/bukkit/inventory/meta/BookMeta.Generation.html) | Filters by a book's listed "generation". | `generation(copy_of_copy)` |
| `display_name_contains` | `name_contains` | `string` | Filters for if a display name contains one of the specified strings. | `name_contains(stone, moss)` |
| `display_name_ends_with` | `name_ends_with` | `string` | Filters for if a display name ends with one of the specified strings. | `name_ends_with(map)` |
| `display_name` | `name` | `string` | Filters for if a display name matches one of the specified strings exactly. | `name("Super Secret Access Key")` |
| `display_name_starts_with` | `name_starts_with` | `string` | Filters for if a display name starts with one of the specified strings. | `name_starts_with(mossy, diamond)` |
| `enchantment` | `ench`, `enchant` | [`enchantment`](https://jd.papermc.io/paper/26.1.2/org/bukkit/enchantments/Enchantment.html) | Filters by a specified enchantment and level constraint. | `ench("sharpness >= 4", fire_aspect)` |
| `has_armor_trim` | `is_trimmed`, `trimmed` | | Filters by whether an item has an armor trim. | `trimmed()` |
| `is_edible` | `edible`, `is_food`, `food` | | Filters by whether an item is edible. | `edible()` |
| `is_enchanted` | `enchanted` | | Filters by whether an item has any enchantments. | `enchanted()` |
| `is_fuel` | `fuel` | | Filters by whether an item can be used as fuel in a furnace. | `fuel()` |
| `is_repairable` | `repairable` | | Filters by whether an item can be repaired in an anvil. | `repairable()` |
| `is_smeltalbe` | `smeltable` | | Filters by whether an item can be smelted in a furnace. | `smeltable()` |
| `is_stackable` | `stackable`, `can_stack` | | Filters by whether an item's type can be stacked. | `stackable()` |
| `is_unbreakable` | `unbreakable` | | Filters by whether an item is unbreakable. | `unbreakable()` |
| `item_durability` | `durability`, `dur` | `int`, `string` | Filters by an item's remaining durability as a percentage. | `durability(max, undamaged)`, `durability(>=90)` |
| `item_rarity` | `rarity` | [`item rarity`](https://jd.papermc.io/paper/26.1.2/org/bukkit/inventory/ItemRarity.html) | Filters by whether an item has one of the specified item rarities | `rarity(common)` |
| `material_contains` | `type_contains` | `string` | Filters for if an item's type contains one of the specified strings. | `type_contains(stone)` |
| `material_ends_with` | `type_ends_with` | `string` | Filters for if an item's type ends with one of the specified strings. | `type_ends_with(e)` |
| `material` | `type` | [`material`](https://jd.papermc.io/paper/26.1.2/org/bukkit/Material.html) | Filters for if an item's type matches one of the specified strings exactly. | `type(cobblestone, mossy_cobblestone)` |
| `material_starts_with` | `type_starts_with` | `string` | Filters for if an item's type starts with one of the specified strings. | `type_starts_with(diamond, iron)` |
| `potion_duration` | `duration`, `pot_dur` | `int`, `string` | Filters by a potion's listed duration in ticks. | `duration(>=3600)`, `duration(infinite, unlimited)`, `duration(3600)` |
| `potion_effect` | `effect`, `pot_eff`, `eff` | [`potion effect`](https://jd.papermc.io/paper/26.1.2/org/bukkit/potion/PotionEffectType.html) | Filters by a specified potion effect and amplifier constraint. | `effect("speed = 2", invisibility, instant_health>=1)` |
| `smeltable_by` | | [`inventory type`](https://jd.papermc.io/paper/26.1.2/org/bukkit/event/inventory/InventoryType.html) | Filters by whether an item can be smelted in the specified furnace type, or if it can be smelted by any furnace type if no arguments are specified. | `smeltable()`, `smeltable_by(smoker, blast_furnace)` |
| `source_inventory_type` | `source_type`, `source` | [`inventory type`](https://jd.papermc.io/paper/26.1.2/org/bukkit/event/inventory/InventoryType.html) | Filters by whether an item's source was one of the specified inventory types | `source(barrel)` |
| `tag` | `tagged` | [`item tag`](https://minecraft.wiki/w/Item_tag_(Java_Edition)), [`block tag`](https://minecraft.wiki/w/Block_tag_(Java_Edition)) | Filters for whether an item has one of the specified tags. | `tag(wool)`, `tag(beds)` |
| `thrower` | `thrown_by` | `username`, `uuid` | Filters for whether the thrower of an item was specified as an argument. | `thrower(Fruitloopins, 12BarBruise)`, `thrown_by(fed0ec4a-f1ad-4b97-9443-876391668b34)` |