This page outlines the steps an item goes through when entering a hopper in order.
***
## The item tries to enter the hopper.
Hopplet acts upon two primary Bukkit "events" to initiate filtering behaviour.

`InventoryMoveItemEvent` is where filtering logic is initiated for items coming directly from another inventory, such as a hopper or barrel. `InventoryPickupItemEvent` is triggered when an item enters a hopper by being dropped or otherwise ending up on top of a hopper in the physical world.

It is important to note that vanilla Minecraft only attempts moving items from the first slot in an inventory. Hopplet does not intervene if the item in the first slot has nowhere to go, as that would create hard to understand, undefined behaviour. Players designing a filtering system are expected to give invalid items a path to go, for example a "dump" of unfiltered hoppers leading into chests at the end of your storage room.

## The hopper's filter is compiled.
The filter of the hopper is "compiled" based on the name of the hopper, this compiled filter is cached while the chunk it is part of is loaded. By default, if a hopper has been edited using the Hopplet dialog, and if the filter does not compile correctly, the hopper will not accept any items.

## An "applicability" check is made.
If the hopper that the item entered does not have an explicit filter (no name), and the item is from another inventory, a check is initiated to find a more "applicable" hopper.

This means that the "source" inventory (where the item came from) will have its surroundings searched to see if there is:
1. a hopper below it.
2. a hopper it is leading into.

If one of these exists and it isn't the same as the hopper being acted upon already, the filter of that hopper will be compiled. If there is one, and that filter is found to be more "applicable", and that more applicable hopper has space remaining, the movement to the hopper with no name will be cancelled.

By "applicable" it is meant that this other hopper is *specifically* looking for this kind of item.

This is done for the purpose of meeting user expectations of how filters should act. For instance, if a player creates a chain of hoppers with filters below each, their filter for a specific item type, say `type(stone)`, would take stone, but the subsequent hopper in the chain would also take a stone from the stack each hopper tick.

While that isn't necessarily incorrect behaviour for the unnamed hopper to take stone, it doesn't exactly meet a user's expectations of where an item should go. A filter being present is assumed to mean that the player intends for items to go there first.

## The item is evaluated against the filter.
If the hopper has no explicit filter, it will accept any items.

If there was a filter on the hopper, the item's properties will be evaluated against the filter provided by the user. If the item passes a valid expression in the filter, it will be accepted and the item will enter the hopper.