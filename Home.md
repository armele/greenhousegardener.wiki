**Greenhouse Gardener** is a MineColonies add-on that lets your colony grow beyond the limits of the biome in which it is located. Build a new Greenhouse building and and let the Horticulturist maintain temperature and humidity using colony-supplied materials so your farmer can grow biome-specific crops.

Grow exotic crops in controlled environments, expand your food production with cucumbers, spinach, and broccoli. Make new delicious foods, and unlock greenhouse improvements through MineColonies research.

Support is through the Trade Post family of mods on Discord at: https://discord.gg/zQ3TUkYW7g

## Greenhouse
The Greenhouse building staffs the Horticulturist role, whose job is to maintain a custom biome for biome-specific crops using the materials configured for that purpose. Biome-maintained crops are designated by placing a Climate Control Unit under the associated Minecolonies Field block (the scarecrow). See below for more details.

### Building a Climate-Controlled Field
You can build your own field for Greenhouse biome maintenance; it does not need to be part of the Greenhouse schematic.
* Build a normal MineColonies farm field using a Field block (scarecrow).
* Place a Climate Control Hub directly beneath the Field block. It must be exactly one block below the scarecrow.
* Cover the field’s entire registered crop area with a roof. Every block column in the field must have overhead cover between 1 and 20 blocks above field level.
* Make at least 75% of those roof columns glass or another valid greenhouse-roof material. Ordinary solid blocks can close the remaining columns, but they do not count toward the 75% requirement. Domum blocks that include glass also count as glass for the 75% measure.
* Ensure the Horticulturist can walk to the Field block and all four corners of the registered field.
* Open the Greenhouse’s Biome Settings, claim the field, choose its temperature and humidity, and save your changes.
* Configure and supply the required temperature and humidity adjustment materials so the Horticulturist can produce the necessary Climate Control Units (CCU).

All vanilla glass colors count as greenhouse roofing. Glass panes do not count unless the modpack adds them to the greenhouse-roof tag. Domum Ornamentum blocks may count when one of their component materials is a valid greenhouse-roof material.

#### Important Placement Notes
The roof is checked against the field boundaries registered by MineColonies (not simply the area that happens to contain farmland). If the field fails validation, confirm its actual boundaries and make sure every column, including the corners, is covered.

Keep fields using different climates at least 8 blocks apart, measured between their crop-area edges. Biome conditioning extends invisibly beyond each field, so nearby fields with different settings can interfere with one another. Adjacent fields are safe if they always use the same temperature and humidity.

Do not remove or replace the Climate Control Hub after claiming the field. Without the hub, the Greenhouse releases the field and restores its natural biome. A field can be claimed by only one Greenhouse at a time, and each Greenhouse has a limited field capacity.

Climate-controlled fields require continuing maintenance. If the roof becomes invalid or the Horticulturist runs out of climate materials, the field will eventually return to its natural biome—after 5 colony days by default—and its selected seed will be cleared.

## Ranch
The Ranch building staffs the Rancher, who knows how to take care of any animals that the base MineColonies herders don't handle. Note that vanilla mechanics still apply (so, for example, wolves and llamas have to be tamed before they can be bred). This is primarily intended for compatibility with add-on mods that add additional animals, and by default Naturalist and Let's Do: Wilder Nature compatibility are included by default.  Other mods can have their animal compatibility datapacked in.  See [this documentation](https://github.com/armele/greenhousegardener#datapack-customization-for-modpack-authors) for more detail.