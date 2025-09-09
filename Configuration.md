Stash does not enforce any specific definition of what an item is in your project, but it requires a properly configured **Item Adapter** that acts as an interface allowing the system to interact with your items properly.

While defining an adapter is **mandatory**, it is all you need to do in terms of configuration.

# Defining an adapter

By default, Stash provides a basic adapter in the Stash/config/StashBaseAdapter folder. You have two options here:

1. Edit the default StashBaseAdapter (simpler, provides already a sensible and simple setup)
2. Create a new adapter somewhere else in your project by copy / pasting the contents of StashBaseAdapter, and giving it a name of your choice. In this case, you should open Stash/config/stash_config and replace the macro value to point to your own class instead of StashBaseAdapter.

Regardless of the above, you need to ensure that the methods provided in StashBaseAdapter are all defined as described below.

# Adapter methods

the adapter has to define the following methods:

### equals 
**(item_a, item_b)**

Should return true if the two items are considered equal. In general, a simple comparison is enough if your items are immutable (represented as numbers, strings, or as static struct references).

**Examples:**

```gml
// Assuming your items are strings, numbers or references to a global struct database
equals = function(_item_a, _item_b) {
    return _item_a == _item_b;
}
```

```gml
// Assuming your items are mutable, unique structs (imagine something like ]
equals = function(_item_a, _item_b) {
    return _item_a.id == _item_b.id;
}
```
