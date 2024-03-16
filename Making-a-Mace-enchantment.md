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
