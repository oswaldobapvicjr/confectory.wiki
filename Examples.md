### Summary

- [[Load properties file from classpath (generic way)|Examples#load-properties-file-from-classpath-generic-way]]
- [[Load properties file from classpath (type-safe way)|Examples#load-properties-file-from-classpath-type-safe-way]]
- [[Load properties file as POJO|Examples#load-properties-file-as-pojo]]
- [[Load INI file as POJO|Examples#load-ini-file-as-pojo]]
- [[Load JSON document from the file system as JSONObject|Examples#Load-json-document-from-the-file-system-as-jsonobject]]
- [[Load JSON document as POJO using Gson|Examples#Load-json-document-as-pojo-using-gson]]
- [[Load XML file from classpath|Examples#Load-xml-file-from-classpath]]
- [[Load XML from URL as JSONObject|Examples#Load-xml-from-url-as-jsonobject]]
- [[Load YAML document as JSONObject using SnakeYAML|Examples#Load-yaml-document-as-jsonobject-using-snakeyaml]]
- [[Load TOML document as JsonNode|Examples#Load-toml-document-as-jsonnode]]
- [[Merge two YAML files|Examples#Merge-two-yaml-files]]




***




# Load properties file from classpath (generic way)

This example demonstrates loading a properties file from the classpath.

![Static Badge](https://img.shields.io/badge/Required_module-confectory--core-darkslategray?logo=json)
![Static Badge](https://img.shields.io/badge/Required_version-2.6.0%2B-darkslategray?logo=json)
![Static Badge](https://img.shields.io/badge/Complexity-low-darkslategray)

```mermaid
flowchart LR
  subgraph Configuration
    direction LR
    object["☕ Properties"]
  end
  u@{ shape: text, label: ["👤\nUser"]} -- 1️⃣ build --> Configuration
  object -- 2️⃣ load --> file@{ shape: doc, label: "📄 my-app.properties"}
  u -- 3️⃣ get...(key) --> Configuration
```


> Suppose you have the following properties file in your classpath (my-app.properties):
>
> ````properties
> web.enable=true
> web.host=localhost
> web.port=1910
> ````

1. Using the `ConfigurationBuilder` class, create a new `Configuration<?>` as follows:

````java
import net.obvj.confectory.*;
...
Configuration<?> config = Configuration.builder()
        .source("my-app.properties"))
        .build();
````

2. Use the *getters* available in the `Configuration` class to access the loaded properties values by key:

````java
System.out.println(config.getBoolean("web.enable")); // result: true
System.out.println(config.getString("web.host"));    // result: "localhost"
System.out.println(config.getInteger("web.port"));   // result: 1910
````

<table>
<tr><td>
🔝 [[Back to top|Examples]]
</td></tr>
</table>




***




# Load properties file from classpath (type-safe way)

This example demonstrates loading a properties file from the classpath.

![Static Badge](https://img.shields.io/badge/Required_module-confectory--core-darkslategray?logo=json)
![Static Badge](https://img.shields.io/badge/Required_version-1.0.0%2B-darkslategray?logo=json)
![Static Badge](https://img.shields.io/badge/Complexity-low-darkslategray)

```mermaid
flowchart LR
  subgraph Configuration
    direction TB
    object["☕ Properties"]
  end
  u@{ shape: text, label: ["👤\nUser"]} -- 1️⃣ build --> Configuration
  object -- 2️⃣ load --> file@{ shape: doc, label: "📄 my-app.properties"}
  u -- 3️⃣ get...(key) --> Configuration
```

> Suppose you have the following properties file in your classpath (my-app.properties):
>
> ````properties
> web.enable=true
> web.host=localhost
> web.port=1910
> ````

1. Using the `ConfigurationBuilder` class, create a new `Configuration` of `java.util.Properties`, combined with the `ClasspathFileSource` and the `PropertiesMapper`:

````java
import java.util.Properties;
import net.obvj.confectory.*;
...
Configuration<Properties> config = new ConfigurationBuilder<Properties>()
        .source(new ClasspathFileSource("my-app.properties"))
        .mapper(new PropertiesMapper())
        .build();
````

2. Use the *getters* available in the `Configuration` class to access the loaded properties values by key:

````java
System.out.println(config.getBoolean("web.enable")); // result: true
System.out.println(config.getString("web.host"));    // result: "localhost"
System.out.println(config.getInteger("web.port"));   // result: 1910
````

<table>
<tr><td>
🔝 [[Back to top|Examples]]
</td></tr>
</table>




***




# Load properties file as POJO

This example demonstrates loading a properties file into a POJO (user-defined object).

![Static Badge](https://img.shields.io/badge/Required_module-confectory--core-darkslategray?logo=json)
![Static Badge](https://img.shields.io/badge/Required_version-1.2.0%2B-darkslategray?logo=json)
![Static Badge](https://img.shields.io/badge/Complexity-low-darkslategray)

```mermaid
flowchart LR
  subgraph Configuration
    direction TB
    object["☕ MyProperties"]
  end
  u@{ shape: text, label: ["👤\nUser"]} -- 1️⃣ build --> Configuration
  object -- 2️⃣ load as POJO --> file@{ shape: doc, label: "📄 my-app.properties"}
  u -- 3️⃣ get() --> Configuration
```

> Suppose you have the following properties file in your classpath (my-app.properties):
>
> ````properties
> web.host=localhost
> web.port=1910
> ````
>
> And the following class:
>
> ````java
> public class MyProperties {
>     @Property("web.host") private String host;
>     @Property("web.port") private int port;
>     // getters and setters omitted
> ````

1. Using the `ConfigurationBuilder` class, create a new `Configuration` of `MyProperties`, combined with the `PropertiesToObjectMapper`:

````java
Configuration<MyProperties> config = new ConfigurationBuilder<MyProperties>()
        .source(new ClasspathFileSource("my-app.properties"))
        .mapper(new PropertiesToObjectMapper<>(MyProperties.class))
        .build();
````

2. Use the `getBean()` method available in the `Configuration` class to access the loaded object:

````java
MyProperties myProperties = config.getBean();
String host = myProperties.getHost();
int port = myProperties.getPort();
````

<table>
<tr><td>
🔝 [[Back to top|Examples]]
</td></tr>
</table>




***




# Load INI file as POJO

This example demonstrates loading an INI file into a POJO (user-defined object).

![Static Badge](https://img.shields.io/badge/Required_module-confectory--core-darkslategray?logo=json)
![Static Badge](https://img.shields.io/badge/Required_version-2.0.0%2B-darkslategray?logo=json)
![Static Badge](https://img.shields.io/badge/Complexity-low-darkslategray)

```mermaid
flowchart LR
  subgraph Configuration
    direction TB
    object["☕ MyConfig"]
  end
  u@{ shape: text, label: ["👤\nUser"]} -- 1️⃣ build --> Configuration
  object -- 2️⃣ load as POJO --> file@{ shape: doc, label: "📄 my-app.ini"}
  u -- 3️⃣ get() --> Configuration
```

> Suppose you have the following INI file in your classpath (my-app.ini):
>
> ````ini
> ;Sample INI file
> title          My Application
> debug_mode     false
> 
> [render]
> ;This section contains parameters to tune the speed and quality of the graphics
> frameskip      0
> scaler         normal2x
> 
> [network]
> read_timeout   0
> write_timeout  0
> ````
>
> And the following classes:
>
> ````java
> public class MyConfig {
>     @Property("title") private final String title;
>     @Property("debug_mode") private final boolean debugMode;
>     @Property("render") private final RenderConfig render;
>     @Property("network") private final NetworkConfig network;
>     // getters omitted
> }
> ...
> class RenderConfig {
>     @Property("frameskip") private final int frameSkip;
>     @Property("scaler") private final String scaler;
>     // getters omitted
> }
> ...
> class NetworkConfig {
>     @Property("read_timeout") private final int readTimeout;
>     @Property("write_timeout") private final int writeTimeout;
>     // getters omitted
> }
> ````

1. Using the `ConfigurationBuilder` class, create a new `Configuration` of `MyConfig`, combined with the `INIToObjectMapper`:

````java
Configuration<MyProperties> config = new ConfigurationBuilder<MyConfig>()
        .source(new ClasspathFileSource("my-app.ini"))
        .mapper(new INIToObjectMapper<>(MyConfig.class))
        .build();
````

2. Use the `getBean()` method available in the `Configuration` class to access the loaded object:

````java
MyConfig myConfig = config.getBean();
boolean debugMode = myConfig.isDebugMode();
int readTimeout = myConfig.getNetworkConfig().getReadTimeout();
````

<table>
<tr><td>
🔝 [[Back to top|Examples]]
</td></tr>
</table>





***




# Load JSON document from the file system as JSONObject

This example demonstrates loading a JSON document from a local file in the file system as a `JSONObject` (json-smart implementation).

![Static Badge](https://img.shields.io/badge/Required_module-confectory--core-darkslategray?logo=json)
![Static Badge](https://img.shields.io/badge/Required_version-1.0.0%2B-darkslategray?logo=json)
![Static Badge](https://img.shields.io/badge/Complexity-low-darkslategray)

```mermaid
flowchart LR
  subgraph Configuration
    direction TB
    object["☕ JSONObject"]
  end
  u@{ shape: text, label: ["👤\nUser"]} -- 1️⃣ build --> Configuration
  object-- 2️⃣ load --> file@{ shape: doc, label: "📄 agents.json"}
  u-- 3️⃣ get...(jsonpath) --> Configuration
```

> Suppose you have the following JSON document in the file system (agents.json):
>
> ````json
> {
>   "enabled": true,
>   "agents": [
>     {
>       "class": "Agent1",
>       "interval": "*/2 * * * *"
>     },
>     {
>       "class": "Agent2",
>       "interval": "10s"
>     }
>   ]
> }
> ````

1. Using the `ConfigurationBuilder` class, create a new `Configuration` of `net.minidev.json.JSONObject`, combined with the `FileSource` and the `JSONObjectMapper`:

````java
import net.obvj.confectory.*;
import net.minidev.json.JSONObject;
...
Configuration<JSONObject> config = new ConfigurationBuilder<JSONObject>()
        .source(new FileSource("${HOME}/myapp/myconf.json"))
        .mapper(new JSONObjectMapper())
        .build();
````

2. Use the *getters* available in the `Configuration` class to access document data using JSONPath expressions:

````java
System.out.println(config.getString("$.agents[?(@.class=='Agent1')].interval")); // result: "*/2 * * * *"
````

3. (Optional) Use the `getBean()` method to access the actual `JSONObject` parsed by this Configuration:

````java
JSONObject json = config.getBean();
````

<table>
<tr><td>
🔝 [[Back to top|Examples]]
</td></tr>
</table>




***




# Load JSON document as POJO using Gson

This example demonstrates loading a JSON document into a POJO (user-defined object) using Gson as the mapping provider.

![Static Badge](https://img.shields.io/badge/Required_module-confectory--datamapper--gson-darkslategray?logo=json)
![Static Badge](https://img.shields.io/badge/Required_version-1.2.0%2B-darkslategray?logo=json)
![Static Badge](https://img.shields.io/badge/Complexity-low-darkslategray)

```mermaid
flowchart LR
  subgraph Configuration
    direction TB
    object["☕ MyBean"]
  end
  u@{ shape: text, label: ["👤\nUser"]} -- 1️⃣ build --> Configuration
  object-- 2️⃣ load as POJO --> file@{ shape: doc, label: "📄 agents.json"}
  u-- 3️⃣ get() --> Configuration
```

> Suppose you have the following JSON document in your classpath (agents.json):
>
> ````json
> {
>   "enabled": true,
>   "agents": [
>     {
>       "class": "Agent1",
>       "interval": "*/2 * * * *"
>     },
>     {
>       "class": "Agent2",
>       "interval": "10s"
>     }
>   ]
> }
> ````
>
> And the following classes:
>
> ````java
> public class MyBean {
>     private boolean enabled;
>     private List<Agent> agents;
>     // getters and setters omitted
> }
> ...
> class Agent {
>     @SerializedName("class") // com.google.gson.annotations
>     private String clazz;
>     private String interval;
>     // getters and setters omitted
> }
> ````

1. Using the `ConfigurationBuilder` class, create a new `Configuration` of `MyBean`, combined with the `GsonJsonToObjectMapper`:

````java
Configuration<MyBean> config = new ConfigurationBuilder<MyBean>()
        .source("classpath://agents.json") // dynamic source
        .mapper(new GsonJsonToObjectMapper<>(MyBean.class))
        .build();
````

2. Use the `getBean()` method available in the `Configuration` class to access the loaded object:

````java
MyBean myBean = config.getBean();
````

<table>
<tr><td>
🔝 [[Back to top|Examples]]
</td></tr>
</table>





***




# Load XML file from classpath

This example demonstrates loading an XML document from the classpath and uses XPath to query its elements and attributes.

![Static Badge](https://img.shields.io/badge/Required_module-confectory--core-darkslategray?logo=xml)
![Static Badge](https://img.shields.io/badge/Required_version-2.4.0%2B-darkslategray?logo=xml)
![Static Badge](https://img.shields.io/badge/Complexity-low-darkslategray)

```mermaid
flowchart LR
  subgraph Configuration
    direction TB
    object["☕ Document"]
  end
  u@{ shape: text, label: ["👤\nUser"]} -- 1️⃣ build --> Configuration
  object -- 2️⃣ load --> file@{ shape: doc, label: "📄 agents.xml"}
  u-- 3️⃣ get...(xpath) --> Configuration
```

> Suppose you have the following XML file available in your classpath (agents.xml):
>
> ````xml
> <conf>
>     <enabled>true</enabled>
>     <agents>
>         <agent>
>             <class>Agent1</class>
>             <interval>*/2 * * * *</interval>
>         </agent>
>         <agent>
>             <class>Agent2</class>
>             <interval>10s</interval>
>         </agent>
>     </agents>
> </conf>
> ````

1. Using the `ConfigurationBuilder` class, create a new `Configuration` of `org.w3c.dom.Document` with a `DocumentMapper`:

````java
import org.w3c.dom.Document;
import net.obvj.confectory.*;
...
Configuration<Document> config = new ConfigurationBuilder<Document>()
        .source("classpath://agents.xml")
        .mapper(new DocumentMapper())
        .build();
````

2. Use the *getters* available in the `Configuration` class to access document data using **XPath** expressions:

````java
System.out.println(config.getString("/conf/enabled")); // result: true
System.out.println(config.getString("//agents/agent[1]/class")); // result: "Agent1"
System.out.println(config.getString("//agents/agent[class='Agent2']/interval")); // result: "10s"

````

<table>
<tr><td>
🔝 [[Back to top|Examples]]
</td></tr>
</table>




***




# Load XML from URL as JSONObject

This example demonstrates loading an XML document from a URL into a `JSONObject` (json.org reference implementation).

![Static Badge](https://img.shields.io/badge/Required_module-confectory--datamapper--json--org-darkslategray?logo=json)
![Static Badge](https://img.shields.io/badge/Required_version-1.2.0%2B-darkslategray?logo=json)
![Static Badge](https://img.shields.io/badge/Complexity-medium-yellow)

```mermaid
flowchart LR
  subgraph Configuration
    direction LR
    object["☕ JSONObject"]
  end
  u@{ shape: text, label: ["👤\nUser"]} -- 1️⃣ build --> Configuration
  object -- 2️⃣ load XML as JSON --> file@{ shape: cloud, label: "🌍 myserver:8080/config"}
  u -- 3️⃣ get...(jsonpath) --> Configuration
```

> Suppose you have the following XML document returned by a URL:
>
> ````xml
> <conf>
>     <enabled>true</enabled>
>     <agents>
>         <agent>
>             <class>Agent1</class>
>             <interval>*/2 * * * *</interval>
>         </agent>
>         <agent>
>             <class>Agent2</class>
>             <interval>10s</interval>
>         </agent>
>     </agents>
> </conf>
> ````

1. Using the `ConfigurationBuilder` class, create a new `Configuration` of `org.json.JSONObject`, combined with the `URLSource` and the `JsonOrgXMLToJSONObjectMapper`:

````java
import org.json.JSONObject;
import net.obvj.confectory.*;
...
Configuration<JSONObject> config = new ConfigurationBuilder<JSONObject>()
        .source(new URLSource("http://myserver:8080/config"))
        .mapper(new JsonOrgXMLToJSONObjectMapper())
        .build();
````

> [!IMPORTANT]
> Because of differences between XML and JSON formats, the document structure may suffer modifications in this transformation. Find additional details [here](https://javadoc.io/doc/net.obvj/confectory-datamapper-json-org/latest/net/obvj/confectory/mapper/JsonOrgXMLToJSONObjectMapper.html).

> [!WARNING]
> The generated JSON object may vary depending on the selected `Mapper` implementation.

2. If you want to check the parse result, you can print the generated JSONObject:

````java
JSONObject json = config.getBean();
System.out.println(json.toString(2)); // pretty-printed JSON with indentation factor of 2
````

> [!NOTE]
> The JSON generated by this configuration will be as follows:
>
> ````json
> {"conf": {
>   "enabled": true,
>   "agents": {"agent": [
>     {
>       "class": "Agent1",
>       "interval": "*/2 * * * *"
>     },
>     {
>       "class": "Agent2",
>       "interval": "10s"
>     }
>   ]}
> }}
> ````

3. Use the *getters* available in the `Configuration` class to access document data using JSONPath expressions:

````java
System.out.println(config.getString("**.agent[?(@.class=='Agent1')].interval")); // result: "*/2 * * * *"
````

<table>
<tr><td>
🔝 [[Back to top|Examples]]
</td></tr>
</table>



***




# Load YAML document as JSONObject using SnakeYAML

This example demonstrates loading a YAML document into a `JSONObject`.

![Static Badge](https://img.shields.io/badge/Required_module-confectory--datamapper--snakeyaml-darkslategray?logo=yaml)
![Static Badge](https://img.shields.io/badge/Required_version-1.1.0%2B-darkslategray?logo=yaml)
![Static Badge](https://img.shields.io/badge/Complexity-medium-yellow)

```mermaid
flowchart LR
  subgraph Configuration
    direction LR
    object["☕ JSONObject"]
  end
  u@{ shape: text, label: ["👤\nUser"]} -- 1️⃣ build --> Configuration
  object -- 2️⃣ load as JSON --> file@{ shape: doc, label: "📄 person.yaml"}
  u -- 3️⃣ get...(jsonpath) --> Configuration
```

> Suppose you have the following YAML document (person.yaml):
>
> ````yaml
> firstName: John
> lastName: Doe
> age: 31
> contactDetails:
>    - type: mobile
>      number: 123456789
>    - type: landline
>      number: 456786868
> ````

1. Using the `ConfigurationBuilder` class, create a new `Configuration` of `net.minidev.json.JSONObject` (json-smart implementation), combined with the `YAMLToJSONObjectMapper`:

````java
import net.minidev.json.JSONObject;
import net.obvj.confectory.*;
...
Configuration<JSONObject> config = new ConfigurationBuilder<JSONObject>()
        .source("classpath://person.yaml") // dynamic source
        .mapper(new YAMLToJSONObjectMapper())
        .build();
````

> [!TIP]
> Since json-smart's JSONObject extends `java.util.HashMap`, there is no overhead in converting from SnakeYAML map to this JSON implementation.

2. If you want to check the parse result, you can print the generated JSONObject:

````java
JSONObject json = config.getBean();
System.out.println(json.toJSONString());
````

> [!NOTE]
> The JSON generated by this configuration will be as follows:
>
> ````json
> {
>   "firstName": "John",
>   "lastName": "Doe",
>   "contactDetails": [
>     {
>       "type": "mobile",
>       "number": 123456789
>     },
>     {
>       "type": "landline",
>       "number": 456786868
>     }
>   ],
>   "age": 31,
> }
> ````

3. Use the *getters* available in the `Configuration` class to access document data using JSONPath expressions:

````java
System.out.println(config.getString("$.firstName")); // result: "John"
System.out.println(config.getLong("$.contactDetails[?(@.type=='mobile')].number")); // result: 123456789
````

<table>
<tr><td>
🔝 [[Back to top|Examples]]
</td></tr>
</table>




***




# Load TOML document as JsonNode

This example demonstrates loading a TOML document into Jackson's `JsonNode` for queries using JSONPath.

![Static Badge](https://img.shields.io/badge/Required_module-confectory--datamapper--jackson2--toml-darkslategray?logo=toml)
![Static Badge](https://img.shields.io/badge/Required_version-1.1.0%2B-darkslategray?logo=toml)
![Static Badge](https://img.shields.io/badge/Complexity-medium-yellow)

```mermaid
flowchart LR
  subgraph Configuration
    direction LR
    object["☕ JsonNode"]
  end
  u@{ shape: text, label: ["👤\nUser"]} -- 1️⃣ build --> Configuration
  object -- 2️⃣ load as JSON --> file@{ shape: doc, label: "📄 application.toml"}
  u -- 3️⃣ get...(jsonpath) --> Configuration
```

> Suppose you have the following TOML document (application.toml):
>
> ````toml
> [database]
> server = "192.168.1.1"
> ports = [ 8001, 8001, 8002 ]
> connection_max = 5000
> 
> [servers]
>   [servers.alpha]
>   ip = "10.0.0.1"
>   dc = "eqdc10"
> 
>   [servers.beta]
>   ip = "10.0.0.2"
>   dc = "eqdc10"
> ````

1. Using the `ConfigurationBuilder` class, create a new `Configuration` of `JsonNode`, combined with the `JacksonTOMLToJsonNodeMapper`:

````java
import com.fasterxml.jackson.databind.JsonNode;
import net.obvj.confectory.*;
...
Configuration<JsonNode> config = new ConfigurationBuilder<JsonNode>()
        .source("classpath://application.toml") // dynamic source
        .mapper(new JacksonTOMLToJsonNodeMapper())
        .build();
````

2. If you want to check the parse result, you can print the generated JSONObject:

````java
JsonNode json = config.getBean();
System.out.println(json.toPrettyString());
````

> [!NOTE]
> The JSON generated by this configuration will be as follows:
>
> ````json
> {
>   "database" : {
>     "server" : "192.168.1.1",
>     "ports" : [ 8001, 8001, 8002 ],
>     "connection_max" : 5000
>   },
>   "servers" : {
>     "alpha" : {
>       "ip" : "10.0.0.1",
>       "dc" : "eqdc10"
>     },
>     "beta" : {
>       "ip" : "10.0.0.2",
>       "dc" : "eqdc10"
>     }
>   }
> }
> ````

3. Use the *getters* available in the `Configuration` class to access document data using JSONPath expressions:

````java
System.out.println(config.getString("$.servers.alpha.ip"));   // result: "10.0.0.1"
System.out.println(config.getInteger("$.database.ports[0]")); // result: 8001
````

<table>
<tr><td>
🔝 [[Back to top|Examples]]
</td></tr>
</table>




***




# Merge two YAML files

This example demonstrates how to merge two YAML configuration sources (into a single JSON document in memory).

![Static Badge](https://img.shields.io/badge/Required_module-confectory--datamapper--snakeyaml-darkslategray?logo=yaml)
![Static Badge](https://img.shields.io/badge/Required_version-2.2.0%2B-darkslategray?logo=yaml)
![Static Badge](https://img.shields.io/badge/Complexity-high-red)

```mermaid
flowchart LR
  subgraph merged
    direction LR
    JSONObject["☕ JSONObject"]
  end
  subgraph config1
    direction LR
    JSONObject1["☕ JSONObject 1"]
  end
  subgraph config2
    direction LR
    JSONObject2["☕ JSONObject 2"]
  end
  JSONObject1-- load as JSON --> file1@{ shape: doc, label: "📄 config1.yaml"}
  JSONObject2 -- load as JSON --> file2@{ shape: doc, label: "📄 config2.yaml"}
  u@{ shape: text, label: ["👤\nUser"]} --> merged
  JSONObject -- generated by --> config1
  JSONObject -- generated by --> config2
```

> Suppose you have the following files:
>
>  - **config1.yaml** (to have higher precedence)
>
>    ````yaml
>    agents:
>    - class: Agent1
>      interval: 1 minute
>    - class: Agent2
>      interval: 2 minutes
>    ````
>
>  - **config2.yaml** (to have lower precedence)
>
>    ````yaml
>    agents:
>    - class: Agent2
>      interval: 2 hours
>    - class: Agent3
>      interval: 3 minutes
>    ````



1. Using the `ConfigurationBuilder` class, create a new `Configuration` for `config1.yaml`:

````java
Configuration<JSONObject> config1 = Configuration.<JSONObject>builder()
        .source("classpath://config1.yaml")
        .mapper(new YAMLToJSONObjectMapper())
        .precedence(9)
        .build();
````

2. Now build another `Configuration` for the second file with a lower precedence number:

````java
Configuration<JSONObject> config2 = Configuration.<JSONObject>builder()
        .source("classpath://config2.yaml")
        .mapper(new YAMLToJSONObjectMapper())
        .precedence(1)
        .build();
````

3. Merge both `Configuration` objects, defining a distinct key `class` to identify each object in the `agents` list:

````java
Configuration<JSONObject> merged = config1.merge(config2,
                JsonMergeOption.onPath("$.agents").findObjectsIdentifiedBy("class")
                       .thenPickTheHighestPrecedenceOne());
````

> [!TIP]
> The `merge` method accepts an arbitrary number of options.

> [!NOTE]
> The JSON generated by the merge operation will be as follows:
>
> ````json
> {
>   "agents": [
>     {
>       "class": "Agent1",
>       "interval": "1 minute"
>     },
>     {
>       "class": "Agent2",
>       "interval": "2 minutes"
>     },
>     {
>       "class": "Agent3",
>       "interval": "3 minutes"
>     }
>   ]
> }
> ````


4. Use the *getters* to access document data using JSONPath expressions:

````java
config.getString("$.agents[?(@.class=='Agent1')].interval"); // "1 minute"  (config1.yaml, precedence 9)
config.getString("$.agents[?(@.class=='Agent2')].interval"); // "2 minutes" (config1.yaml, precedence 9)
config.getString("$.agents[?(@.class=='Agent3')].interval"); // "3 minutes" (config2.yaml, precedence 1)
````

<table>
<tr><td>
🔝 [[Back to top|Examples]]
</td></tr>
</table>




***
