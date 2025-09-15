## Public attributes

| Variable | Type | Readonly | Description |
|----------|------|----------|-------------|
| item | Any | True | The stack item. Undefined if empty |
| quantity | Integer | True | Quantity stored. 0 if empty |

## Constructor
**new StashStack([quantity], [item], [rules], [events])**

Creates a new StashStack. Can be initialized with an item (both quantity and item have to be present), or empty by omitting the first two arguments.

**Important**: you should never update the quantity and item of a stack directly. Use the provided functions instead.

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| [quantity] | Real | 0 | Initial quantity |
| [item] | Any | undefined | Initial item |
| [rules] | Struct | { } | Rules for the items being inserted in the stack |
| [events] | Struct | { } | Event callbacks |

### Rules
An optional argument that defines one or more functions that will be run (on top of the core stacking rules) before inserting an item into the stack, determining if it can be inserted or not. Rules can also be added after the stack creation (see rules section).
A rule function will receive the item to test as argument, and has to return whether the item is allowed in the slot (true) or not (false). 

The rules struct has to follow one of these two formats:

```gml
// Option 1: name / function pair
{ rule_name: function }

// Option 2: name + function / context pair
{ rule_name: {fn: function, context: context} }
```
**context** determines the function binding. It's essentially equivalent to running method(context, function). **rule_name** is just an identifier for the rule. 

You can pass any number of rules to the struct, they will all be evaluated when adding items into the stack. 

### Events
An optional argument that defines one or more callbacks to be run when specific events happen to the slot. Events can also be specified after the stack creation (see events section)

There are 3 built-in events that can be targeted:

* **create**: called when a stack gets cloned
* **update**: called when the quantity or item of the slot changes (but is not cleared)
* **clear**: called when the slot gets cleared

Like rules, the events struct has to follow one of these two formats:

```gml
// Option 1: name / function pair
{ event: function }

// Option 2: name + function / context pair
{ event: {fn: function, context: context} }
```
**context** determines the function binding. It's essentially equivalent to running method(context, function). **event** is the event name (form the 3 above) to attach the function callback to.

You can pass any number of events to the struct. Note that you can define your own events, but only the three built-in events described above will be triggered automatically (see .events.trigger() for more information).

**Examples**

```gml
// Creates an empty stack
stack = new StashStack();
```
```gml
// Creates a stack with a single pickaxe
stack = new StashStack(1, "pickaxe");
```
```gml
// Creates an stack with a sword that restricts the item types to weapons.
// Also prints the stack contents to the console any time it is updated or cleared
var _is_weapon = function(_item) {
    return _item.type == "weapon";
}

var _print_stack = function(_stack) {
    show_debug_message(_stack);
}

stack = new StashStack(1, "sword", 
    { only_weapons: _is_weapon }, // Sets a rule called only_weapons
    { update: _print_stack, clear: _print_stack } // Sets a callback on update or clear
);
```
---

## Core methods

Core methods are responsible for directly modifying the stack’s state. They handle actions such as adding or removing items, clearing the stack, or setting its contents. Use these when you need to change what the stack holds.

### .add
**(quantity, [item])**

Adds the specified `quantity` to the stack, up to the maximum stack size allowed for the item. If `item` is specified, the stack will only accept it if it is either empty or can stack with the given item. Triggers an update event if at least 1 unit gets added.

Returns the actual amount that was successfully added.

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| quantity | Real |  | Quantity to add |
| [item] | Any | undefined | Item to add or validate against |

**Returns:** Real

**Examples**

```gml
stack = new StashStack(10, "healing_potion");
stack.add(3); // Tries to add 3 units to the item in the stack
```

### .clear
**( )**

Removes the current item and resets the quantity to zero. Triggers the clear event if the stack was not already empty.

**Returns:** N/A

**Examples**

```gml
stack = new StashStack(10, "healing_potion");
stack.clear();
```

### .remove
**(quantity, [item])**

Removes up to the specified quantity from the stack. If item is provided, it must match the current stack’s item for the operation to succeed. Returns the actual amount removed. If the stack becomes empty, it triggers the clear event; otherwise, it triggers the update event.

Returns the amount of items actually removed.

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| quantity | Real |  | Quantity to remove |
| [item] | Any | undefined | Item to validate the remove operation against |

**Returns:** Real

**Examples**

```gml
stack = new StashStack(10, "healing_potion");
stack.remove(12); // Tries to remove 12 units from the stack, returns 10 in this case, effectively clearing the stack
```

### .set
**(quantity, [item])**

Replaces the stack contents with the specified item and quantity. If item is omitted, the current item is kept, and just the quantity gets updated. Quantity is capped at the maximum stack size allowed for that item, and if zero or less, the stack is cleared. Triggers the update or clear event when successfully modified.

Returns the quantity effectively set into the stack.

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| quantity | Real |  | Quantity to set |
| [item] | Any | undefined | Item to set |

**Returns:** Real

**Examples**

```gml
stack = new StashStack(10, "healing_potion");
stack.set(stack.quantity, "mana_potion"); // Tries changing the item from healing_potion to mana_potion
```

## Utility methods

Utility methods provide supporting functionality that doesn’t alter the stack itself. They let you inspect its state, compare items, check conditions (like empty or full), or manage rules and events.

### .accepts
**(item)**

