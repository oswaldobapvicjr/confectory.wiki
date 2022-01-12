- [[Load properties file from classpath|Examples#load-properties-file-from-classpath]]
- Load JSON document from the file system as JSONObject
- Load XML document from a URL as JSONObject
- Load JSON document as POJO using Gson
- Load YAML document as JSONObject using SnakeYAML
- Load YAML document as POJO using Jackson 2
- Load TOML document as Jackson's JsonNode

## Load properties file from classpath

This example demonstrates how to load a properties file from the classpath.

| :information_source: Required module  |  confectory-core |
|---------------------------------------|------------------|

1. Using the `ConfigurationBuilder` class, create a new `Configuration` of `java.util.Properties`, combined with the `ClasspathFileSource` and the `PropertiesMapper`:

````java
Configuration<Properties> config = new ConfigurationBuilder<Properties>()
        .source(SourceFactory.classpathFileSource("myapp.properties"))
        .mapper(new PropertiesMapper())
        .build();
````

2. Use the *getters* available in the `Configuration` class to access the loaded properties values:

````java
System.out.println(config.getString("my-host"));
````
