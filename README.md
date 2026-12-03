# json

A lightweight, dependency-free JSON library written in C.

`json` provides parsing, inspection, construction, formatting, and serialization of JSON objects. It uses an opaque handle to represent an in-memory JSON document and supports nested objects, arrays, dot-separated object paths, and bracketed array indexes.

## Features

- Parse JSON objects from ASCII strings
- Read values by path
- Create and modify objects programmatically
- Serialize objects to compact JSON strings
- Print formatted or detailed diagnostic output
- No external library dependencies
- GPL-3.0-or-later licensed

## Project files

| File | Description |
| --- | --- |
| `json.h` | Public API, types, and compile-time feature switches |
| `json.c` | JSON parser, object model, accessors, and serializer |
| `json_test.c` | Example unit-test program |

## Requirements

- A C compiler with C99 or later support
- A POSIX-compatible C environment for `strdup()` and `strndup()`

On Debian/Ubuntu, the required library headers are generally available through:

```sh
sudo apt install build-essential
```

## Build

Compile the library and test program:

```sh
gcc -std=c99 -Wall -Wextra -pedantic -o json_test json.c json_test.c -lm
```

Run the tests:

```sh
./json_test
```

A successful test run ends with:

```text
JSON Tests Pass.
```

The test program uses `abort()` when an assertion fails, so it returns a non-zero exit status if a test fails.

## Using the library

Include `json.h` and compile it together with `json.c`:

```sh
gcc -std=c99 -Wall -Wextra -I/path/to/library \
    example.c /path/to/library/json.c -lm -o example
```

### Parse and inspect an object

```c
#include <stdio.h>
#include <stdlib.h>
#include "json.h"

int main(void)
{
    char json[] = "{\"name\":\"Alice\",\"admin\":true}";
    JSON_OBJECT_HANDLE object = JSON_Parse(json);

    if (!object || JSON_GetErrno() != SUCCESS) {
        fprintf(stderr, "Failed to parse JSON\n");
        return 1;
    }

    printf("name: %s\n", JSON_GetString(object, "name"));
    printf("admin: %d\n", JSON_GetBoolean(object, "admin"));

    JSON_FreeObject(object);
    return 0;
}
```

`JSON_Parse()` accepts a mutable `char *`. The parser does not modify the source string's contents, but it does not copy the complete input string before parsing it.

### Create an object

```c
JSON_OBJECT_HANDLE object = JSON_AllocObject();

JSON_AddString(object, "name", "Alice");
JSON_AddNumber(object, "age", 42);
JSON_AddBoolean(object, "admin", 1);
JSON_AddString(object, "address.city", "Pittsburgh");

char *output = JSON_Stringify(object);
if (output) {
    printf("%s\n", output);
    free(output);
}

JSON_FreeObject(object);
```

### Parse, serialize, and release

```c
JSON_OBJECT_HANDLE object = JSON_Parse(input);
if (!object) {
    /* Inspect JSON_GetErrno() for the failure reason. */
}

JSON_Print(object);        /* Formatted output to stdout. */
JSONDBG_Print(object);     /* Detailed diagnostic output to stdout. */

char *text = JSON_Stringify(object);
if (text) {
    /* Use text... */
    free(text);
}

JSON_FreeObject(object);
```

## Path syntax

The accessor functions accept paths that identify object members and array elements.

| Path | Meaning |
| --- | --- |
| `name` | Member `name` in the current object |
| `user.name` | Member `name` in nested object `user` |
| `items[0]` | First element of array `items` |
| `items[1].name` | Member `name` in the second element of `items` |
| `matrix[1][2]` | Element at row 1, column 2 of a nested array |

Array indexes are zero-based.

## Public API

### Types

- `JSON_OBJECT_HANDLE` — Opaque handle to an in-memory JSON object.
- `JSON_TYPE` — Object, string, boolean, array, number, or unknown type.
- `JSON_ERROR` — Library status and error code.

### Parsing and destruction

