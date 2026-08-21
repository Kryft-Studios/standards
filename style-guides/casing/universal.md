# Universal Casing Style Guide for Code in Kryft Studios

| Type                                      | Casing                                           | Exceptions                                                                                                                                                                                                 |
| ----------------------------------------- | ------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Class**                                 | `PascalCase`                                     | **JavaScript:** The function is a constructor function                                                                                                                                                     |
| **Method**                                | `camelCase`                                      | **JavaScript:** The function is a variable value, such as `Symbol.*`<br>**C++:** The function is a constructor or destructor                                                                               |
| **Types, Interfaces**                     | `SCREAMING_SNAKE_CASE`                           | **TypeScript:** The type/interface is an extension of a function, namespace, or class<br>**External APIs:** Preserve the casing required by the external API                                               |
| **Variables, Properties, Private Fields** | `camelCase`                                      | The variable is an extension of another namespace, class, etc.<br>**External APIs:** Preserve the casing required by the external API                                                                      |
| **Constants, Constant Properties**        | `SCREAMING_SNAKE_CASE`                           | **Non-global constants:** Local/module-scoped constants may use `camelCase` when they are not intended as globally shared constants<br>**External APIs:** Preserve the casing required by the external API |
| **Enum**                                  | `PascalCase`                                     | **TypeScript:** The enum is an extension of a function, class, or namespace<br>**External APIs:** Preserve the casing required by the external API                                                         |
| **Enum Members**                          | `SCREAMING_SNAKE_CASE`                           | **External APIs:** Preserve the casing required by the external API                                                                                                                                        |
| **Namespace**                             | `PascalCase`                                     | None                                                                                                                                                                                                       |
| **Modules, Files, Directories**           | `camelCase`                                      | **External tooling:** Preserve names required by the tool or ecosystem                                                                                                                                     |
| **Packages**                              | `kebab-case` or `@scope/kebab-case`              | **Existing packages:** Preserve an established package name when publishing or maintaining compatibility                                                                                                   |
| **Generic Parameters**                    | `PascalCase`                                     | **Single-letter conventional parameters:** `T`, `K`, `V`, `E`, etc.                                                                                                                                        |
| **Union Discriminators**                  | `lowerCamelCase`                                 | **External/serialized data:** Preserve the casing required by the serialization format or API                                                                                                              |
| **Keys**                                  | `lowerCamelCase`                                 | **External/serialized data:** Preserve the casing required by the external format<br>**Numeric/symbol keys:** Not applicable                                                                               |
| **Decorators**                            | `PascalCase`                                     | **Third-party decorators:** Preserve the decorator's original name                                                                                                                                         |
| **Symbols**                               | `lowerCamelCase`                                 | **Well-known JavaScript symbols:** Preserve the standardized name, such as `Symbol.iterator`                                                                                                               |
| **Error Codes**                           | `SCREAMING_SNAKE_CASE`                           | **External APIs:** Preserve the casing required by the API                                                                                                                                                 |
| **Event Names**                           | `lowerCamelCase`                                 | **External event systems:** Preserve the casing required by the event system                                                                                                                               |
| **CSS Classes**                           | `kebab-case`                                     | **Third-party/framework classes:** Preserve the required class name                                                                                                                                        |
| **Environment Variables**                 | `SCREAMING_SNAKE_CASE`                           | None                                                                                                                                                                                                       |
| **CLI Flags**                             | `kebab-case`                                     | **Third-party CLI compatibility:** Preserve the required flag name                                                                                                                                         |
| **Notation**                              | `name$notationInfo_notationValue$returns_string` | None                                                                                                                                                                                                       |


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
