# Epic Loot integration API

A supported contract for other plugins, so integrating with Epic Loot does not mean Harmony-patching its
internals and re-breaking on every release.

There are two layers, and you can use either:

| | What it is | When to use it |
|---|---|---|
| **`EpicLoot.API`** | A `static partial class` in `EpicLoot.dll`. The actual ABI. | You are comfortable with `Type.GetType("EpicLoot.API, EpicLoot")` and reflection, or you already have your own glue. |
| **`EpicLootAPI`** | A small shim that wraps every endpoint in typed methods and does the reflection for you. Copy its source files into your plugin, or bundle `EpicLootAPI.dll` with ILRepack. | Almost always. [Download it](https://github.com/RandyKnapp/ValheimMods/releases/tag/EpicLootAPI-latest); see [the shim README](../../EpicLootAPI/EpicLootAPI/README.md#installation) for both ways. |

Epic Loot's plugin GUID is `randyknapp.mods.epicloot`. Declare it as a soft dependency:

```csharp
[BepInDependency("randyknapp.mods.epicloot", BepInDependency.DependencyFlags.SoftDependency)]
```

---

## The signature rule

Nothing but primitives, `string`, vanilla/Unity types (`Player`, `ItemDrop.ItemData`, `Vector3`,
`UnityEngine.Object`) and `System.Func`/`Action` built from those ever crosses this boundary. **No Epic
Loot type appears in any signature.** Structured data travels as JSON strings; rarity travels as an `int`.

That is what lets you call the API with no assembly reference at all, and what keeps an internal refactor
from breaking your build.

Two consequences worth knowing before you write glue by hand:

- **`ref`, not `out`.** The shim's reflection transport reads mutated arguments back out of the `object[]`
  that `MethodInfo.Invoke` fills in, which does not work with `out`. Endpoints like `TryGetRarity` take
  `ref int rarity`. The typed shim presents them as normal `out` parameters.
- **Rarity is an `int`.** `0`=Magic, `1`=Rare, `2`=Epic, `3`=Legendary, `4`=Mythic, `5`=Ancient. Call
  `GetRarityCount()` rather than hard-coding 5.

## Versioning

```csharp
API.ApiVersion            // const int, currently 5
API.GetApiVersion()       // same value, as a call
API.GetPluginVersion()    // "0.13.0"
API.GetPluginId()         // "randyknapp.mods.epicloot"
API.HasEndpoint(name)     // feature probe for a specific method
API.GetEndpointNames()    // every public endpoint, for diagnostics
API.SetVerboseLogging(on) // also log routine registrations and reloads; failures are always logged
```

`ApiVersion` is bumped on every additive change and is independent of the plugin version. If you rely on
something newer than the oldest Epic Loot you support, gate it on `HasEndpoint`. Through the shim,
calling a missing endpoint does nothing rather than throwing.

Epic Loot runs `NetworkCompatibility(EveryoneMustHaveMod, VersionStrictness.Patch)` — every client and the
server must run the same patch version. The shim is not subject to that; ship whichever version you
built against.

---

## Migration table

Every row is something at least one released mod does today. The left column is unsupported and has
broken before.

| Instead of patching / reflecting | Call |
|---|---|
| `EpicLoot_UnityLib.InventoryManagement.GetAllItems` / `HasItem` / `CountItem` / `RemoveItem` / `RemoveExactItem` | `RegisterInventoryProvider` |
| `EpicLoot.PlayerExtensions.GetEquipment` (removed) / `GetMagicEquipment` | `RegisterEquipmentProvider` |
| `EpicLoot.Crafting.EnchantCostsHelper.GetSacrificeProducts` (prefix returning false) | `RegisterSacrificeFilter` |
| `EpicLoot.Crafting.EnchantTabController.GetEnchantCosts` (the type no longer exists) | `GetEnchantCostsJson` |
| `EpicLoot.EpicLoot.GetRarityColor` + enumerating the `ItemRarity` enum | `GetRarityColorByIndex`, `GetRarityCount` |
| `EpicLoot.EpicLoot.GetSetItemColor` | `GetSetItemColor` |
| `EpicLoot.ItemDataExtensions.IsMagic` / `GetRarity` | `IsMagicItem`, `TryGetRarity` |
| `m_shared.m_name.StartsWith("$mod_epicloot")` | `IsEpicLootItem` |
| `LootRoller.RollMagicItem` / `RollEffect` / `InitializeMagicItem` / `GetLuckFactor` via a publicized DLL | `TryMakeMagicItem`, `RollMagicItemJson`, `GetLuckFactor` |
| `UniqueLegendaryHelper.TryGetLegendaryInfo` / `GetSetForLegendaryItem` | `GetLegendaryInfoJson`, `GetLegendaryIDs` |
| `MagicItemComponent.SetMagicItem` | `ApplyMagicItemJson`, or `TryMakeMagicItem` |
| Cloning a prefab, building a `MagicItem` and saving it onto the clone, or making `EtchedRunestone{Rarity}` by name | `CreateMagicItem` |
| `LootRoller.RollLootTable` / `RollLootTableAndSpawnObjects` via a publicized DLL | `RollLootTable`, `DropLootTable` |
| Patching `EpicLootDropsHelper.OnCharacterDeath` or the ragdoll loot patches to stop a creature's Epic Loot drops | `SetCreatureLootEnabled`, `AddCreatureLootFilter` |
| `MagicItemEffectDefinitions.GetAvailableEffects` / `AllDefinitions` | `GetAvailableEffectTypes`, `GetAllMagicEffectTypes` |
| Polling for "did this item change?" | `AddMagicItemChangedListener` |
| Reflecting or patching `MagicTooltip`, `MagicItem.GetTooltip`, `GetSetTooltip`, or parsing `item.GetTooltip()` for Epic Loot's lines | `GetItemTooltipData` |
| Transpiling Epic Loot's tooltip builders to change a line | `AddTooltipEditor` |
| Patching `InventoryGrid.CreateItemTooltip` / `PatchOnHoverFix` around Epic Loot to draw your own tooltip | `SetTooltipOverride` |
| Reflecting on Epic Loot's socket key setting or tooltip internals so your container's Use press and Epic Loot's shard slots share the inventory | `RegisterItemContainer`, `IsShardSlotPress` |

Reading Epic Loot's BepInEx config entries directly is **not** promoted to the API and remains unsupported.

---

## Queries

All null-safe and non-throwing. Note that the underlying extension methods are not — `GetRarity` throws
for a non-magic item — which is why `TryGetRarity` exists.

```csharp
bool   IsMagicItem(ItemDrop.ItemData item);
bool   TryGetRarity(ItemDrop.ItemData item, ref int rarity);
int    GetRarityCount();
string GetRarityColorByIndex(int rarity);          // "#AA55FF"
string GetRarityDisplayNameByIndex(int rarity);    // "$mod_epicloot_Epic"
string GetItemRarityColor(ItemDrop.ItemData item); // the colour this item's name is drawn in
string GetItemDisplayName(ItemDrop.ItemData item); // the magic name, or the vanilla one; not localized
string GetItemDecoratedName(ItemDrop.ItemData item, string colorOverride = null);   // the same in a colour tag
string GetSetItemColor();                          // the colour of set pieces and set lines (API 3)
bool   IsEpicLootItem(ItemDrop.ItemData item);
bool   IsShardStone(ItemDrop.ItemData item);
bool   IsRunestone(ItemDrop.ItemData item);
bool   IsMagicCraftingMaterial(ItemDrop.ItemData item);
bool   IsUnidentified(ItemDrop.ItemData item);
bool   CanBeMagicItem(ItemDrop.ItemData item);
bool   ItemHasMagicEffect(ItemDrop.ItemData item, string effectType, bool includeSocketed);
List<string> GetAllMagicEffectTypes();
string GetMagicItemEffectDefinition(string type);                 // its magiceffects.json entry, "" if there is none
string GetEnchantCostsJson(ItemDrop.ItemData item, int rarity);   // [{ "Item": prefab, "Amount": n }]
string GetSacrificeProductsJson(ItemDrop.ItemData item);
string GetMagicItemJson(ItemDrop.ItemData itemData);
```

`IsUnidentified` matters: an unidentified item reports `true` from `IsMagicItem`, but its effects are not
revealed yet and should not be shown or acted on.

Through the shim these are extension methods:

```csharp
using EpicLootAPI;

if (!EpicLoot.IsLoaded()) return;

if (item.IsMagicItem() && item.TryGetRarity(out ItemRarity rarity))
{
    string colour = EpicLoot.GetRarityColor(rarity);
}
```

---

## Active effects

What a player's enchantments add up to: worn gear, shards and runestones in its sockets, gear from equipment
providers, and set bonuses.

```csharp
// The player's total, optionally leaving out one worn item
float GetTotalPlayerActiveMagicEffectValue(Player player, string effectType, float scale,
                                           ItemDrop.ItemData ignoreThisItem = null);
bool  PlayerHasActiveMagicEffect(Player player, string effectType, ref float effectValue, float scale = 1f,
                                 ItemDrop.ItemData ignoreThisItem = null);

// The player's total while attacking with this weapon
float GetTotalActiveMagicEffectValueForWeapon(Player player, ItemDrop.ItemData item, string effectType, float scale);
bool  HasActiveMagicEffectOnWeapon(Player player, ItemDrop.ItemData item, string effectType, ref float effectValue);

// The player's total, or with a null player the item's own value
float GetTotalActiveMagicEffectValue(Player player, ItemDrop.ItemData item, string effectType, float scale);
bool  HasActiveMagicEffect(Player player, string effectType, ItemDrop.ItemData item, ref float effectValue);

// Set bonuses only
float GetTotalActiveSetEffectValue(Player player, string effectType, float scale);

// Every active effect, or only those of one type: one { "EffectType", "EffectValue" } JSON string each
List<string> GetAllActiveMagicEffects(Player player, string effectType = null);
List<string> GetAllActiveSetMagicEffects(Player player, string effectType = null);      // set bonuses only

// Uniques and sets
bool  HasLegendaryItem(Player player, string legendaryItemID);
bool  HasLegendarySet(Player player, string legendarySetID, ref int count);             // the whole set
```

- `scale` multiplies the result. Percentage effects store 16 for 16%, so pass `0.01f` to get a fraction.
- Ask on the machine of the player you are asking about. Other players' gear is not known there, so their
  totals come back as 0.
- For a weapon, the other weapon held is left out. A weapon that is not equipped counts in place of the ones
  held now. With a null player you get the weapon's own value.
- With a player, the `Has...` calls are true when the total is not 0. With a null player they are true when the
  item has the effect, even one worth 0. Before Epic Loot 0.16.3, `HasActiveMagicEffect` with a null player always
  set the value to 0.
- Totals are cached, so they are cheap to read every frame. The two `GetAll...` lists are built on every call.
- Through reflection, pass every argument, including the optional ones.

Through the shim:

```csharp
float bonus = player.GetTotalActiveMagicEffectValue(EffectType.ModifyAttackSpeed, 0.01f);

if (EpicLoot.HasActiveMagicEffectOnWeapon(player, weapon, "MyEffect", out float value)) { /* ... */ }
```

---

## Providers

The core of the API: contribute to what Epic Loot considers available, instead of patching the methods
that ask.

Every registered delegate runs inside a try/catch. One that throws is logged with your id — always, not
gated by Epic Loot's logging config, because it is your bug — and treated as contributing nothing. A
broken integration degrades to vanilla behaviour; it does not break the enchanting table.

### Inventory providers

Widen the enchanting table's view of the player's inventory: nearby containers, a backpack, a remote
stash. A cost is spent from the enchanting table's own storage first, then from the player's own inventory,
and only the shortfall is charged to providers, in registration order.

```csharp
API.RegisterInventoryProvider(
    id:              "my.plugin.guid",
    getItems:        () => NearbyContainerItems(),          // may be null
    countItem:       name => CountInContainers(name),       // by m_shared.m_name
    removeItem:      (name, amount) => TakeFromContainers(name, amount),  // returns amount removed
    removeExactItem: (item, amount) => TakeExact(item, amount));

API.UnregisterInventoryProvider("my.plugin.guid");
```

- `getItems` must return **live instances**, not copies. Epic Loot needs instance identity to preserve
  magic data, and it de-duplicates against what the player already holds.
- `removeExactItem` must match **by reference**, not by name. Matching by name will consume the wrong
  enchanted item.
- `removeItem` / `removeExactItem` return how many they actually removed; returning more than requested is
  clamped.

#### Saving items changed in place

What `getItems` offers is also what the table may *change*: Enchant, Augment, Rune Etch, a Rune Extract in
a Reduce mode, Set Etch, a Set Extract that strips the set, and Disenchant all rewrite the target item
rather than consuming it. Epic Loot writes the change to your instance, but only you can save it where it
lives. A vanilla chest does not save on its own here, and it re-reads its ZDO after anyone opens it, so an
unsaved change is undone after the materials were spent (a disenchant also hands back the socketed stones
first, so the revert duplicates them).

```csharp
API.RegisterInventoryProvider("my.plugin.guid", ...);           // first
API.RegisterInventoryProviderSaveHandler("my.plugin.guid", item =>
{
    Container chest = FindContainerHolding(item);
    if (chest == null || !chest.m_nview.IsOwner()) return false;  // Epic Loot logs that it may not last
    chest.GetInventory().Changed();                                // Container.OnContainerChanged saves it
    return true;
});
```

- It runs on the frame of the change, right after Epic Loot re-checked (through `getItems`) that you still
  offer the item. Before paying for an in-place change Epic Loot asks `getItems` again, so a container that
  reloaded since the list was built fails that check instead of taking the materials.
- **Do not reload the container before saving.** A reload (`Container.Load`) replaces every item instance
  from the ZDO and discards the change you were handed.
- Without a save handler your items are still offered for in-place changes, and the first one logs a
  warning naming your id. Players can keep a provider's items to spending only by listing its id under the
  server setting `Spend-Only Storage Mods` (Enchanting Table section), which defaults to
  `Azumatt.AzuCraftyBoxes`. Listed providers still supply materials and runes and can have items
  sacrificed or identified.
- `GetRegisteredProviders()["InventorySave"]` lists the providers with a save handler.

### Equipment providers

Contribute equipped items for magic effect resolution — extra equipment slots, quick slots, an equipped
backpack. These feed `PlayerExtensions.GetMagicEquipment`, so contributed items count toward effect
totals, set bonuses, tooltips and shard socketing alike. Non-magic items are filtered out for
you, so returning everything is fine.

```csharp
API.RegisterEquipmentProvider("my.plugin.guid", player => MyExtraSlots(player));

API.UnregisterEquipmentProvider("my.plugin.guid");
```

Contributed items also get their equip effect visuals — the auras and particle effects worn on the
player, such as `Glowing`. Those are reconciled against `GetMagicEquipment` after every equipment
change, so an item in your slot lights up exactly like one in a vanilla slot; you do not need to attach
or remove anything yourself.

Epic Loot memoizes effect totals per player and invalidates only on vanilla `Humanoid.EquipItem` /
`UnequipItem`. If your slots change outside those methods, tell it:

```csharp
API.InvalidatePlayerEffectCache(player);
```

Without that call, stale totals keep being served after a slot change. The same call also refreshes the
worn equip effect visuals, so it is the one signal to send whenever your slot contents move.

### Sacrifice filters

Veto sacrificing specific items — typically one equipped in a slot Epic Loot cannot see, which would
otherwise be destroyed by accident. Returning `false` yields no sacrifice products, which hides the item
from the Sacrifice tab.

```csharp
API.RegisterSacrificeFilter("my.plugin.guid", item => !IsInMyQuickSlot(item));

API.UnregisterSacrificeFilter("my.plugin.guid");
```

Called for every item the tab evaluates, so keep it cheap.

### Item containers

For mods that turn an item into a container opened with Use from the inventory (a backpack, a quiver, a
pouch). Epic Loot opens an item's shard slots with the player's Socket Overlay Shortcut (E by
default) or the gamepad gesture (RT + X by default). Register your items so Epic Loot leaves plain Use over
them to you: Keep Inventory Open Over Items stops swallowing it there, and a shortcut the player set to only
the Use key no longer opens their shard slots. Containers built on Backpacks' `ItemContainer` are
recognised without registering.

```csharp
API.RegisterItemContainer("my.plugin.guid", item => IsMyQuiver(item));

API.UnregisterItemContainer("my.plugin.guid");
```

If your own `InventoryGui.Update` prefix opens the container, and it can run before Epic Loot's, leave the
press alone when it is Epic Loot's:

```csharp
ItemDrop.ItemData item = gui.m_playerGrid.GetItem(mousePosition);
if (API.IsShardSlotPress(item))
{
    return; // Epic Loot opens this item's shard slots
}
```

`IsShardSlotPress` only reads input, so it gives the same answer before Epic Loot's handler runs. It is
false for an item without shard slots, so your gesture keeps working there. The check you register is
called on inventory key presses and tooltip draws; one that throws is logged and removed.

`API.GetRegisteredProviders()` returns the registered ids grouped by family, for diagnostics.

---

## Drawing your own item slots

Epic Loot decorates the vanilla inventory grid and hotkey bar with **transpilers**. If your plugin
reimplements `InventoryGrid.UpdateGui` or `HotkeyBar.UpdateIcons` — a prefix returning `false`, say —
the original body never runs, so neither does the decoration, and your slots show no rarity background.
A postfix on those methods cannot fix it for you: Epic Loot has no way to tell which of your elements
holds which item.

Call this once per element instead, from wherever you fill it in:

```csharp
API.ApplyMagicItemBackground(element.m_go, element.m_equiped, item, inventoryGrid: false);
```

- Pass `null` for `item` to clear a slot you are emptying.
- `inventoryGrid: true` also draws the rune marker of a set piece or unique and the unique item effects; `false` is the hotbar treatment.
- Child images are created the first time a slot actually needs one, so it is safe to call every frame
  and calling it for empty slots costs nothing.

That call expects an inventory slot's layout. For an item icon anywhere else (a recipe row, a list of your own),
pass the object holding the icon's `Image`:

```csharp
API.ApplyMagicItemBackgroundToIcon(iconObject, item);
```

The background is added behind the icon, at the icon's size, so the icon needs a parent object. Pass `null` for
`item` to hide it. It is also safe to call every frame.

---

## Item tooltip (API 3)

Epic Loot works out its part of an item's tooltip once, as data, and draws it from that data. You can read
the data, change it before Epic Loot draws it, or take over drawing the inventory tooltip yourself.

```csharp
string GetItemTooltipData(ItemDrop.ItemData item, int qualityLevel, bool includeDetails, bool localize);
bool   AddTooltipEditor(string id, Func<ItemDrop.ItemData, string, string> editor);
bool   RemoveTooltipEditor(string id);
bool   SetTooltipOverride(string ownerId, bool overriding);
bool   IsTooltipOverridden();
string GetItemTooltipWithoutEpicLoot(ItemDrop.ItemData item, int qualityLevel, bool crafting,
                                     float worldLevel, int stackOverride);
```

### The data

`GetItemTooltipData` returns JSON, or `""` for a null item or before a local player exists.
`qualityLevel < 1` means the item's own quality. `includeDetails` fills what Epic Loot shows while Shift is
held. `localize` runs the text fields through the game's localization; ids, kinds and colours are never
localized.

The data is **Epic Loot's part of the tooltip only**: the title and rarity, the stat lines magic can change,
effects, sockets, sets, shard and set-rune previews, and the key hints. Plain vanilla lines (crafter,
teleport, food, ...) are not in it. A trimmed example for an enchanted sword:

```json
{ "Schema": 1, "Quality": 3, "IncludeDetails": false,
  "Kind": "Magic", "IsMagic": true, "Title": "<color=#2BFFFF>Sharp Iron Sword</color>",
  "Rarity": 1, "RarityName": "$mod_epicloot_rare", "RarityColor": "#2BFFFF", "ItemTypeName": "iron sword",
  "MaterialRarity": -1, "Description": "$item_sword_iron_description",
  "Stats": [
    { "Id": "$item_weight", "Value": 0.8, "Modified": false },
    { "Id": "$inventory_slash", "Value": 81.2, "Min": 64.9, "Max": 81.2, "Modified": true },
    { "Id": "$item_staminause", "Value": 12.0, "Modified": false } ],
  "Effects": [
    { "EffectType": "ModifyPhysicalDamage", "Value": 16, "Text": "+16% Physical Damage",
      "Marker": "Plain", "RollMin": 10, "RollMax": 20 } ],
  "Sockets": { "Count": 2, "Used": 1, "Open": 1, "Entries": [
    { "SourcePrefab": "Red_Rare_ShardStone", "Rarity": 1, "EffectType": "AddFireDamage", "Value": 5,
      "Text": "+5 Fire Damage", "State": "Active", "StackMultiplier": 1, "Removal": "Free" } ] },
  "Sets": [], "Hints": [ { "Id": "socket_open", "Text": "[<color=yellow><b>Left Control + E</b></color>] $mod_epicloot_press_socket" } ],
  "Extra": [] }
```

- `Kind`: `Magic`, `Shard`, `SetRune`, `Chisel` (Brokkr's Gift), `Runestone`, `MagicMaterial` or `Mundane`.
  `IsMagic` is true when Epic Loot draws the whole tooltip.
- `Stats` are keyed by the vanilla label token they are drawn with (`$item_weight`, `$inventory_slash`,
  `$se_runstamina`, ...). A line is in the list exactly when Epic Loot draws it. `Modified` says magic
  changed it. `Secondary` is the figure in brackets (stack weight, block power at skill, the player's total on
  a modifier line); `Min`/`Max` are a damage line's roll range, or durability as current / maximum. `Variant`
  marks the special lines: `Bloodlust`, `Indestructible`, and `Percent` for the second `$item_healthuse` line.
- Effect `Marker` is `Plain`, `Augmented` or `Tempered`. Socket `State` is `Active`, `InactiveRune` (rune
  socketing is off) or `InertShard`. `Removal` is `Free`, `BreakOnly` or `Locked`.
- `Sets` holds the vanilla set first when an item is in both kinds. Each has its pieces and bonuses, with
  `Active`, the `Tier` an active bonus applies at, and the description and activation key with details.
  `SetColor` is the colour the set label, set sections and set rune lines are drawn in (the player's Set
  Item Color setting, also `GetSetItemColor()`).
- `UniqueLabel` is the "<Rarity> Unique Item" line of a named unique that is not a set piece, else null, and
  `UniqueColor` the colour it is drawn in (the player's Unique Item Color setting).
- `Hints` are drawn in order under the tooltip. `Id` is `container_open` (how another mod's container
  opens, such as a BowsBeforeHoes quiver), `socket_open` (the player's shard slot shortcut, or the gamepad
  gesture while a gamepad is in use), `chisel` (how to use Brokkr's Gift) or `effect_details`.
- Rarities are indices, as everywhere in this API (`-1` for none).

The shim mirrors all of it as `ItemTooltipData` and friends, so `item.GetTooltipData()` hands you objects.

### Changing what Epic Loot draws

An editor gets the data as JSON and returns the edited JSON, or `null` to leave it. Epic Loot's own tooltip,
Auga's and `GetItemTooltipData` all see the edited data. Change a value, remove an effect or a hint, or add a
line to `Extra`:

```json
"Extra": [ { "Anchor": "AfterEffects", "Text": "<color=#7fff7f>Forged by my mod</color>" } ]
```

`Anchor` is `AfterHeader`, `AfterStats`, `AfterEffects`, `AfterSet` or `End` (an unknown anchor goes at the
end; on an item Epic Loot does not draw itself, every added line does).

- Editors run in registration order, each getting what the one before returned.
- They run when an item's tooltip is first shown and whenever its data changes while it stays shown, not
  every frame, so an editor may only depend on the item and the data it is given. Return `null` to leave
  the data as it is.
- The data an editor gets is unlocalized, as Epic Loot draws it.
- One that throws or returns something that is not tooltip data is removed from the chain and logged;
  register it again to put it back.
- Plain vanilla lines are not in the data, so an editor cannot change them; patch vanilla for those.

Through the shim: `EpicLoot.AddTooltipEditor(id, (item, data) => { ...; return data; })`.

### Drawing the tooltip yourself

`SetTooltipOverride(yourGuid, true)` tells Epic Loot your plugin draws the inventory item tooltip. While any
plugin holds the override:

- `InventoryGrid.CreateItemTooltip` runs as vanilla, and the `ItemDrop.ItemData.GetTooltip` calls made inside
  it return vanilla's text.
- Epic Loot leaves the inventory tooltip's box alone: no resizing, no scrollbar, no Ctrl comparison box.
- That is all it changes. `GetTooltip` anywhere else (vanilla's crafting panel, other plugins' windows, Epic
  Loot's own panels) keeps Epic Loot's text, set section and crafting material line.
- Draw Epic Loot's part from `GetItemTooltipData`, and include the `Hints`, or players never learn how to
  open sockets. For the rest of the item's text, call `GetItemTooltipWithoutEpicLoot`: it is `GetTooltip`
  with Epic Loot switched off for that one call (other plugins' additions stay). `qualityLevel < 1` and
  `worldLevel < 0` mean the item's own, `stackOverride` `-1` its own stack.

Every claim and release is written to the log at info level whatever the logging settings, naming the
plugin, so a player's log shows who took the tooltip over. Calling it again with the same state does
nothing. Release it with `false` when your plugin turns its tooltip off.

---

## Events

Add and remove listeners with plain method calls, so a reflection-only consumer can subscribe without
binding to an event field.

```csharp
API.AddMagicItemChangedListener((item, reason) => { /* ... */ });
API.AddLootGeneratedListener(item => { /* ... */ });
API.AddBountyCompletedListener((player, monsterId) => { /* ... */ });
API.AddAdventureDataChangedListener(() => { /* ... */ });          // API 2, see Bounties below
API.AddBountyTargetSlainListener(json => { /* ... */ });          // API 2, see Bounties below

API.RemoveMagicItemChangedListener(listener);
API.RemoveLootGeneratedListener(listener);
API.RemoveBountyCompletedListener(listener);
API.RemoveAdventureDataChangedListener(listener);
API.RemoveBountyTargetSlainListener(listener);
```

Keep the delegate you added and pass that same one to remove it; a second, identical lambda removes nothing.

`OnMagicItemChanged` fires on **every** magic-data write, with a reason token from `API.ChangeReason`:

| Token | Raised by |
|---|---|
| `Enchant` | Enchanting an item at the table |
| `Augment` | Locking in or applying an augment |
| `Disenchant` | Sacrificing a magic item (the component is dropped) |
| `Rune` | Rune extract, rune enhance, and the item reduction that follows an extract |
| `Temper` | A tempering success or failure |
| `Socket` / `Unsocket` | Adding or removing a shard/runestone |
| `AddSocket` | A chisel adding shard slots to an item |
| `LootRoll` | A magic item rolled as loot, including via `TryMakeMagicItem` |
| `Transfer` | Magic effects carried onto a crafted item |
| `Create` | A new item made by `CreateMagicItem` (API 4), before it is in any inventory |
| `Unspecified` | A write with no dedicated call site |

`Unspecified` is the catch-all raised from `MagicItemComponent.SetMagicItem`, the single funnel every
magic-data write passes through — so coverage is complete even for paths that have no semantic token.
Writes that happen while an item is *loading* do not raise anything; otherwise every item entering the
world would notify you at world load.

The item's new magic data is already committed when your listener runs. A listener that throws is logged
and does not stop the other listeners or the game action.

---

## Bounties (API 2)

Accepted bounties live in each character's save, not on the server, so a mod that wants to show them to
other players (a party or guild mod, say) reads them on the owner's client and sends them on itself.

```csharp
string GetActiveBounties();   // JSON array, the local player's bounties in this world
int    GetBountyPinType();    // Minimap.PinType as int, -1 before the minimap starts
bool   AddAdventureDataChangedListener(Action listener);        // local client
bool   AddBountyTargetSlainListener(Action<string> listener);   // server / listen host
```

`GetActiveBounties` lists the bounties that are `InProgress` (being hunted) or `Complete` (finished, reward
not yet claimed):

```json
[{ "Id": "Bounty.123.4.BlackForest.Troll", "PlayerId": 123, "MonsterId": "Troll", "Name": "Troll",
   "Biome": "BlackForest", "X": 512.0, "Y": 31.5, "Z": -880.0, "Radius": 47.25, "State": "InProgress",
   "Slain": false, "Adds": [{ "MonsterId": "Greydwarf", "Count": 2 }],
   "RewardIron": 2, "RewardGold": 0, "RewardCoins": 0, "Interval": 4 }]
```

- `X/Y/Z` and `Radius` describe the circle the owner's map shows. The creatures spawn somewhere inside it,
  picked later by whichever machine gets near, so the exact spot is not known in advance.
- `Name` is localized on the owner's client. An add's `Count` is how many are still alive.
- Anyone may kill a bounty's creatures, and the kill always credits the owner, even when the owner is offline
  (the server keeps it until they log in).

`AdventureDataChanged` fires after every write of the local player's adventure data: accepting, a kill,
completing, claiming or abandoning a bounty, buying a treasure map or finding its chest, replayed offline
kills, and the routine save with the character. It has no payload, and the routine save means it can fire
with nothing changed, so read `GetActiveBounties` and compare.

`BountyTargetSlain` fires on the server for every bounty creature that dies, owner online or not, with
`{ "BountyId", "PlayerId", "MonsterId", "IsAdd" }`. That is how a server-side mod keeps an offline owner's
bounty up to date. It also fires for the leftover creatures of an abandoned bounty, which no longer credit
anyone.

Pins drawn with `GetBountyPinType()` get Epic Loot's bounty icon, and the large map's bounty filter button
hides them along with Epic Loot's own.

---

## Loot generation

```csharp
bool   TryMakeMagicItem(ItemDrop.ItemData item, int rarity, float luck, string legendaryID);
string RollMagicItemJson(int rarity, ItemDrop.ItemData item, float luck);
bool   ApplyMagicItemJson(ItemDrop.ItemData item, string magicItemJson);
float  GetLuckFactor(Vector3 position);
int    RollEffectCountForRarity(int rarity);
List<string> GetLegendaryIDs(int rarity);
string GetLegendaryInfoJson(string legendaryID);
List<string> GetAvailableEffectTypes(ItemDrop.ItemData item, string magicItemJson, int rarity);
string AddLootTables(string json);
bool   UpdateLootTables(string key, string json);
```

`TryMakeMagicItem` is the one-call path: it reproduces the whole drop flow — effect selection, socket
count, unique and set-piece assignment, randomized wear, display name — and raises both `LootRoll` and
`OnLootGenerated`. Check `CanBeMagicItem` first. Passing an unknown `legendaryID`, or one whose
requirements do not fit the item, **fails the roll** rather than silently downgrading it.

To inspect before applying, use `RollMagicItemJson` then `ApplyMagicItemJson`.

Uniques and sets are not tied to one rarity: each carries a `Rarities` list in `legendaries.json`, and any
rarity can be enabled. `GetLegendaryIDs(rarity)` returns every unique and set piece enabled at that
rarity (empty where none are). `AddLegendaryItem(type, json)` and `AddLegendarySet(type, json)` accept any
rarity name; `type` is only the default for an entry whose json has no `Rarities`. `HasLegendarySet`
reports the number of distinct pieces worn, and returns true once enough are worn for every set bonus, at
any mix of rarities.

`AddLootTables` returns an opaque key; pass it back to `UpdateLootTables` to replace what you added.
Registrations are cached and re-applied whenever `loottables.json` reloads or a dedicated server pushes
its copy, so they survive both. (`LootRoller.Initialize` clears the table map, which is why the re-apply
matters — the same contract the content-registration endpoints have always had.)

The JSON takes the same table shape as `loottables.json` — `LeveledLoot` levels plus the optional
`StarScaling`, `Modifiers` and `StarMultiplier` — documented in [LootTables.md](LootTables.md). A table
in the deprecated flat form (`Drops`/`Loot` directly on the table) is still accepted and converted to a
level 1 entry, with a one-time warning in the log. A creature you give a table this way is never touched by
the creature sorter, which only fills in creatures that have none.

---

## Creating items (API 4)

```csharp
ItemDrop.ItemData CreateMagicItem(string requestJson, ref string error);
```

Makes a new item carrying exactly the magic you ask for: a reward with set effects, a quest item, a runestone
with one specific effect. `TryMakeMagicItem` rolls; this writes what was asked. Returns the item, or null with
the reason in `error`.

```json
{
  "Prefab": "SwordIron",
  "Runestone": false,
  "Rarity": 2,
  "Effects": [ { "EffectType": "ModifyDamage", "EffectValue": 12 }, { "EffectType": "ModifyAttackSpeed" } ],
  "LegendaryID": "",
  "SetID": "",
  "DisplayName": null,
  "SocketCount": null
}
```

| Field | Meaning |
|---|---|
| `Prefab` | Any item prefab name. Ignored when `Runestone` is true. |
| `Runestone` | Create an etched runestone of `Rarity` instead, so you never build its prefab name. |
| `Rarity` | Rarity ordinal, as everywhere else in the API. |
| `Effects` | Written in order. An `EffectValue` is written as given; leave it out (or null) to roll it from the item's range, the way a loot roll would. |
| `LegendaryID` | A unique or set piece. A known one also fills in `SetID` and the item's name, and its guaranteed effect values set the range a missing value rolls in. |
| `SetID` | A set to join. With no `LegendaryID`, Epic Loot picks the piece this item fits, the way Set Etch does, or the set's first piece when none fits. On a runestone with no effects, this makes a set rune. |
| `DisplayName` | Null for the unique's name, else a generated name. Runestones are named when shown, so they store none unless you give one. |
| `SocketCount` | Shard slots, clamped to 0–6. Null rolls them as loot would (none for an item that cannot take slots). Runestones always get 0. |

**Nothing is checked against the rules a roll follows.** Item type, rarity, exclusivity and whether a unique
fits the item are all ignored, and items that never roll magic are accepted. An effect type Epic Loot does not
know is kept as well: it does nothing, and the tooltip shows it as unknown. Only a request that cannot be
built is refused: unreadable JSON, a rarity out of range, a prefab that does not exist, an effect without a
type, or a NaN or infinite value. A valueless effect (Indestructible, Weightless, ...) reads as 1 whatever you
write. A set rune should carry no effects; with effects it is also a normal rune.

The item is not placed anywhere, and nothing about it is randomized except the values and slots you left
out: durability is full and no `OnLootGenerated` event fires, since it is not loot. Add it with
`Inventory.AddItem(item)`, or drop it with `ItemDrop.DropItem`. The write raises `OnMagicItemChanged` with the
`Create` reason. Call it once ObjectDB is ready (in a world, or from `ItemManager.OnItemsRegistered`).

The shim wraps it as `CreateMagicItem(MagicItemRequest, out string error)`, plus `CreateRunestone(rarity,
effectType, value)` and `CreateSetRune(rarity, setID, legendaryID)`.

---

## Rolling a loot table (API 5)

```csharp
List<ItemDrop.ItemData> RollLootTable(string requestJson, Vector3 position, ref string error);
List<GameObject>        DropLootTable(string requestJson, Vector3 position, ref string error);
```

Rolls one of Epic Loot's loot tables the way a kill of that creature would: the table's drop chances and star
scaling for the level, rarity with luck, the drop-type mix (Item, Shard Stone, Unidentified and Materials drop
ratios), and gating by the local player's progress. `RollLootTable` returns the loot in no inventory yet;
`DropLootTable` drops it at `position`, scattered as a kill's drops are, and returns the objects. Both return
null with the reason in `error` when refused, and an empty list when the roll legitimately gave nothing.

```json
{
  "Table": "Tier4Mob",
  "Level": 2,
  "Luck": 0.25,
  "Rolls": 1,
  "BonusRolls": false,
  "NoItems": false,
  "NoShards": true,
  "NoUnidentified": false,
  "NoMaterials": false
}
```

| Field | Meaning |
|---|---|
| `Table` | A loot table as `loottables.json` names it: a creature prefab (`Troll`), a template (`Tier3Mob`) or a chest (`TreasureMapChest_Meadows`). |
| `Level` | The creature level the roll is for: 1 has no stars, 2 is one star. Defaults to 1. |
| `Luck` | A luck factor, as `GetLuckFactor` returns. Leave it out to use the luck at `position`: the world setting plus nearby players' Luck. |
| `Rolls` | How many times to roll the table, 1 to 50. Defaults to 1. |
| `BonusRolls` | Also roll Prosperity's extra rolls for players near `position`, as a kill does. Off by default. |
| `NoItems` | No gear or other items the table picks. Runestones and Brokkr's Gift count as items. |
| `NoShards` | No shardstones, whether the table names one itself or a drop would turn into one. |
| `NoUnidentified` | No unidentified items. |
| `NoMaterials` | No enchanting materials, whether the table names them itself or a drop would turn into them. |

A blocked kind is left out of the drop-type mix, so a drop that could have become it becomes one of the allowed
kinds instead. A drop that can only come out as a blocked kind (a shard the table names, with `NoShards`) drops
nothing. Blocking all four is refused.

`position` sets the luck when the request has none, Prosperity, the biome a shardstone or unidentified item is
drawn from, and where `DropLootTable` drops. It is a separate parameter because Unity's `Vector3` does not
survive JSON.

**Gating reads the local player.** Which items may drop depends on that player's known recipes, crafted items,
kills and the world's boss keys, as every drop does. A machine with no local player (a dedicated server) is
refused, since every gated item would fall back: ask the rewarded player's client to roll. Rolling a boss's own
table keeps its full tier under Progressive Gating, as the boss's kill does. Each magic item raises
`OnLootGenerated` and a `LootRoll` change.

Refused: unreadable JSON, a missing or unknown `Table`, `Level` below 1, `Rolls` out of range, a non-finite
`Luck`, all four kinds blocked, no world loaded, no local player.

The shim wraps them as `RollLootTable(LootTableRequest, Vector3, out string error)` and `DropLootTable(...)`.

---

## Creature loot (API 5)

```csharp
bool SetCreatureLootEnabled(Character character, bool enabled);
bool IsCreatureLootEnabled(Character character);
bool AddCreatureLootFilter(Func<Character, bool> filter);
bool RemoveCreatureLootFilter(Func<Character, bool> filter);
```

Stops Epic Loot adding loot to a creature, decided before anything rolls. That covers everything Epic Loot adds
to a death: its loot table roll and Prosperity's extra rolls, Lucky Loot (both its bonus magic rolls and the
multiplied vanilla drops), Riches, Headhunter's extra trophy, the boss per-player trophies and keys, and the Fuling
coin scale. The creature's vanilla drops stay as vanilla and other mods make them, and kills still count for
bounties and Progressive Gating.

`SetCreatureLootEnabled(creature, false)` marks one creature. It is stored on the creature's ZDO, so it holds
through saves, reloads and owner changes. Only the creature's owner can write it, so call it where you spawned
the creature; it returns false (and logs why) on any other machine. `IsCreatureLootEnabled` reads that mark.

A filter is asked each time a creature dies, once per death, on the machine that owns it; return false to stop
Epic Loot's drops for that creature. Any machine can own a creature, so register the filter on every machine. A
filter that throws is logged once and counts as allowing the drops. Filters are not part of
`IsCreatureLootEnabled`, since they only answer at death.

```csharp
API.AddCreatureLootFilter(creature => !MyArena.IsArenaSpawn(creature));
```

---

## Content registration

The older half of the API — adding magic effects, abilities, uniques and sets, material conversions,
sacrifices, bounty targets, secret stash items and treasure maps — is unchanged and documented with worked
examples in [the shim README](../../EpicLootAPI/EpicLootAPI/README.md).

Each takes one entry as JSON, in the shape of Epic Loot's own config file:

| Add | Change later | JSON is an entry of |
|---|---|---|
| `AddMagicEffect(json)` | `UpdateMagicEffect(key, json)` | `magiceffects.json` |
| `AddAbility(json)` | `UpdateAbility(key, json)` | `abilities.json` |
| `RegisterProxyAbility(json, delegates)` | `UpdateProxyAbility(key, json, delegates)` | `abilities.json` |
| `AddLegendaryItem(type, json)` | `UpdateLegendaryItem(key, json)` | `legendaries.json`, a unique or set piece |
| `AddLegendarySet(type, json)` | `UpdateLegendarySet(key, json)` | `legendaries.json`, a set |
| `AddMaterialConversion(json)` | `UpdateMaterialConversion(key, json)` | `materialconversions.json` |
| `AddSacrifice(json)` | `UpdateSacrifice(key, json)` | `enchantcosts.json`, `DisenchantProducts` |
| `AddBountyTarget(json)` | `UpdateBountyTarget(key, json)` | `adventuredata.json`, `Bounties.Targets` |
| `AddSecretStashItem(type, json)` | `UpdateSecretStashItem(key, json)` | `adventuredata.json`, the trader list named by `type` |
| `AddTreasureMap(json)` | `UpdateTreasureMap(key, json)` | `adventuredata.json`, `TreasureMap.BiomeInfo` |

- `Add...` and `RegisterProxyAbility` return a key for the matching `Update...`, or null if the entry was not added.
- `Update...` returns false for an unknown key or bad JSON. Send the whole entry, not only what changed: a number
  or switch you leave out goes back to its default.
- An ability whose `ID` already exists is refused. A magic effect whose `Type` already exists replaces the old one.
- For uniques and sets, `type` is a rarity name (see [Loot generation](#loot-generation)). For
  `AddSecretStashItem` it is `Materials`, `RandomItems`, `OtherItems`, `Gamble` or `Sale`.

`RegisterAsset(name, asset)` gives a sprite, prefab or texture of yours a name that these entries can use, such as
an ability's `IconAsset`. It returns false if the name is taken.

**Recipes are deprecated.** `AddRecipe`, `AddRecipes` and `UpdateRecipes` (and the shim's `CustomRecipe`)
are marked `[Obsolete]`: Epic Loot removed `recipes.json` in 0.13.0 and no longer ships a recipe config,
so there is nothing left for them to register into. Add recipes with Jotunn's `ItemManager` instead.

Two hooks there are worth calling out because they take callbacks rather than JSON:

- **`RegisterMagicEffectRequirement(name, predicate)`** — a custom gate for a magic effect, referenced from
  the effect's `Requirements.ExternalRequirements`. Enforced on **every** path, including shard socketing
  (unlike the built-in host-item gating, which socketing deliberately skips).
- **`RegisterProxyAbility(json, delegates)`** — an ability whose behaviour lives in your assembly.

Registrations survive config reloads and server config pushes: the API caches them and re-applies them on
each `OnSetup*` event.

There is also a non-code route that needs no plugin at all — the JSONPath patch engine reading
`<BepInEx>/config/EpicLoot/patches/*.json`. See `config-patches/` for examples. Use it when you only need
to change data.

---

## Testing your integration

Epic Loot ships a console command that exercises the API from in-game:

```
magicapi version     — API version, plugin version, endpoint and rarity list
magicapi query       — every read-only endpoint against the held item
magicapi providers   — registered inventory/equipment/sacrifice provider ids
magicapi events      — toggle a logging listener for change and loot events
magicapi roll <n>    — TryMakeMagicItem on the held item
magicapi create <prefab|rune> <rarity> [Effect[=value] ...] [set=<SetID>] [unique=<LegendaryID>]
                     — CreateMagicItem into your inventory; an effect without =value is rolled
magicapi table <table> [level=N] [luck=F] [rolls=N] [bonus] [drop] [noitems] [noshards] [nounidentified] [nomaterials]
                     — RollLootTable (or DropLootTable in front of you); each result to the BepInEx log
magicapi noloot [prefab]         — toggle Epic Loot drops for the nearest creature, or a filter for a prefab
magicapi tooltip [details]        — the held item's tooltip data and its text without Epic Loot, to the BepInEx log
magicapi tooltipoverride on|off   — claim the item tooltip as a test plugin
magicapi tooltipedit on|off       — a test editor that adds a line and drops the first effect
```

`magicapi events` writes to the BepInEx log, so you can confirm your listener would have fired and with
which reason token.
