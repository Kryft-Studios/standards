# Universal Casing Style Guide for Code in Kryft Studios

| Type                                      | Casing                                           | Exceptions                                                                                                                   |
| ----------------------------------------- | ------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------- |
| **Class**                                 | `PascalCase`                                     | **JavaScript:** The function is a constructor function                                                                       |
| **Method**                                | `camelCase`                                      | **JavaScript:** The function is a variable value, such as `Symbol.*`<br>**C++:** The function is a constructor or destructor |
| **Types, Interfaces**                     | `SCREAMING_SNAKE_CASE`                           | **TypeScript:** The type/interface is an extension of a function, namespace, or class                                        |
| **Variables, Properties, Private Fields** | `camelCase`                                      | The variable is an extension of another namespace, class, etc.                                                               |
| **Constants, Constant Properties**        | `SCREAMING_SNAKE_CASE`                           | None                                                                                                                         |
| **Enum**                                  | `PascalCase`                                     | **TypeScript:** The enum is an extension of a function, class, or namespace                                                  |
| **Enum Members**                          | `SCREAMING_SNAKE_CASE`                           | None                                                                                                                         |
| **Namespace**                             | `PascalCase`                                     | None                                                                                                                         |
| **Modules, Files, Directories**           | `camelCase`                                      | None                                                                                                                         |
| **Packages**                              | `kebab-case` or `@scope/kebab-case`              | None                                                                                                                         |
| **Generic Parameters**                    | `PascalCase`                                     | None                                                                                                                         |
| **Union Discriminators**                  | `lowerCamelCase`                                 | None                                                                                                                         |
| **Keys**                                  | `lowerCamelCase`                                 | None                                                                                                                         |
| **Decorators**                            | `PascalCase`                                     | None                                                                                                                         |
| **Symbols**                               | `lowerCamelCase`                                 | None                                                                                                                         |
| **Error Codes**                           | `SCREAMING_SNAKE_CASE`                           | None                                                                                                                         |
| **Event Names**                           | `lowerCamelCase`                                 | None                                                                                                                         |
| **CSS Classes**                           | `kebab-case`                                     | None                                                                                                                         |
| **Environment Variables**                 | `SCREAMING_SNAKE_CASE`                           | None                                                                                                                         |
| **CLI Flags**                             | `kebab-case`                                     | None                                                                                                                         |
| **Notation**                              | `name$notationInfo_notationValue$returns_string` | None                                                                                                                         |

## Notation

Kryft Studios notation follows this general structure:

```text
name$notationInfo_notationValue$returns_string
```

Where:

* `name` is the identifier being described.
* `notationInfo` describes the meaning or category of the notation.
* `notationValue` contains the associated value.
* `returns_string` describes the expected return/result representation.

For example, if you establish a notation for units:

```text
distance$unit_meters
timeout$unit_milliseconds
angle$unit_radians
```

The exact notation vocabulary can then be defined separately without changing the casing rules.
