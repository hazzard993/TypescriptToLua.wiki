# Game Maker Transpiler Features

**Strong type checking**

The main reason for TypeScript's existence. It is something TypeScript does very well.

Your code will have to pass TypeScript's strongly typed checks before transpilation.

This can significantly reduce the amount of errors you encounter before running your project.

```ts
let status: "pursuing" | "patrolling" | "idle";
status = "waiting";     // TypeScript reveals this as an error
                        // This isn't a valid value you can assign to status

const doNotChange = false;
doNotChange = true;     // TypeScript will not allow this
                        // You cannot change constants
```

**Common editor support**

Text editors such as Sublime and VS Code have really effective editing tools available thanks to TypeScript's language service.

Editors take advantage of error highlighting, linting and auto-complete suggestions.

**Function expressions**

Something that still hasn't arrived in Game Maker is function expressions.

This isn't very good if you're into functional programming. You'll have to create numerous script files and carefully consider the variables passed between each one or implement more imperitive solutions.

TypeScript does that for you already and this transpiler keeps that behaviour the same.

```ts
var xx = 0;
ds_map_foreach(map, function(key, value) {
    show_message(xx);
    show_message(key);
});
```

These function expressions pick up scoped variables and are stored in a seperate GML script file.

**More literal support**

Array literals become arrays in Game Maker.

```ts
let array = [1, 2, 3];

// Transpiles to the following GML
var array;
array[0] = 1;
array[1] = 2;
array[2] = 3;
```

JSON objects are transpiled to ds_maps.

```ts
let json = {
    x: 0,
    y: 0,
}

// Transpiles to the following GML
var json = ds_map_create();
json[?"x"] = 0;
json[?"y"] = 0;
```

You will have to make sure you delete ds_maps when their values are no longer needed.

Or you can try another feature which removes them automatically.

**Destructuring**

Object destructuring declares variables contained within an expression.

```ts
let json = {
    a: 0,
    b: 1,
}
let {a, b} = json;

// Transpiles to the following GML
var json = ds_map_create();
json[?"a"] = 0;
json[?"b"] = 1;
var a = json[?"a"];
var b = json[?"b"];
```

When you're destructuring the result of a call expression, if the function/script has the `@destroyJson` tag, the ds_map returned is destroyed.

```ts
/** @destroyJson */
function scriptThatReturnsJSONWithAB() {
    return {
        a: 0,
        b: 1,
    }
}
var {a, b} = scriptThatReturnsJSONWithAB();

// Transpiles to the following GML
var _ = scriptThatReturnsJSONWithAB();
var a = _[?"a"];
var b = _[?"b"];
ds_map_destroy(_);
```

Array destructuring is also available.

```ts
let [a, b] = [1, 2];

let c = [3, 4];
let [d, e] = c;

// Transpiles to the following GML
var a = 1;
var b = 2;

var c;
c[0] = 3;
c[1] = 4;
var d = c[0];
var e = c[1];
```

**Parameters**

GML uses `argument[x]` to access values between scripts.

This transpiler uses those parameter's formal names instead.

It also works well with optional and default parameter values.

```ts
function script0(a, b = "hello", c?) {

}

// Transpiles to the following GML
// Contents of script0.gml
/// Usage:  script0(a, b, c)
var a = argument[0];
var b = "hello";
if argument_count >= 1
{
    b = argument[1];
}
var c = undefined;
if argument_count >= 2
{
    c = argument[2];
}
```