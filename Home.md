## About

Stash is a general-purpose inventory system focused purely on **storage and stack management**.  
It provides a solid foundation for most inventory systems without enforcing any specific item structure.  

Because Stash only handles the storage layer, **UI and user input are entirely outside the scope** of the project.  

Lastly, while designed to be as easy to use as possible, it assumes at least a solid knowledge of GML.

## Important concepts

### Stash
A Stash is essentially an inventory, represented as an array if StashStacks.
There is no dedicated inventory class; it is in fact a regular array itself holds all the stacks and is manipulated either at the stack level, by using Stash utility functions, or directly with the built-in array functions / expressions.

### StashStack
A StashStack (struct) represents a single inventory slot that tracks an item / quantity pair.
All stack logic like adding, removing, clearing, triggering events, and checking rules is contained within the stack.

### Item adapter
An Item Adapter defines how Stash interacts with your items. Since Stash does not enforce any structure on what constitutes an Item in your game,
this utility class provides a minimal and consistent interface that tells the system how to interact with your items. Defining an adapter is **Required** in order to use this library (more in that on getting started).

## The 3 golden rules

**1.** A Stash array is only valid if ALL its entries are instances of StashStack. "Empty" slots simply hold an empty StashStack.
**2.** A StashStack exposes, for simplicity sake, two attributes: _item_ and _quantity_. Those are to be considered **read only**, and modifiable only by using the stack methods like add(), remove() etc...
**3.** If you want to copy a stash directly into another slot or another inventory slot, you have to use the StashStack.clone() method, to avoid two different places referencing the same data.

## Documentation

## Support

Please write a [new issue](https://github.com/Homunculus84/Stash/issues) in case of problems, questions or suggestions. I'll try my best to keep this update and bug free, but consider I'm not here to provide general support.

## License

Released under the [MIT license](https://github.com/Homunculus84/Stash/blob/main/LICENSE). Can be used in personal and commercial projects. Credit not required but appreciated.