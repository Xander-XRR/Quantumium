# Quantumium
A static-dynamically typed Object oriented Programing Language.

Quantumium is heavily based on GDScript 2.0 (Godot 4), borrowing many of its features and much of its syntax.
It's designed for more general purpose usage Language.

### Before you continue...

This is a rewrite of the original 'Quatumiom' Language idea after realizing the original had many fatal flaws.
This is still a heavily WIP. Nothing is set in stone.

### Architecture

Quantumium is compiled into bytecode thats then fed into the Quantumium Virtual Machine (The QoolVM) to be executed,
allowing it to be both relatively fast and be portable to all platforms that have/support QoolVM.
Most Quantumium Objects are Reference Counted by default, meaning any references to an instance is counted.
If this count reaches 0, the object is automatically freed.

### Syntax

Syntax is pratically copied from GDScript 2.0, which in turn is heavily inspired by Python.
This means Syntax is based on indentation, which controls what blocks of code belong to which scope,
with optional `;` terminators if you want multiple statements on the same line (or if old habits die hard).
This also means Programs revolve around Objects and prototype classes, where every file must be its own class.
Every file has its own filepath as its 'class' by default.

Example "Hello, World!" Program:

```
# This is a comment!

#* And this is a
multi
line
comment! *#

## These kinds of comments signify documentation comments.
## '_main' in the main.qnt file is where program execution starts.
## The returning int is passed as its exit code. it can either be one of the built-in Error enum values or a custom one.
func _main(args: Array[String]) -> int: # methods prefixed with '_' are called by the VM and can *usually* be overridden. More info below.
  print("Hello, World!")
```

### Convention

Standard Library Quantumium Functionality follows the following (recommended) convention:

- PascalCase for Classes and Objects (ex: `class MyObject extends ParentClass`).
- snake_case for variables and functions (ex: `var sword_damage: int = 10`).
- UPPERCASE for constant values (ex `const MAX_STACK_SIZE: int = 256`).
- '_' prefixed functions/methods (ex `_init`, `_main`, `_to_string`): functions meant to be overriden for
  custom behavior when called by the VM.

### Entry

Progam execution starts in a special 'main.qnt' file. This file is a special file not tied to any particular Object,
instead handling the main control flow of the Program.

Example:

```
class Main # will always extend the base Object

## '_main' is the entry function called to kick off the program.
## 'args' is an array of arguments provided that can be extended by launching from the terminal
## the first argument is always the 'main.qnt' files path.
func _main(...args: Array[String]) -> int:
  pass
```

### Members

#### Functions / Methods
Functions/Methods are reusable blocks of code that can be called anywhere in any other file
on any active corresponding class instance unless delibertely restricted.
They are directly tied to an instance and thus cannot be statically called from a bare class
unless declared along with the `static` keyword, in which case the Method is bound to
the class itself.
Every method is handled as a `Callable`, an Object/Function pairing, giving you the ability
to pass methods around whilst still retaining their original Object owner. This is most commonly
used to connect/disconnect `Signal`s.
(Think of them as normal functions and static functions in Godot.)

Usage:
```
# Definition
<static*> func <func_name>(<parameters>) -> <return_type*>:
  <body>

# Lambda definition
func(<parameters>):
  <body>

# Call
<func_name>(<arguments>)

<func_name>.call(<arguments>)
```
* <static>: optional `static` keyword for class-bound methods.
* <return_type>: omit for implied return.

#### Variables / Properties
Properties are Variable data tied to a particular class instance.
They can also be marked as `static` in which case they are tied to the class itself.

(Think of them as normal variables in Godot.)

Usage:
```
# Definition
<static*> var <prop_name>: <type*> = <init_value*>

# Assign
<prop_name> = <new_val>

# Access
<prop_name>
```
* <static>: optional `static` keyword for class-bound properties.
* <init_value>: optional initial value, will default to a default value if omitted (0, 0.0, null, etc).
* <type>: can be omitted, parser will attempt to infer type. throws a compile error otherwise.

### Keywords

#### `var`
Defines a new Variable/Property.

Usage -> See *Properties*

#### `func`
Defines a new Function/Method.

Usage -> See *Methods*

#### `static`
Marks a field as a class field rather than an instance field, i.e. a field that affects the class itself.

Usage -> See *Variables* and *Functions*

