Making an enchantment for Macelib is simple. Simply use `ItemTags.MACE_ENCHANTABLE` as the enchantment target.

```
import consular.macelib.lib.tags.ItemTags;
import net.minecraft.enchantment.Enchantment;
import net.minecraft.entity.EquipmentSlot;

public class TestEnchantment extends Enchantment {
    protected TestEnchantment(Enchantment.Rarity weight, EquipmentSlot ... slotTypes) {
        super(weight, ItemTags.MACE_ENCHANTABLE, slotTypes);
    }
}
```
**Remember to register it like so!**
```
public class TestEnchantments {
    public static final Enchantment TEST_ENCHANTMENT = registerEnchantment("test_enchantment", new TestEnchantment(Enchantment.Rarity.RARE, EquipmentSlot.MAINHAND));

    private static Enchantment registerEnchantment(String name, Enchantment enchantment) {
        return Registry.register(Registries.ENCHANTMENT, new Identifier(MaceLib.MODID, name), enchantment);
    }

    public static void registerEnchantments(){
        MaceLib.LOGGER.info("registered enchantments");
    }
}
```