Returns true if the stack can accept an item. Can be either because it is empty, or because the existing item can stack with the provided one.
Note: this does not check custom rules (see allows() for that).


| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| item | Any |  | Item to check |

**Returns:** Boolean

**Examples**

```gml
stack = new StashStack(10, "healing_potion");
var _accepted = stack.accepts("mana_potion"); // Returns false, different items
```

### .capacity
**( )**

Returns the remaining capacity for the stack based on the item it holds (or undefined if empty).

**Returns:** Real | Undefined

### .clone
**([quantity], [item])**

Returns an independent clone of the stack, duplicating the item, quantity, rules and events.
Optionally, the item and / or quantity may be overwritten in the clone (if allowed by the rules).

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| [quantity] | Real | quantity | Overwrites current quantity |
| [item] | Any | item | Overwrites current item |

**Returns:** StashStack

**Examples**

```gml
stack_a = new StashStack(10, "healing_potion");
stack_b = stack_a.clone(, "mana_potion"); // Clones stack_a, but changes the item to mana_potion, leaving quantity to 10
```

### .deserialize
**(serialized_stack)**

Returns a StashStack from a serialized version (saved using .serialize)

**Returns:** StashStack

### .empty
**( )**

Returns true if the stack is empty, or false otherwise.

**Returns:** Boolean

### .full
**( )**

Returns true if the item in the stack has reached the maximum stack size, or false otherwise.

**Returns:** Boolean

### .item_equals
**(item)**

Returns true if the stack item equals the provided one, false otherwise. Note that this calls the equals function defined in the adapter.

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| item | Any |  | Item to check |

**Returns:** Boolean

**Examples**

```gml
stack = new StashStack(10, "healing_potion");
var _stacks = stack.item_equals("mana_potion"); // Returns false
```

### .item_stacks_with
**(item)**

Returns true if the stack item can stack with the provided item. If not, or either one is empty / undefined, returns false. Note that this calls the stacks_with function from the adapter.

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| item | Any |  | Item to check |

**Returns:** Boolean

**Examples**

```gml
stack = new StashStack(10, "healing_potion");
var _stacks = stack.item_stacks_with("mana_potion"); // Returns false, mana_potion does not stack with healing_potion
```

### .serialize
**( )**

Serializes the stack into a struct that can be saved to file or sent over the network.

**Returns:** Struct

## Rules

### .rules.allow
**(item)**

Returns true if the rules allow this item to be added / inserted into the stack.
Note: this does not check if the item stacks with the current one, it just runs the custom defined rules (if any). See accepts() for that.

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| item | Any |  | Item to check |

**Returns:** Boolean

**Examples**

```gml
var _is_weapon = function(_item) {
    return _item.type == "weapon";
}

stack = new StashStack();
stack.rules.register("only_weapons", _is_weapon);
var _allowed = stack.rules.allow("mana_potion"); // Returns false, mana_potion does not pass the "only_weapons" rule
```

### .rules.clear
**( )**

Removes all the custom rules from the stack.

**Returns:** self

### .rules.list
**( )**

Returns an array with all the rule names (if any).

**Returns:** Array

### .rules.register
**(name, fn, [context])**

Adds (or overwrites) a rule for the stack tied to the specified function. This allows adding rules after the creation.
The provided function will receive an item as argument, and has to return true if the item is allowed in the slot, or false otherwise.
Optionally, a context can be provided to be bound to the function (it's equivalent to calling method(context, fn)).

Passing a rule with an already defined name will overwrite it.

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| name | String |  | Name of the rule |
| fn | Function |  | Function that gets called when rules are validated |
| [context] | Any | undefined | Context the function should be bound to |

**Returns:** self

**Examples**

```gml
var _is_weapon = function(_item) {
    return _item.type == "weapon";
}

stack = new StashStack(10, "healing_potion");
stack.rules.register("only_weapons", _is_weapon);
```

### .rules.remove
**(name)**

Removes the rule with the specified name from the stack.

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| name | String |  | Name of the rule to remove |

**Returns:** self

## Events

### .events.clear
**( )**

Removes all the events from the stack.

**Returns:** self

### .events.list
**( )**

Returns an array with all the defined event names (if any).

**Returns:** Array

### .events.register
**(event, fn, [context])**

Adds a callback function to the specified event for the slot. This allows adding event callbacks after the creation of the stack.
The provided function will receive the stacks as argument.
Optionally, a context can be provided to be bound to the function (it's equivalent to calling method(context, fn)).

Note that the system provides three built-in events (**create**, **update**, **clear**, see the constructor for more info), but you can define your own to be called manually using trigger().

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| event | String |  | Event name |
| fn | Function |  | Function that gets called when the event is triggered |
| [context] | Any | undefined | Context the function should be bound to |

**Returns:** self

**Examples**

```gml
var _print_stack = function(_stack) {
    show_debug_message(_stack);
}

stack = new StashStack();
stack.events.register("update", _print_stack); // Prints the stack contents to the console when its item or quantity gets updated
```

### .events.remove
**(name)**

Removes the event with the specified name from the stack.

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| name | String |  | Name of the event to remove |

**Returns:** self

### .events.trigger
**(name)**

Manually triggers the specified event.

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| name | String |  | Name of the event to trigger |

**Returns:** N/A

