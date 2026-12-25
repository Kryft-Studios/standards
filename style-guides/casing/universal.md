## **Universal Casing Style Guide for Code in Kryft Studios**

| Type                                      | Public                                 | Internal                                                                      | Exceptions                                                                               |
| ----------------------------------------- | -------------------------------------- | ----------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| **Class**                                 | `PascalCase`                           | `ZPascalCase`                                                                 | JavaScript constructor functions                                                         |
| **Method**                                | `camelCase`                            | `zPascalCase`                                                                 | JavaScript function-valued variables (e.g. `Symbol.*`); C++ constructors and destructors |
| **Types, Interfaces**                     | `PascalCase`                           | `ZPascalCase`                                                                 | TypeScript types/interfaces extending a function, namespace, or class; external APIs     |
| **Variables, Properties, Private Fields** | `camelCase`                            | `zPascalCase`                                                                 | Members extending another namespace, class, etc.; external APIs                          |
| **Constants, Constant Properties**        | `SCREAMING_SNAKE_CASE`                 | `zSCREAMING_SNAKE_CASE`                                                       | Local/module-scoped constants may use `camelCase`; external APIs                         |
| **Enum**                                  | `PascalCase`                           | `ZPascalCase`                                                                 | TypeScript enums extending a function, class, or namespace; external APIs                |
| **Enum Members**                          | `SCREAMING_SNAKE_CASE`                 | JavaScript: `$SCREAMING_SNAKE_CASE`; other languages: `_SCREAMING_SNAKE_CASE` | External APIs                                                                            |
| **Namespace**                             | `PascalCase`                           | `ZPascalCase`                                                                 | None                                                                                     |
| **Modules, Files, Directories**           | `camelCase`                            | `_camelCase`                                                                  | External tooling                                                                         |
| **Packages**                              | `kebab-case` or `@scope/kebab-case`    | `@kryft/**` (JavaScript packages)                                             | Preserve established package names                                                       |
| **Generic Parameters**                    | `PascalCase`                           | `_PascalCase`                                                                 | Conventional single-letter parameters (`T`, `K`, `V`, `E`, etc.)                         |
| **Union Discriminators**                  | `kebab-case`                           | `$kebab-case`                                                                 | External/serialized data                                                                 |
| **Keys**                                  | `lowerCamelCase`                       | `zPascalCase`                                                                 | External/serialized data; numeric and symbol keys are exempt                             |
| **Symbols**                               | `SCREAMING_SNAKE_CASE`                 | `_SCREAMING_SNAKE_CASE`                                                       | Preserve well-known JavaScript symbol names (e.g. `Symbol.iterator`)                     |
| **Error Codes**                           | `SCREAMING_SNAKE_CASE`                 | `$SCREAMING_SNAKE_CASE`                                                       | External APIs                                                                            |
| **Event Names**                           | `kebab-case`                           | `$kebab-case`                                                                 | External event systems                                                                   |
| **CSS Classes**                           | `kebab-case`                           | `_kebab-case`                                                                 | Third-party/framework classes                                                            |
| **Environment Variables**                 | `SCREAMING_SNAKE_CASE`                 | `$SCREAMING_SNAKE_CASE`                                                       | None                                                                                     |
| **CLI Flags**                             | `kebab-case`                           | `_kebab-case`                                                                 | Third-party CLI compatibility                                                            |
| **Notation**                              | `name$(notationInfo_notationValue)...` | `zName$(notationInfo_notationValue)...`                                       | None                                                                                     |

## **Notation**

Kryft Studios notation follows this general structure:

```plaintext
name$(notationInfo_notationValue)...
```

Where:

- `name` is the identifier being described.
- `notationInfo` describes the meaning or category of the notation.
- `notationValue` contains the associated value.
- `...` indicates that additional notation groups may follow.

For example, unit notation:

```plaintext
distance$unit_meters
timeout$unit_milliseconds
angle$unit_radians
```

Multiple notation groups:

```plaintext
distance$unit_meters$precision_2
```

Internal identifier:

```plaintext
zDistance$unit_meters
```

The notation vocabulary is defined separately from the casing rules.
