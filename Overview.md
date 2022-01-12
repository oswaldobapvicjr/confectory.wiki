**Confectory** is a modular framework, designed to hide the complexity of handling multiple configuration files for Java applications in general, providing a **reliable** and **fast** and API for parsing data from different resources in a variety of formats and querying data transparently, using a **unified data query language: JSONPath**.

### ![Overview diagram](https://raw.githubusercontent.com/oswaldobapvicjr/confectory/90b365f1f32a19d3ce91e5c3e6b5325b6fb857be/resources/confectory-overview1.svg)

## Features

- Easy configuration setup, always combining a **Source** (e.g.: file or URL) and a **Mapper**
- Data query using either **JSONPath** or user-defined beans
- Support for the **best JSON providers** available in the community (e.g.: Jackson, GSON)
- Accept multiple source configuration **formats** (e.g.: Properties, XML, JSON, YAML, or TOML) and define precedence levels for each one