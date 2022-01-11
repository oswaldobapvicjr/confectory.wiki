**Confectory** is available at the Maven Central repository and should be preferably downloaded using a compatible dependency management system, such as Apache Maven, Gradle, Grape, Ivy, etc.

Because Confectory is a **modular** project, we offer separate dependencies that can be selected according to your needs, optimizing your application and reducing the amount of unintended transitive dependencies.

| Module                                                                                                                                   | Providers         | Properties | XML     | JSON    | YAML    | TOML    |
|------------------------------------------------------------------------------------------------------------------------------------------|-------------------|:----------:|:-------:|:-------:|:-------:|:-------:|
| [**confectory-core**](https://maven-badges.herokuapp.com/maven-central/net.obvj/confectory-core)                                         | Java + json-smart | &#9745;    | --      | --      | --      | --      |
| [**confectory-datamapper-lite**](https://maven-badges.herokuapp.com/maven-central/net.obvj/confectory-datamapper-lite)                   | json.org          | &#9745;    | &#9745; | &#9745; | --      | --      |
| [**confectory-datamapper-gson**](https://maven-badges.herokuapp.com/maven-central/net.obvj/confectory-datamapper-gson)                   | Google Gson       | --         | --      | &#9745; | --      | --      |
| [**confectory-datamapper-jackson2-json**](https://maven-badges.herokuapp.com/maven-central/net.obvj/confectory-datamapper-jackson2-json) | Jackson 2         | --         | --      | &#9745; | --      | --      |
| [**confectory-datamapper-jackson2-xml**](https://maven-badges.herokuapp.com/maven-central/net.obvj/confectory-datamapper-jackson2-xml)   | Jackson 2         | --         | &#9745; | &#9745; | --      | --      |
| [**confectory-datamapper-jackson2-yaml**](https://maven-badges.herokuapp.com/maven-central/net.obvj/confectory-datamapper-jackson2-yaml) | Jackson 2         | --         | --      | &#9745; | &#9745; | --      |
| [**confectory-datamapper-jackson2-toml**](https://obvj.net/confectory)                                                                   | Jackson 2         | --         | --      | &#9745; | --      | &#9745; |
| [**confectory-datamapper-snakeyaml**](https://obvj.net/confectory)                                                                       | SnakeYAML         | --         | --      | &#9745; | &#9745; | --      |
