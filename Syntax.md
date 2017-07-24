Orth has a relatively simple syntax. It is inspired by python, ruby, and to a lesser extent go and C. An orth program is a text file that contains some number of top-level entities. These are either
 1) Import statements
 2) Globals declarations
 3) [[Functions]]
 4) Type declarations

Type declarations may also contain functions, but this is semantically equivilent to the function being outside of a type declaration.

See [[Functions]] for functions.

# Globals
Globals are defined with the declaration syntax. E.g. `int foo` or `Logger log`. Globals are zero-initialized (0 for integer types, null for pointer types.)

# Import Statements
Import statements are written as either `import module_on_path` or as `import "relative/path/to/module.ort"`. One module per import. The search path is searched in order to resolve bare names (and also searches for "packages", folders containing an `__init__.ort`)

# Type Declarations
A type declaration is of the form
```
type FooType is packed
    int a
    float b
    FooType next
endtype
```

(packed is optional - it denotes the compiler should not perform structure packing on it's memory layout) Members are laid out in order in memory as declared in the class.

Additionally, functions may be declared within the class - it is the same as declaring them anywhere else. All members should be declared in a block immediatley following the class header, but it is not required.

### Function Pointers

A function pointer type can be declared as
```
type FunctionReturningInt is a function->int
```

Currently no parameter information is used (or allowed) in this syntax. It may be added later.