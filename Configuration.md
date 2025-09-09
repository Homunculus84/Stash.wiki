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

Should return true if the two items passed as arguments are considered equal. In case of structs, this should be considered a loose comparison, not strict equality (for example, two separate structs both holding an "iron_pickaxe" should be considered equal even if their durability differs).

**Examples:**

```gml
// If your items are strings, numbers, or reference an immutable struct database
equals = function(_item_a, _item_b) {
    return _item_a == _item_b;
}
```

```gml
// If your items are structs with an id attribute
equals = function(_item_a, _item_b) {
    return _item_a.id == _item_b.id;
}
```

### stacks_with
**(item_a, item_b)**

Similarly to equals, this compares two items returning whether they are allowed to stack or not. Unlike equals though, you generally want this to perform a strict comparison. For example, two items may be the same base item, but have different attributes like durability or enchantments, in which case you probably don't want them to stack if they differ.

**Examples:**

```gml
// If your items are strings, numbers, or reference a static struct database, a simple comparison is enough
stacks_with = function(_item_a, _item_b) {
    return _item_a == _item_b;
}
```

### stack_size
**(item)**

Given an item, should return the maximum number of those items that can be held in a single stack.
The value does not necessarily derive from the specific item, if all the items in your game have the same maximum stack size, you can return an hardcoded value.

**Examples:**

```gml
// Assuming your items have a max_stack attribute
stack_size = function(_item) {
    return _item.max_stack;
}
```

### clone
**(item)**

Should return an independent copy of an item.
In general, if your items are immutable (like strings, numbers, or reference a static strict database), you can safely return the item itself.
Otherwise, you should provide a copy using variable_clone or similar functions.

**Examples:**

```gml
// Assuming your items are mutable structs
clone = function(_item) {
    return variable_clone(_item);
}
```

### serialize
**(item)**

Should convert an item into a persistent format suitable for saving to disk or sending over
a network. Typically returns a simple numeric / string identifier or a serializable struct.

**Examples:**

```gml
// Assuming your items are structs with an id attribute
serialize = function(_item) {
    return _item.id
}
```

### deserialize
**(serialized_item)**

Converts a persistent representation of an item (as result of serialize()) back into a live item object.

**Examples:**

```gml
// Assuming you store items in a centralized database
deserialize = function(_serialized_item) {
    return global.items[$ _serialized_item];
}
```
