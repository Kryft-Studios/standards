# C Alternatives

As C does not support object-oriented language features such as namespaces, classes, constructors, or destructors, Kryft libraries use the following conventions.

## Namespaces

| Type | C++ | C |
|------|-----|---|
| Namespace Function | `Namespace::lowerCamelCase()` | `namespace_lowerCamelCase()` |
| Namespace Constant | `Namespace::SCREAMING_SNAKE_CASE` | `NAMESPACE_SCREAMING_SNAKE_CASE` |
| Namespace Variable | `Namespace::lowerCamelCase` | `namespace_lowerCamelCase` |

## Classes

| Type | C++ | C |
|------|-----|---|
| Constructor | `Class(...)` | `class_create(...)` |
| Member Function | `object->lowerCamelCase(...)` | `class_lowerCamelCase(object, ...)` |
| Destructor | `~Class()` / RAII | `class_destroy(object)` |
