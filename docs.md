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

Example "Hello, World!" Program:

```
class Main

# This is a comment!

#* And this is a
multi
line
comment! *#

## These kinds of comments signify documentation comments.
## '_main' in the main.qnt file is where program execution starts.
int _main(): # methods prefixed with '_' are called by the VM and can *usually* be overridden. More info below.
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

#### Functions
Functions are reusable blocks of code than can be called anywhere in any other file unless deliberatly restricted.
They are not tied to any Instance of an Object and can thus not be used to influence an objects state directly.
(Think of them as static functions in Godot.)

Usage:
```
# Definition
static func <func_name>(<parameters>) -> <return_type*>:
  <body>

# Lambda definition
func(<parameters>):
  <body>

# Call
<func_name>(<arguments>)

<func_name>.call(<arguments>)
```
* <return_type>: omit for implied return.

#### Methods
Methods are reusable blocks of code that can be called anywhere in any other file
on any active corresponding class instance unless delibertely restricted.
They are directly tied to an instance and thus cannot be statically called from a bare class.
(Think of them as normal functions in Godot.)

Usage:
```
# Definition
<method*> <method_name>(<parameters>) -> <return_type*>:
  <body>

# Lambda definition
func(<parameters>):
  <body>

# Call
<method_name>(<arguments>)

<method_name>.call(<arguments>)
```
* <return_type>: omit for implied return.
* <method>: 'method' can be omitted as any 'function' declaration is assumed to be a method if not a 'func'.
            Note: currently debating on whether to use 'method' or 'meth' keyword.

#### Properties
Properties are Variable data tied to a particular class instance.
(Think of them as normal variables in Godot.)

Usage:
```
# Definition
var <prop_name>: <type*> = <init_value*>

# Assign
<prop_name> = <new_val>

# Access
<prop_name>
```
* <init_value>: optional initial value, will default to a default value if omitted (0, 0.0, null, etc).
* <type>: can be omitted, parser will attempt to infer type. throws a compile error otherwise.

#### Variables
Variables are Variable data tied to a particular class, but not individual instances.
(Think of them as static variables in Godot.)

Usage:
```
# Definition
static <prop_name>: <type*> = <init_value*>

# Assign
<var_name> = <new_val>

# Access
<var_name>
```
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

#* Can also append the name at the end of the enum instead to
# allow the values to be accessed without a '.' operator.
# Note: Be careful for name collisions when doing this.
enum { PIZZA: "pizza", ICE_CREAM: "ice cream", CAKE: "cake" } Food

var favorite_food: Food = PIZZA
```

#### `class / extends`
Defines a new class. Classes can optionally 'extend' another class to inherit their functionality.

Usage:
```
# Definition
class <class_name> extends <parent_class>

# Instanciation
# this calls the Objects '_init' constructor if available.
<class_name>(<arguments>)

# Property/Method access is done through the '.' operator on an instance.
<instance>.<foo>
# Static fields can (preferably) be accessed by accessing the class itself.
<class_name>.<bar>
```

### Types

#### floats
Standard floating point numbers, i.e. numbers that can have a decimal point.

Subtypes:
- `float`: 32-bit sinple precision floating point number.
- `double`: 64-bit double precision floating point number.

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
