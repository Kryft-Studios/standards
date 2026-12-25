# **C Alternatives**

As C does not support object-oriented language features such as namespaces, classes, constructors, or destructors, Kryft libraries use the following conventions to represent equivalent structures.

## **Namespaces**

| Type                        | C++                                 | C                                  |
| --------------------------- | ----------------------------------- | ---------------------------------- |
| Namespace Function          | `Namespace::lowerCamelCase()`       | `namespace_lowerCamelCase()`       |
| Namespace Constant          | `Namespace::SCREAMING_SNAKE_CASE`   | `NAMESPACE_SCREAMING_SNAKE_CASE`   |
| Namespace Variable          | `Namespace::lowerCamelCase`         | `namespace_lowerCamelCase`         |
| Internal Namespace Function | `ZNamespace::zPascalCase()`         | `znamespace_zPascalCase()`         |
| Internal Namespace Constant | `ZNamespace::zSCREAMING_SNAKE_CASE` | `ZNAMESPACE_ZSCREAMING_SNAKE_CASE` |
| Internal Namespace Variable | `ZNamespace::zPascalCase`           | `znamespace_zPascalCase`           |

## **Classes**

| Type                     | C++                           | C                                   |
| ------------------------ | ----------------------------- | ----------------------------------- |
| Constructor              | `Class(...)`                  | `class_create(...)`                 |
| Member Function          | `object->lowerCamelCase(...)` | `class_lowerCamelCase(object, ...)` |
| Destructor               | `~Class()` / RAII             | `class_destroy(object)`             |
| Internal Constructor     | `ZClass(...)`                 | `zclass_create(...)`                |
| Internal Member Function | `object->zPascalCase(...)`    | `zclass_zPascalCase(object, ...)`   |
| Internal Destructor      | `~ZClass()` / RAII            | `zclass_destroy(object)`            |

## **Types and Structures**

| Type                | C++                    | C                      |
| ------------------- | ---------------------- | ---------------------- |
| Structure           | `PascalCase`           | `snake_case`           |
| Internal Structure  | `ZPascalCase`          | `z_snake_case`         |
| Type Alias          | `PascalCase`           | `snake_case`           |
| Internal Type Alias | `ZPascalCase`          | `z_snake_case`         |
| Enum                | `PascalCase`           | `snake_case`           |
| Enum Member         | `SCREAMING_SNAKE_CASE` | `SCREAMING_SNAKE_CASE` |

## **General Identifiers**

| Type              | C++                     | C                        |
| ----------------- | ----------------------- | ------------------------ |
| Variable          | `lowerCamelCase`        | `lower_snake_case`       |
| Internal Variable | `zPascalCase`           | `z_snake_case`           |
| Constant          | `SCREAMING_SNAKE_CASE`  | `SCREAMING_SNAKE_CASE`   |
| Internal Constant | `zSCREAMING_SNAKE_CASE` | `Z_SCREAMING_SNAKE_CASE` |
| Function          | `lowerCamelCase()`      | `lower_snake_case()`     |
| Internal Function | `zPascalCase()`         | `z_snake_case()`         |
