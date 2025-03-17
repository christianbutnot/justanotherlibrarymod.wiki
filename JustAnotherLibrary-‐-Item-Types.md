# **ITEM TYPES**

## Item Types are a feature added to JustAnotherLibrary which provides a custom tooltip to the items that are created using the itemtypes, telling the player "Hey! This is what I exist for!".

### Examples
In ProgressionUtils, we have various items from crafting, resources, utilities, and more. They are displayed with these tooltips created by the Item Types like so:
![{A06587D9-A895-493F-8589-53761A0BC04E}](https://github.com/user-attachments/assets/03ac2167-a51a-4885-bc8b-a1b32b6dcde8)
![{54A693D6-776A-46E3-A2BB-69BB98206D8E}](https://github.com/user-attachments/assets/cb65bf2a-99cf-49c0-aeb4-f050cfbca262)
![{273DD6E9-CC3B-447B-9696-DBC953C7CEBF}](https://github.com/user-attachments/assets/c9788ab5-414d-49f3-bce4-5d3e5a271592)


## How Do I use them?
Presuming you have JALM as a repository in your workspace, you can then call the ItemTypes class like so

### 1.20.1 FORGE

_public static final RegistryObject<Item> BROKEN_CHESTPLATEPLATE = ITEMS.register("broken_chestplate",_
			_() -> new CommonItem(new Item.Properties().stacksTo(16)));_

### 1.21.4 NEOFORGE

_public static final DeferredItem<Item> BROKEN_CHESTPLATEPLATE = ITEMS.register("broken_chestplate",
			() -> new CommonItem(new Item.Properties().stacksTo(16).setId(ResourceKey.create(Registries.ITEM,
					ResourceLocation.fromNamespaceAndPath(Main.MODID, "broken_chestplate")))));_

This snippet is the registry for the Broken Chestplate Item. Instead of it calling to be a " () -> new Item", it calls as a "() -> new CommonItem". This makes it so the item will display as a _Common Item_ instead of just a vanilla item.



