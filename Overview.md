**Confectory** is a modular framework designed to hide the complexity of handling multiple configuration files for Java applications in general, providing a **reliable** and **fast** API for parsing data from different **sources** (file or URL) in a variety of formats and allowing data access using a **unified query language**.

### ![Overview diagram](https://raw.githubusercontent.com/oswaldobapvicjr/confectory/master/resources/confectory-overview2.svg)

## Features

- Easy configuration setup, always combining a **Source** (e.g.: file or URL) and a **Mapper**
- Data query using **JSONPath**, **XPath** or user-defined beans
- Support for the **best JSON providers** available in the community (e.g.: Jackson, GSON)
- **Multiple configuration formats** (e.g.: Properties, INI, XML, JSON, YAML, or TOML) with custom precedence levels for each source
- **Lazy loading** of configuration sources
- Configuration data organization using **namespaces**
- **Merge** of configuration data from different sources