# Modded Item Category and Filter Support
RecipeBrowser provides `Mod.Call` functionality to allow modders to provide additional filters and categories to the Recipe Browser menus. `Mod.Call` allows for mods you communicate with each other and cooperate, more info on `Mod.Call` can be learned from the [tModLoader wiki](https://github.com/tModLoader/tModLoader/wiki/Expert-Cross-Mod-Content#call-aka-modcall-intermediate). The most common reason to want to integrate with Recipe Browser is for adding support for your Weapon class. This guide will go through each `Mod.Call` pattern and corresponding arguments in detail below.

# Mod.Calls
All Mod.Call listed are expected to be used before Mod.AddRecipes, which means you should integrate with RecipeBrowser in Mod.PostSetupContent. As the current `Mod.Call` patterns all operate only on the client, be sure to check `if(!Main.dedServ)` first. See the complete examples below to see this in action.

## Current
These `Mod.Call` patterns are the currently available patterns.

### AddItemCategory
`"AddItemCategory", string SortName, string Parent, Texture2D Icon, Predicate<Item> belongs`    
Adds an item category with the given `SortName` displayed on hover. If `Parent` is null or empty, the category will be added to the top row of the Recipe Browser category and filter UI. If `Parent` matches an existing category, this category will be a sub-category. Exisiting categoreis can be found on [SharedUI.cs](https://github.com/JavidPack/RecipeBrowser/blob/master/SharedUI.cs#L380). `Icon` should be a 24x24 icon in a similar style to the existing icons. This `Icon` is the image used for the button the user can click on. `belongs` should return true is the provided `Item` belongs to the category.

### AddItemFilter
`"AddItemFilter", string FilterName, string Parent, Texture2D Icon, Predicate<Item> passesFilter`    
Adds an item filter. The parameters work the same as `AddItemCategory`, but `Parent` is currently unused.

# Weak Reference Approach
Yet to be implemented.

# Examples

### AddItemCategory -- Adding a Weapon Class
Here is a complete example of how to get your boss in the boss log:
```cs
public override void PostSetupContent() {
	Mod mod = ModLoader.GetMod("RecipeBrowser");
	if (mod != null && !Main.dedServ) {
		mod.Call(new object[5]
		{
			"AddItemCategory",
			"MyWeaponClass",
			"Weapons",
			GetTexture("RecipeBrowserMyWeaponClassWeaponIcon"), // 24x24 icon
			(Predicate<Item>)((Item item) =>
			{
				if (item.damage > 0)
				{
					return item.modItem is MyWeaponClass;
				}
				return false;
			})
		});
	}
}
```