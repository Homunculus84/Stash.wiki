The functions allow you to work with a Stash array as a whole, instead of relying on single stack operations.

### stash_add
**(stash, quantity, item)**

Adds an amount of a specific item to the specified stash, splitting it over multiple stacks if required. Priority is given to non-full stacks of the provided item, and then to empty stacks (if any).

Returns the quantity actually added in total into the stash.

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| stash | Array |  | Stash to add the items into |
| quantity | Real |  | Quantity to add |
| item | Any | undefined | Item to add |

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
| item | Any | undefined | Item to add |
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

