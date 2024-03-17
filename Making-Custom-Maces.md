To make a custom mace, simply register it as a MaceItem like so:

The MaceItem class has 3 arguments, base damage, the item used to repair it, and the durability.

*Base damage affects how much damage scales from falls*

*You can set the repairing item to null if you don't want one*

```
public class TestItems {
    public static Item DIAMOND_MACE = registerItem("diamond_mace", new MaceItem(4 /* Base Damage */, Items.DIAMOND /* Repairing Item */, 250 /* Durability */));


    private static Item registerItem(String name, Item item){
        return Registry.register(Registries.ITEM, new Identifier(MaceLib.MODID, name), item);
    }

    public static void registerItems(){
        MaceLib.LOGGER.info("Registering items");
    }
}
```
Now you have an item that behaves like a mace, however Macelib cannot yet identify it for enchanting. To fix this, you must add your mace to the maces tag located in "macelib/tags/items/maces.json"

![image](https://github.com/ConsularAtol/macelib/assets/83845237/e7f2948b-0557-4dac-97ce-4efde0210d46)
```
{
    "values": [
      "macelib:diamond_mace"
    ]
  }
```
And there you have it! You now have a custom mace that supports enchantments both vanilla and modded!