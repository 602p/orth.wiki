### `@sizeof(SomeType)`
The `@sizeof` intrinsic takes a single argument: A type identifier. It returns the amount of memory (in bytes) required to store the type in memory. To put it another way, calling `malloc(@sizeof(SomeType))` always results in a pointer to a valid instance of SomeType (but will need to be coerced for record types.) For record types, the amount of space required to instantiate one is returned (that is, NOT the amount of space allocated on the stack - the size of the struct, not of the pointer to it.) To get the size of a pointer to a record type, take `@sizeof(ptr)`. `@sizeof(bool)` returns 1, as they are not bit packed. `@sizeof(cstr)` is the same as `@sizeof(ptr)`, it does not count the strings length.

### `@addressof(local)` **\***
The `@addressof` intrinsic does the same job as the C ampersand operator. For a local's name, it returns the address of the local as type `ptr`. Note that this will disable the mem2reg optimization pass for that local, as it forces a store to the stack.


**\*** = shoc-only