**Confectory** is a modular framework designed to hide the complexity of handling multiple configuration files for Java applications in general, providing a **reliable** and **fast** API for parsing data from different **sources** (file or URL) in a variety of formats and allowing data access using a **unified query language**.

````mermaid
flowchart TD
    User(["User"]) -->|"property"| c((("`**Confectory**`")))
    User -->|"xpath"| c
    User -->|"jsonpath"| c

    c-->properties("Properties")
    c-->ini("INI")
    c-->xml("XML")
    c-->json("JSON")
    c-->yaml("YAML")
    c-->toml("TOML")
````

## Features

- Easy configuration setup, always combining a **Source** (e.g.: classpath, file system, or URL) and a **Mapper**
- Data query using **JSONPath**, **XPath** or user-defined beans
- Support for the **best JSON providers** available in the community (e.g.: Jackson, GSON)
- **Multiple configuration formats** (e.g.: Properties, INI, XML, JSON, YAML, or TOML) with custom precedence levels
- **Lazy loading** of configuration sources
- Configuration data organization using **namespaces**
- **Merge** of configuration data from different sources