**Confectory** is a modular framework, designed to hide the complexity of handling multiple configuration files for Java applications in general, providing a **reliable** and **fast** API for parsing data from different **sources** (file or URL) in a variety of formats and querying data transparently, using a **unified data query language**: JSONPath.

### ![Overview diagram](https://raw.githubusercontent.com/oswaldobapvicjr/confectory/master/resources/confectory-overview2.svg)

## Features

- Easy configuration setup, always combining a **Source** (e.g.: file or URL) and a **Mapper**
- Data query using **JSONPath**, **XPath** or user-defined beans
- Support for the **best JSON providers** available in the community (e.g.: Jackson, GSON)
- Accept multiple source configuration **formats** (e.g.: Properties, INI, XML, JSON, YAML, or TOML) and define precedence levels for each one
- **Merge** configuration data from different sources