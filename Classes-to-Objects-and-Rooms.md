Currently, classes can transpile to three different things.

This is due to the `@Object` and `@Room` decorators/tags.

Here is a quick reference to what happens with classes.

```ts
class Item {
    get() {}    // Transpiles to the script Item_get.gml
    set() {}    // Transpiles to the script Item_set.gml
}

/** @Object */
class Player {  // Transpiles to Player.object.gmx
    /** @Action 0 0 */
    create() {} // Adds the action [0, 0] to Player.object.gmx (create event)
    spawn() {}  // Transpiles to Player_spawn.gml
}

/** @Room */
class room0 {   // Transpiles to room0.room.gmx
    creationCode() {}   // The code in this block is placed into the creation code
    otherMethod() {}    // UNSUPPORTED, only a method named `creationCode`
                        // is allowed in a class with the @Room tag
}
```

## Object and Action Tags

The `@Object` tag marks a class to transpile to an `Object` for the Game Maker project. This is used along with `@Action` which marks a method to transpile to an action for the object.

```ts
/** @Object */
class Player {  // Transpiles to Player.object.gmx
    /** @Action 0 0 */
    create() {} // Adds the action [0, 0] to Player.object.gmx (create event)
    spawn() {}  // Transpiles to Player_spawn.gml
}
```

Classes extending a class with the `@Object` tag are also transpiled to `Objects` for Game Maker. Its methods, if overriding an existing method with the `@Action` tag, get treated as if they has the `@Action` tag.

```ts
/** @Object */
declare class Object {
    /** @Action 0 0 */
    create() {}
}

class Player extends Object {   // Treated as if it had /** @Object */
    create() {}                 // Treated as if it had /** @Action 0 0 */
}
```

## Room Tag

The room tag may change in the future, but for now it is applied the same way the `@Object` tag is and transpiles to a `Room` object for Game Maker.

If a method within that class is literally called `creationCode` the contents of that method are then placed inside the creation code of the generated `Room`.

## Fallback

If there is no defined behaviour for an `@Object`, a class has no `@Room` or `@Object` tags or an `@Action` tag has not been defined for a method a script will be created.

This is useful if you are searching for the behaviour of a traditional Object but don't want to create an `Object` for Game Maker.