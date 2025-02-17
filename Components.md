## Configuration

A Configuration is an object that consists of the combination of a data **Source** and a **Mapper** to load data from different media (e.g.: file, URL) and formats (e.g.: JSON, XML, YAML), and a set of auxiliary attributes that may modify its behavior or qualify its output.

<table>
<thead>
  <tr>
    <th>Attribute</th>
    <th>Type</th>
    <th>Description</th>
    <th>Mandatory</th>
    <th>Default</th>
   </tr>
</thead>
<tbody>
  <tr>
    <td><b>source</b></td>
    <td>[[Source|Components#Source]]</td>
    <td>The source associated with this configuration</td>
    <td>Yes</td>
    <td>N/A</td>
   </tr>
  <tr>
    <td><b>mapper</b></td>
    <td>[[Mapper|Components#Mapper]]</td>
    <td>The mapper associated with this configuration</td>
    <td>Yes</td>
    <td>DynamicMapper<sup>1</sup></td>
   </tr>
  <tr>
    <td><b>namespace</b></td>
    <td>String</td>
    <td>The namespace to be assigned to this configuration for identification in a container</td>
    <td>No</td>
    <td>{empty}</td>
   </tr>
  <tr>
    <td><b>precedence</b></td>
    <td>int</td>
    <td>The level of importance of this configuration compared to other ones in the same namespace</td>
    <td>No</td>
    <td>0</td>
   </tr>
  <tr>
    <td><b>optional</b></td>
    <td>boolean</td>
    <td>Marks this configuration as optional, so no exception will be raised if the source can not be found</td>
    <td>No</td>
    <td>false</td>
   </tr>
   <tr>
    <td><b>lazy</b></td>
    <td>boolean</td>
    <td>A flag determining that the source shall not be loaded until the data is needed</td>
    <td>No</td>
    <td>false</td>
   </tr>
</tbody>
<table>

---

## Source

A Source is an object that basically defines the input (e.g.: file, URL) and contains built-in logic for data access.

There are different implementations available for dedicated purposes, as enumerated in the following table:

<table>
<thead>
  <tr>
    <th>Source</th>
    <th>Purpose</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td><b>ClasspathFileSource</b></td>
    <td>Load a file resource from the Java classpath</td>
  </tr>
  <tr>
    <td><b>DynamicSource</b></td>
    <td>Determine the actual source dynamically by checking the string prefix</td>
  </tr>
  <tr>
    <td><b>FileSource</b></td>
    <td>Load a file from the file system</td>
  </tr>
  <tr>
    <td><b>StringSource</b></td>
    <td>Load contents of a string</td>
  </tr>
  <tr>
    <td><b>URLSource</b></td>
    <td>Load contents from a URL (local file or Web resource)</td>
  </tr>
</tbody>
</table>

---

## Mapper

A Mapper is an object that carries the business logic for parsing the input stream open by the Source and producing the final object, which can typically be an "object container" (such as HashMap or JSON object, for example), or even POJOs (user-defined beans), depending on the selected object.

There are several mappers available for different purposes, as enumerated in the following table:

<table>
<thead>
  <tr>
    <th>Module</th>
    <th>Mapper</th>
    <th>Input format</th>
    <th>Output type</th>
    <th>Query language</th>
  </tr>
</thead>
<body>
  <tr>
    <td rowspan="8"><b>confectory-core</b></td>
    <td><b>DynamicMapper</b><sup>1</sup></td>
    <td>
        <img src="https://img.shields.io/static/v1?label=&message=INI&color=brightgreen&logo=googledocs&logoColor=ffffff" alt="ini"><br>
        <img src="https://img.shields.io/static/v1?label=&message=JSON&color=navy&logo=json" alt="json"><br>
        <img src="https://img.shields.io/static/v1?label=&message=Properties&color=yellow&logo=openjdk" alt="properties"><br>
        <img src="https://img.shields.io/static/v1?label=&message=TXT&color=lightgray&logo=googledocs&logoColor=ffffff" alt="txt"><br>
        <img src="https://img.shields.io/static/v1?label=&message=XML&color=red&logo=xml" alt="XML">
    </td>
    <td><i>Dynamic</i></td>
    <td><i>Dynamic</i></td>
  </tr>
  <tr>
    <td><b>DocumentMapper</b><sup>2</sup></td>
    <td><img src="https://img.shields.io/static/v1?label=&message=XML&color=red&logo=xml" alt="xml"></td>
    <td><sub><sup>org.w3c.dom.</sub></sup>Document</td>
    <td>XPath</td>
  </tr>
  <tr>
    <td><b>INIToJSONObjectMapper</b></td>
    <td><img src="https://img.shields.io/static/v1?label=&message=INI&color=brightgreen&logo=googledocs&logoColor=ffffff" alt="ini"></td>
    <td><sub><sup>net.minidev.json.</sub></sup>JSONObject</td>
    <td>JsonPath</td>
  </tr>
  <tr>
    <td><b>INIToObjectMapper&lt;T&gt;</b></td>
    <td><img src="https://img.shields.io/static/v1?label=&message=INI&color=brightgreen&logo=googledocs&logoColor=ffffff" alt="ini"></td>
    <td>T (user-defined)</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td><b>JSONObjectMapper</b></td>
    <td><img src="https://img.shields.io/static/v1?label=&message=JSON&color=navy&logo=json" alt="json"></td>
    <td><sub><sup>net.minidev.json.</sub></sup>JSONObject</td>
    <td>JsonPath</td>
  </tr>
  <tr>
    <td><b>PropertiesMapper</b></td>
    <td><img src="https://img.shields.io/static/v1?label=&message=Properties&color=yellow&logo=openjdk" alt="properties"></td>
    <td><sub><sup>java.util.</sub></sup>Properties</td>
    <td>key/value</td>
  </tr>
  <tr>
    <td><b>PropertiesToObjectMapper&lt;T&gt;</b></td>
    <td><img src="https://img.shields.io/static/v1?label=&message=Properties&color=yellow&logo=openjdk" alt="properties"></td>
    <td>T (user-defined)</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td><b>StringMapper</b></td>
    <td><img src="https://img.shields.io/static/v1?label=&message=TXT&color=lightgray&logo=googledocs&logoColor=ffffff" alt="txt"></td>
    <td><sub><sup>java.util.</sub></sup>String</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td rowspan="3"><b>confectory-datamapper-json-org</b></td>
    <td><b>JsonOrgJSONObjectMapper</b></td>
    <td><img src="https://img.shields.io/static/v1?label=&message=JSON&color=navy&logo=json" alt="json"></td>
    <td rowspan="3"><sub><sup>org.json.</sub></sup>JSONObject</td>
    <td rowspan="3">JsonPath</td>
  </tr>
  <tr>
    <td><b>JsonOrgPropertiesToJSONObjectMapper</b></td>
    <td><img src="https://img.shields.io/static/v1?label=&message=Properties&color=yellow&logo=openjdk" alt="properties"></td>
  </tr>
  <tr>
    <td><b>JsonOrgXMLToJSONObjectMapper</b></td>
    <td><img src="https://img.shields.io/static/v1?label=&message=XML&color=red&logo=xml" alt="xml"></td>
  </tr>
  <tr>
    <td rowspan="2"><b>confectory-datamapper-gson</b></td>
    <td><b>GsonJsonObjectMapper</b></td>
    <td><img src="https://img.shields.io/static/v1?label=&message=JSON&color=navy&logo=json" alt="json"></td>
    <td><sub><sup>com.google.gson.</sub></sup>JsonObject</td>
    <td>JsonPath</td>
  </tr>
  <tr>
    <td><b>GsonJsonToObjectMapper&lt;T&gt;</b></td>
    <td><img src="https://img.shields.io/static/v1?label=&message=JSON&color=navy&logo=json" alt="json"></td>
    <td>T (user-defined)</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td rowspan="2"><b>confectory-datamapper-jackson2-json</b></td>
    <td><b>JacksonJsonNodeMapper</b></td>
    <td><img src="https://img.shields.io/static/v1?label=&message=JSON&color=navy&logo=json" alt="json"></td>
    <td><sub><sup>com.fasterxml.jackson.databind.</sub></sup>JsonNode</td>
    <td>JsonPath</td>
  </tr>
  <tr>
    <td><b>JacksonJsonToObjectMapper&lt;T&gt;</b></td>
    <td><img src="https://img.shields.io/static/v1?label=&message=JSON&color=navy&logo=json" alt="json"></td>
    <td>T (user-defined)</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td rowspan="2"><b>confectory-datamapper-jackson2-toml</b></td>
    <td><b>JacksonTOMLToJsonNodeMapper</b></td>
    <td><img src="https://img.shields.io/static/v1?label=&message=TOML&color=teal&logo=toml" alt="toml"></td>
    <td><sub><sup>com.fasterxml.jackson.databind.</sub></sup>JsonNode</td>
    <td>JsonPath</td>
  </tr>
  <tr>
    <td><b>JacksonTOMLToObjectMapper&lt;T&gt;</b></td>
    <td><img src="https://img.shields.io/static/v1?label=&message=TOML&color=teal&logo=toml" alt="toml"></td>
    <td>T (user-defined)</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td rowspan="2"><b>confectory-datamapper-jackson2-xml</b></td>
    <td><b>JacksonXMLToJsonNodeMapper</b></td>
    <td><img src="https://img.shields.io/static/v1?label=&message=XML&color=red&logo=xml" alt="xml"></td>
    <td><sub><sup>com.fasterxml.jackson.databind.</sub></sup>JsonNode</td>
    <td>JsonPath</td>
  </tr>
  <tr>
    <td><b>JacksonXMLToObjectMapper&lt;T&gt;</b></td>
    <td><img src="https://img.shields.io/static/v1?label=&message=XML&color=red&logo=xml" alt="xml"></td>
    <td>T (user-defined)</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td rowspan="2"><b>confectory-datamapper-jackson2-yaml</b></td>
    <td><b>JacksonYAMLToJsonNodeMapper</b></td>
    <td><img src="https://img.shields.io/static/v1?label=&message=YAML&color=blue&logo=yaml" alt="yaml"></td>
    <td><sub><sup>com.fasterxml.jackson.databind.</sub></sup>JsonNode</td>
    <td>JsonPath</td>
  </tr>
  <tr>
    <td><b>JacksonYAMLToObjectMapper&lt;T&gt;</b></td>
    <td><img src="https://img.shields.io/static/v1?label=&message=YAML&color=blue&logo=yaml" alt="yaml"></td>
    <td>T (user-defined)</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td><b>confectory-datamapper-saxon12</b></td>
    <td><b>SaxonXdmNodeMapper<sup>1</sup></b></td>
    <td><img src="https://img.shields.io/static/v1?label=&message=XML&color=red&logo=xml" alt="xml"></td>
    <td><sub><sup>net.sf.saxon.s9api.</sub></sup>XdmNode</td>
    <td>XPath</td>
  </tr>
  <tr>
    <td rowspan="2"><b>confectory-datamapper-snakeyaml</b></td>
    <td><b>YAMLToJSONObjectMapper</b></td>
    <td><img src="https://img.shields.io/static/v1?label=&message=YAML&color=blue&logo=yaml" alt="yaml"></td>
    <td><sub><sup>net.minidev.json.</sub></sup>JSONObject</td>
    <td>JsonPath</td>
  </tr>
  <tr>
    <td><b>YAMLToObjectMapper&lt;T&gt;</b></td>
    <td><img src="https://img.shields.io/static/v1?label=&message=YAML&color=blue&logo=yaml" alt="yaml"></td>
    <td>T (user-defined)</td>
    <td>N/A</td>
  </tr>
</tbody>
</table>

______________________________

<sup>1</sup> Since 2.6.0<br>
<sup>2</sup> Since 2.4.0