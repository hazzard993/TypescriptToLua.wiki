Scripts can be defined like the following.

```ts
function script0() {        // Transpiles to script0.gml
    show_message("Hello");
}
```

Instead of using `argument0`, `argument1`, etc, you can use the parameters TypeScript allows you to use.

```ts
function script0(a, b) {    // a and b are now defined in script0.gml
    show_message(a);
    show_message(b);
}

function script0([a, b]) {  // An array with two values is used as a parameter
                            // a and b are extracted via the transpiled code
    show_message(a);
    show_message(b);
}

function script0(a, ...b) { // All arguments after a are collected in c as an array
    show_message(array_length_1d(b));
}

function script0(a = 0, b) {}   // Default parameters

function script0(a, b?) {}   // Optional parameters
```

This same behaviour is applied to methods with no prior defined behaviour. See [Classes to Objects and Rooms](Classes-to-Objects-and-Rooms)

```ts
class Player {
    spawn(xx = 0, yy = 0) {
        instance_create(xx, yy, Player);
    }
}
```