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
| [quantity] | Integer | 0 | Initial quantity |
| [item] | Any | undefined | Initial item |
| [rules] | Struct | { } | Rules for the items being inserted in the stack |
| [events] | Struct | { } | Event callbacks |

### Rules
An optional argument that defines one or more functions that will be run (on top of the core stacking rules) before inserting an item into the stack, determining if it can be inserted or not. 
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
An optional argument that defines one or more callbacks to be run when specific events happen to the slot.
There are 3 built-in events that can be targeted:

* **create**: called when a stack is created or clones by the inventory system (and only by the system, manually cloning or creating the stack does not trigger this event)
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

You can pass any number of events to the struct. Note that you can define your own events, but only the three built-in events described above will be triggered automatically (see trigger() for more information).

**Examples**

```gml
// Creates an empty stack
stack = new StashStack();
```
```gml
// Creates a stack with a single pickaxe
stack = new StashStack("pickaxe", 1);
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

