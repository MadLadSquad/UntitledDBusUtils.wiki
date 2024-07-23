The library provides 2 ways of parsing a message:

1. Manual - using message iterators
1. Automatic - using a predefined schema

# Automatic parsing
In most cases, a method call will have a predefined schema for the data that we want to accept. When there is such an arrangement, the library provides a type-safe API for automatically validating a method call with the provided schema and extracting the data correctly.

> [!WARNING]
> The automatic parsing API requires exceptions. Please keep that in mind when interacting with it.

## Defining a schema
### Simple schema
A schema is defined using the `UDBus::Type<typename T, typename ...More>` structure and initialising it with references to the variables that you want your application to store the resulting data in.

For example, here's how you define a simple structure:
```cpp
int a = 0;
const char* b = "Hello, World!";

auto data = UDBus::Type
{
    a,
    b
};
```

### Structures
If you need to use structures as part of the method call arguments, you can use the `UDBus::Struct<typename T, typename ...More>` struct, like this:
```cpp
int a = 0;
const char* b = "Hello, World!";

auto s = UDBus::Struct
{
    a,
    b
};

auto data = UDBus::Type
{
    a,
    b,
    s
};
```
Due to restrictions of the C++ language and our API, we're required to take `lvalue` references. This forces the above code style which is not the prettiest.

To make the code more structured, you can use the `UDBus::makeStruct` function that will temporarily allocate a struct, which will then be automatically deallocated when the type containing it is freed.

Example:
```cpp
int a = 0;
const char* b = "Hello, World!";

auto data = UDBus::Type
{
    a,
    b,
    UDBus::makeStruct(UDBus::Struct
    {
        a,
        b
    })
};
```

> [!TIP]
> The `UDBus::Struct` type is actually a child of the `UDBus::Type` type. You may use this to your advantage in some scenarios.

### Variants
To define a variant type use the `UDBus::Variant` struct. It looks like this:
```cpp
struct Variant
{
    std::function<bool(const char*, Variant&)> parse = [](const char*, Variant&) -> bool { return false; };
    void* userPointer = nullptr;
};
```
As you can see, it contains a callback function called `parse` and a function pointer that will be passed to it.

The `parse` callback receives the type of the variant as a string and a reference to the `Variant` structure that owns the callback. It should return `true` on success and `false` on failure.

Inside the callback you need to manually parse the variant argument. More information on how to do that can be found [here](https://github.com/MadLadSquad/UntitledDBusUtils/wiki/Parsing-messages#manual-parsing).

### Arrays and dictionaries
Arrays and dictionaries are parsed automatically, only if and when using the following standard containers:

1. `std::vector`
1. `std::map`
1. `std::unordered_map`

However, you also have the option of defining custom containers that will map to these types using the following macros:

1. `DEFINE_CUSTOM_VECTOR(type)`
1. `DEFINE_CUSTOM_MAP(type)`

## Parsing
In the main loop of your application, you need to call the `UDBus::handleAutomatic` with the names of the interface and method, as well as the schema:
```cpp
while(true)
{
    UDBus::handleAutomatic(data, "interface", "method");
}
```
Once you're done with using the schema, you can free it using the `UDBus::Type::free` static method.

> [!CAUTION]
> There is currently no way to cleanly free all data using the destructor of the type structure. Deallocation has to be done manually!

## Error handling
The automatic parsing API throws a number of exceptions in case of an error:

1. `UDBus::ArgumentNumberMismatch` - Too many or too few arguments provided
1. `UDBus::ArgumentTypeMismatch` - The type of the data sent over the DBus bus is different then the one, defined in the schema
1. `UDBus::ArgumentOfInvalidType` - The type of the data sent over the DBus bus is invalid

# Manual parsing
Coming soon!