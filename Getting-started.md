## Installation & Configuration

Download the latest .yymps package from the [releases](https://github.com/Homunculus84/Stash/releases) and drop it into your project.

Then, head over to the [Configuration](https://github.com/Homunculus84/Stash/wiki/Configuration) section of the wiki and follow the provided instructions. Please note that configuring the system is mandatory, do not skip this.

Also, for the sake of simplicity, this guide will assume that your items are simply stored as strings.

## Creating a Stash

A **Stash** is simply an array of **StashStack** struct instances. Despite the name, it’s nothing more than a regular array, the only requirement is that every index must reference a StashStack, even when empty.

As such, you have two ways of creating a Stash:

```gml
// Manually, by adding StashStacks directly
stash = [];
stash[0] = new StashStack();
stash[1] = new StashStack();
```

```gml
// Or using an helper function
stash = stash_create(2, new StashStack());
```

The result of the above is the same, a Stash array with two empty stacks.

Note that the StashStack provided to stash_create will not be inserted directly, but cloned. You can for example define a "prototype" StashStack for a specific inventory (that possibly defines some rules and events) and use that any time you need to add new StashStacks into the array.

### Manipulating a Stash

There are a number of functions to work with the Stash as a whole, but it's worth noting that it being a simple array, you are free to loop over its elements, reorder them or replace them however you like (as long as you make sure every position holds a StashStack).

> **Important**: Remember that Game Maker passes structs by reference. If you need to copy a stack, you have to use its .clone() method.

```gml
var _added = stash_add(stash, 10, "sword");
show_debug_message($"Added {_added} swords!");
```

The code above tries to add 10 swords to the stash, possibly splitting them into multiple slots depending on the stacking rules and space available. 
Note that the result may be less than 10 in case the Stash is full, or the rules set for the stacks do no allow this item to be inserted (more on that later).

```gml
var _removed = stash_remove(stash, 1, "potion");
show_debug_message($"Removed {_removed} potions!");
```

Conversely, the above removes a single unit of a potion from the Stash (if any), showing how many have actually been removed.

```gml
for(var_i = 0; _i < array_length(stash); _i++) {
    show_debug_message($"{_i}: {stash[_i]}");
}
```

The above loops through the stash and prints the contents of every slot to the console.

Stash provides a number of other operations to **count**, **resize**, **search** or **order** your Stash as a whole (see [Utility functions](https://github.com/Homunculus84/Stash/wiki/Utility-functions)), but most of the time you will be working directly on single StashStack instances.

## Using StashStack instances

A StashStack is a struct representing an item / quantity pair that follows stacking rules and possibly user defined rules (like allowing only a specific type of item). 

It exposes two attributes:

* **item** - The item you pass to the stack directly or by using utility functions (undefined if empty)
* **quantity** - The amount of that specific item in the stack (0 if empty)

> **Important**: Those are considered read only attributes, never, ever, assign them directly. Instead, use the provided functions

Note that a StashStack does not have to live inside a Stash, but stacking rules and custom rules are always enforced regardless.

### Basic operations

```gml
stack_a = new StashStack(16, "potion");
stack_b = new StashStack(2, "potion");

var _removed = stack_a.remove(10);
stack_b.add(_removed);

if(stack_a.is_empty()) {
    show_debug_message("Oh no! No more items in stack_a!");
}

```

The above creates two StashStacks with different amounts of the same item. Then tries to remove 10 units from stack_a, and adds them to stack_b.
Note that in this specific case no item is specified when adding and removing, it is therefore assumed that those operations just apply to the currently held item.

> **Note**: The key insight here is that while it may seem like that at the end stack_a.quantity == 6 and stack_b.quantity == 12, this may or may not be the case. If the max stack size for the potion is 8 for example, both stacks are capped at that even on creation, limiting the amount that can be added or removed later, and possibly causing stack_a to be empty.

```gml
stack.set(8, "gold");

if(stack.item != "gold") {
    stack.clear();
}
```

The above tried to replace the contents of a stack with 8 units of gold. If this operations fails (usually due to custom rules on what the stack can hold), the stack gets cleared.

### Utility methods

StashStacks provide a number of utility methods that do not change the item / quantity values, but can help you tell, for example, if the stack is empty, has reached the maximum capacity for its item, or if it allows a certain item to be inserted. A few examples:

```gml
// If the stack is not full, prints the remaining capacity to the console
if(!stack.is_full()) {
   show_debug_message(stack.capacity());
}
```

```gml
// Copies a stack from position 2 to position 3 of a stash array
var _stack = stash[2];
stash[3] = _stack.clone();
```

```gml
// Checks if a specific item is compatible with the stack contents
var _can_stack = stack.item_stacks_with("potion");
```

```gml
// Checks if potions are allowed in a stack
var _allowed = stack.allows("potion");
```

**accepts** vs **allows**: while these functions look similar, they fulfill two very different purposes. 

The former checks if the stack is compatible with the provided item (which means it's either empty or the items are able to stack).
The latter only validates the item against the user defined rules.

## Custom Rules & Events

StashStack instances can be optionally be bound to custom rules and event callbacks. Both are defined in a similar way and rely on user provided functions.

### Rules

Rules are applied on top of the core restrictions (like stack size) to determine if an item can or can not be added to a stack. Each stack can have its own unique set of rules.

Rules can be set in two ways:

```gml
var _only_weapons_rule = function(_item) {
    return _item.type == "weapon";
} 

var _weight_limit_rule = function(_item) {
    return _item.weight < 10;
}

// In the StashStack constructor...
stack = new StashStack(, , { only_weapons: _only_weapons_rule });

// ... or after creation
stack.add_rule("weight_limit", _weight_limit_rule);
```

Regardless, the result is the same, with a small but relevant caveat: rules assigned in the constructor are enforced already at creation to the initial item.

> **Important**: When a rule gets called, the system passes the item that is being tested as argument to the function, which in turn is expected to return either true or false.

### Events

Events are essentially callback that will be triggered when the state of the stack changes. Stash provides 3 built-in events:

* **create**: called when any stash_* function clones an existing stack (targeting the clone)
* **update**: called when the item or quantity of the stack changes (without clearing it)
* **clear**: called when the stack changes from non-empty to empty

Similarly to rules, events can be bound at creation or afterwards:

```gml
var _stack_changed = function(_stack) {
    show_debug_message(_stack);
} 

// Define an event in the StashStack constructor...
stack = new StashStack(, , , { update: _stack_changed });

// ... or after creation
stack.on("clear", _stack_changed);
```

> **Important**: When an event gets triggered, the system passes the stack it refers to the callback function.

It is also worth noting that you are not limited to the 3 built-in events, but those are the only ones that are run automatically by the system. Custom events (as well as built-in ones) can be manually triggered using the .trigger(event) method.

### Function context

Both rules & events allow optionally passing a context to the callback function. Example:

```gml
var _weight_limit_rule = function(_item) {
    return _item.weight < limit;
}

var _limit = 10;
stack.add_rule("weight_limit", _weight_limit_rule, {limit: _limit});
```

The above binds the function to the {limit: 10} struct, allowing the limit variable to be passed in.
This is just a helper for the method() function. The above is equivalent to:

```gml
var _limit = 10;
stack.add_rule("weight_limit", method({limit: _limit}, _weight_limit_rule));
```