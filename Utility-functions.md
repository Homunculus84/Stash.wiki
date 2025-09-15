The functions allow you to work with a Stash array as a whole, instead of relying on single stack operations.

### stash_add
**(stash, quantity, item)**

Adds an amount of a specific item to the specified stash, splitting it over multiple stacks if required. Priority is given to non-full stacks of the provided item, and then to empty stacks (if any).

Returns the quantity actually added in total into the stash.

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| stash | Array |  | Stash to add the items into |
| quantity | Real |  | Quantity to add |
| item | Any |  | Item to add |

**Returns:** Real

### stash_add_ext
**(stash, quantity, item, max_size, [template])**

Works exactly like stash_add, but may expand the stash as required and up to max_size in order to fit all the items (effectively creating new StashStacks at the end of the array).

You can optionally pass a StashStack instance as template for the new stacks, which will be cloned along with its rules and events when adding new StashStacks to the array (this triggers the create event for the cloned stack). Note that if the template is not empty, the item and quantity in the clone will simply get overwritten.

Returns the quantity actually added in total into the stash.

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| stash | Array |  | Stash to add the items into |
| quantity | Real |  | Quantity to add |
| item | Any |  | Item to add |
| max_size | Any | Real | Maximum size of the stash |
| [template] | StashStack | new StashStack() | StashStack template |

**Returns:** Real

**Examples**

```gml
stash = []; // Creates an empty stash
stash_add_ext(stash, 64, "healing_potion", 2); // Tries to add 64 healing potions, creating up to two new stacks in the process if required.
```

### stash_count
**(stash, [item])**

Returns the quantity of a certain item in the stash. If no item is provided, returns the quantity of all the items in the stash.

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| stash | Array |  | Target stash |
| [item] | Any | undefined | Item to count |

**Returns:** Real

### stash_create
**(size, [template])**

Creates and returns a new Stash array initialized at the specified size with either empty StashStacks, or as clones of the provided template. 
It's worth noting that this is equivalent to creating a standard array and inserting instances of StashStacks manually, with the exception that this function will automatically trigger the template "create" event (if set).

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| size | Real |  | Target stash |
| [template] | StashStack | new StashStack() | Template for initializing the stash slots |

**Returns:** Array

**Examples**

```gml
stash = stash_create(10, new StashStack(1, "healing_potion")); // Creates a Stash where every slot holds 1 unit of healing_potion
```

### stash_deserialize
**(serialized_stash, [template])**

Returns a new stash from serialized data (as returned by stash_serialize()). 

Optionally, a StashStack template can be passed, which will be used as base to be cloned (essentially allowing specifying rules and events).

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| serialized_stash | Struct |  | Serialized stash struct |
| [template] | StashStack | new StashStack() | Template for initializing the stash slots |

**Returns:** Array

### stash_exists
**(stash, item)**

Returns whether at least 1 unit of the an item exists inside the stash, or false otherwise.

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| stash | Array |  | Target stash |
| item | Any |  | Item to search |

**Returns:** Boolean

### stash_find
**(stash, item)**

Returns the position (index) of the first item matching the provided one inside the Stash array.
If the item is not in the Stash, returns -1.

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| stash | Array |  | Target stash |
| item | Any |  | Item to search |

**Returns:** Real

### stash_pack
**(stash)**

This function will remove all empty StashStacks from the Stash array, resizing it to fit. 
Useful for dynamic size inventories.

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| stash | Array |  | Target stash |

**Returns:** N/A

### stash_print
**(stash)**

Outputs the Stash contents to the console (useful for debugging).

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| stash | Array |  | Target stash |

**Returns:** N/A

### stash_remove
**(stash, quantity, item)**

Tries to remove the specified quantity of the specified item form the Stash as a whole.
Returns the amount of items actually removed.

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| stash | Array |  | Target stash |
| quantity | Any |  | Quantity to remove |
| item | Any |  | Item to remove |

**Returns:** Real

### stash_resize
**(stash, new_size, [template])**

Resizes the Stash to the new specified size, shrinking or expanding it as required.
Shrinking simply removes the extra stacks from the end of the array.
Expanding adds either new StashStack instances at the end or clones of the specified template (if provided).

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| stash | Array |  | Target stash |
| new_size | Real |  | New size for the stash |
| [template] | StashStack | new StashStack() | Stack to clone in case of expansion |

**Returns:** N/A

### stash_serialize
**(stash)**

Returns a serialized version of the stash as a struct that can be saved to file (using json_stringify for example) or sent over the network.

Note that this does not save the stack events and rules, since those reference functions. 

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| stash | Array |  | Target stash |

**Returns:** Struct

### stash_size
**(stash)**

Returns the amount of non-empty stacks in the array.
For the total size, just use array_length().

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| stash | Array |  | Target stash |

**Returns:** Real

### stash_tidy
**(stash)**

Moves all the non empty stacks at the beginning of the Stash array, keeping their order.

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| stash | Array |  | Target stash |

**Returns:** N/A