- `JSON_Parse(char *string)` — Parse a JSON object and return its handle, or `NULL` on failure.
- `JSON_FreeObject(JSON_OBJECT_HANDLE object)` — Release all memory associated with an object.
- `JSON_AllocObject(void)` — Create an empty object.

### Reading values

- `JSON_GetType(JSON_OBJECT_HANDLE object, char *path)` — Return the type at a path.
- `JSON_GetBoolean(JSON_OBJECT_HANDLE object, char *path)` — Return a boolean at a path.
- `JSON_GetNumber(JSON_OBJECT_HANDLE object, char *path)` — Return a number at a path.
- `JSON_GetString(JSON_OBJECT_HANDLE object, char *path)` — Return a string at a path.
- `JSON_GetObject(JSON_OBJECT_HANDLE object, char *path)` — Return the handle of a nested object.

### Adding values

- `JSON_AddBoolean(JSON_OBJECT_HANDLE object, char *path, int value)`
- `JSON_AddString(JSON_OBJECT_HANDLE object, char *path, char *value)`
- `JSON_AddNumber(JSON_OBJECT_HANDLE object, char *path, double value)`

Adding a value to an existing path replaces a value of the same type. Creating an intermediate object with a conflicting value reports `ERROR_TYPE_MISMATCH`.

### Output and errors

- `JSON_Print(JSON_OBJECT_HANDLE object)` — Print formatted JSON to stdout.
- `JSONDBG_Print(JSON_OBJECT_HANDLE object)` — Print detailed type and structure information to stdout.
- `JSON_Stringify(JSON_OBJECT_HANDLE object)` — Return a newly allocated, compact JSON string. The caller must release it with `free()`.
- `JSON_GetErrno(void)` — Return the error from the most recent library operation.

## Error handling

Most operations expose their status through `JSON_GetErrno()`. Defined error values include:

- `SUCCESS`
- `ERROR_ALLOC_FAILED`
- `ERROR_INVALID_STRING`
- `ERROR_INVALID_BOOLEAN`
- `ERROR_INVALID_NUMBER`
- `ERROR_INVALID_OBJECT`
- `ERROR_INVALID_ARRAY`
- `ERROR_TYPE_MISMATCH`
- `ERROR_INVALID_VALUE_TYPE`
- `ERROR_INVALID_JSON_PATH`

For example:

```c
if (!JSON_GetString(object, "missing")) {
    JSON_ERROR error = JSON_GetErrno();
    /* Handle the error. */
}
```

## Optional output features

`json.h` enables the printing functions by default:

```c
#define JSON_DBG_PRINT
#define JSON_PRINT
```

Comment out either macro before compilation to omit the corresponding implementation and reduce binary size:

```c
/* #define JSON_DBG_PRINT */
/* #define JSON_PRINT */
```

`JSON_Stringify()` is always available and does not depend on these switches.

## Ownership and memory management

- Memory allocated by `JSON_Parse()` and `JSON_AllocObject()` must be released with `JSON_FreeObject()`.
- Memory returned by `JSON_Stringify()` must be released with `free()`.
- The string returned by `JSON_GetString()` belongs to the parsed object. Do not modify or free it directly; release it through `JSON_FreeObject()`.
- Strings passed to `JSON_AddString()` are copied.

## Implementation notes and limitations

This is a compact implementation intended for straightforward JSON documents rather than a fully standards-complete production parser.

- The parser expects the root value to be a JSON object (`{ ... }`).
- Object member names must be quoted strings.
- String parsing finds the next `"` without processing escaped quotes. JSON strings containing escaped quote characters are therefore not fully supported.
- Number parsing uses `strtod()`, but the serializer formats numbers with `%f`, producing six digits after the decimal point.
- `JSON_GetString()` returns a pointer owned by the object.
- The library stores the most recent error in a global variable, so concurrent calls on separate objects require external synchronization.
- Error state is global and may be overwritten by another operation before it is inspected.

## License

Copyright &copy; 2023 Michael Becker.

This project is licensed under the GNU General Public License, either version 3 of the License or (at your option) any later version. See the source headers or [GNU GPL v3](https://www.gnu.org/licenses/gpl-3.0.html) for details.
