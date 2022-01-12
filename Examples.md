- [[Load properties file from classpath|Examples#load-properties-file-from-classpath]]
- [[Load JSON document from the file system as JSONObject|Load-json-document-from-the-file-system-as-jsonobject]]
- Load XML document from a URL as JSONObject
- Load JSON document as POJO using Gson
- Load YAML document as JSONObject using SnakeYAML
- Load YAML document as POJO using Jackson 2
- Load TOML document as Jackson's JsonNode

***

## Load properties file from classpath

This example demonstrates how to load a properties file from the classpath.

| :information_source: Required module  |  confectory-core |
|---------------------------------------|------------------|

1. Using the `ConfigurationBuilder` class, create a new `Configuration` of `java.util.Properties`, combined with the `ClasspathFileSource` and the `PropertiesMapper`:

````java
import java.util.Properties;
import net.obvj.confectory.*;
...
Configuration<Properties> config = new ConfigurationBuilder<Properties>()
        .source(new ClasspathFileSource("myapp.properties"))
        .mapper(new PropertiesMapper())
        .build();
````

2. Use the *getters* available in the `Configuration` class to access the loaded properties values by key:

````java
System.out.println(config.getString("my-host"));
````

***

## Load JSON document from the file system as JSONObject

This example demonstrates how to load a JSON document from a local file in the file system as a `JSONObject` (json.org reference implementation).

| :information_source: Required module  |  confectory-datamapper-lite |
|---------------------------------------|-----------------------------|

1. Using the `ConfigurationBuilder` class, create a new `Configuration` of `org.json.JSONObject`, combined with the `FileSource` and the `JSONObjectMapper`:

````java
import org.json.JSONObject;
import net.obvj.confectory.*;
...
Configuration<JSONObject> config = new ConfigurationBuilder<JSONObject>()
        .source(new FileSource("${HOME}/myapp/myconf.json"))
        .mapper(new JSONObjectMapper())
        .build();
````

2. Use the *getters* available in the `Configuration` class to access the loaded properties values using JSONPath expressions:

````java
System.out.println(config.getString("$.agents.agent[?(@.class=='Agent1')].interval"));
````

3. (Optional) Use the `getBean()` method to access the actual `JSONObject` parsed by this Configuration:

````java
JSONObject json = config.getBean();
````