#### `private`
Makes a field inaccessable to be used from any other script.

Usage:
```
private func foo(x: int): return x + 1
```

#### `const`
Creates a constant value, i.e. a field that's unable to be modified or changed in any way.

Usage:
```
const PI: double = 3.14
```

#### `enum`
Defines a new enumerator, basically a fancy list of constants.

Usage:
```
enum State { AMAZING, GOOD, OK, MEH, BAD, TERRIBLE }

# Example usage
var game_review: State = State.GOOD

# Annonymous enums are also allowed.
# Allows the values to be accessed without a '.' operator.
# Note: Be careful for name collisions when doing this.
enum { PIZZA: "pizza", ICE_CREAM: "ice cream", CAKE: "cake" }

var favorite_food: String = PIZZA
```

#### `class / extends`
Defines a new class. Classes can optionally 'extend' another class to inherit their functionality.

Usage:
```
# Definition
class <class_name> extends <parent_class*>

# Instanciation
# this calls the Objects '_init' constructor if available.
<class_name>(<arguments>)

# Property/Method access is done through the '.' operator on an instance.
<instance>.<foo>()
# Static fields can (preferably) be accessed by accessing the class itself.
<class_name>.<bar>
```
* <parent_class>: Inherits the base `Object`/`RefCounted` object (Not sure which yet.)

### Control Flow

#### `if`
Classic if statement. if the condition is true, take the branch. `elif` and `else` are triggered if the first condition isnt true.

Usage:
```
if <condition>:
  <body>
elif <condition>:
  <body>
else:
  <body>
```

#### `match`
Godot/Python style match statement (similar to C and similar languages `switch/case` syntax)
You provide a matching value, and a subsequent 'case' is triggered if matched.
Example:
```
match name:
  "Pizza":
    print("Pepperoni!")
  "Cheese":
    print("squeak!")
  _:
    print("Default case!")
```
Note: cases are terminated immediate. This means theres no use for a `break` keyword in the case's bodies but also means
they wont flow into eachother if expected. if you want multiple cases to match to the same body, you can seperate them using commas:
```
match i:
  0, 1, 2, 3, 5, 8, 13:
    print("fib!")
```

Usage:
```
match <value>:
  <case>:
    <body>
```

#### `while`
Executes its body while the condition is true.

Usage:
```
while <condition>:
  <body>
```

#### `for`
Executes its body once for every Array element, with an iterator.
Note: use the `range` function to easily create iterable arrays, for example:
```for i in range(3):
  print(i) # prints 0, 1, then 2
```

Usage:
```
for <iterator> in <array>:
  <body>
```

### Types
There are 3 types of data in Quantumium: Primitives, PseudoObjects and Objects.
Primitives live on the Stack and are raw data with no attached functionality.
PseudoObjects live on the Stack and contain some basic metadata and functionality.
Objects live in the heap and act like Objects in many other Prototype-based OOP Languages.

### Primitives

#### floats
Standard floating point numbers, i.e. numbers that can have a decimal point.

Subtypes:
- `float32`: 32-bit sinple precision floating point number.
- `float`: 64-bit double precision floating point number. also accessable as `float64`.

#### ints
Standard integer numbers, i.e. numbers that cannot have a decimal point.

Subtypes:
- `byte`: 8-bit signed integer, or a signed byte.
- `ubyte`: 8-bit unsigned integer, or an unsigned byte.
- `int16`: 16-bit singed integer.
- `uint16`: 16-bit unsigned integer.
- `int32`: 32-bit signed integer.
- `uint32`: 32-bit unsigned integer.
- `int`: 64-bit singed integer. also accessable as `int64`.
- `uint`: 64-bit unsinged integer. also accessable as `uint64`.

#### booleans
Standard boolean value, can only be `true` or `false`.
Defined as `bool`.

### PseudoObjects

#### Arrays
A dynamic sequence of data. They can contain any type of data unless defined otherwise, or restricted to a specific size.

Operators:
- `Array[<type>]`: makes the array contents statically types, i.e. an `Array[int]` can only contain `int`s.
- `Array[<type>!<x>]`: allows the array to be restricted to a specific size, unable to grow or shrink after definition,
  where `<x>` is the amount of data you want of that type. for example: `Array[int!8]` is an array that can store up to 8 ints.
