## Configuration

A Configuration is an object that basically consists of the combination of a data **Source** and a **Mapper** with the purpose of loading data from different media (e.g.: file, URL) and formats (e.g.: JSON, XML, YAML), and a set of auxiliary attributes that may modify its behavior or qualify its output.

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
    <td>source</td>
    <td>[[Source|Components#Source]]</td>
    <td>The source associated with this configuration (see [[Source|Components#Source]])</td>
    <td>Yes</td>
    <td>N/A</td>
   </tr>
  <tr>
    <td>mapper</td>
    <td>[[Mapper|Components#Mapper]]</td>
    <td>The mapper associated with this configuration (see [[Mapper|Components#Mapper]])</td>
    <td>Yes</td>
    <td>N/A</td>
   </tr>
  <tr>
    <td>namespace</td>
    <td>String</td>
    <td>The namespace to be assigned to this configuration for identification in a container</td>
    <td>No</td>
    <td>{empty}</td>
   </tr>
  <tr>
    <td>precedence</td>
    <td>int</td>
    <td>The level of importance of this configuration compared to other ones in the same namespace</td>
    <td>No</td>
    <td>0</td>
   </tr>
  <tr>
    <td>optional</td>
    <td>boolean</td>
    <td>Marks this configuration as optional, so no exception will be raised if the source can not be found</td>
    <td>No</td>
    <td>false</td>
   </tr>
   <tr>
    <td>lazy</td>
    <td>boolean</td>
    <td>A flag determining that the source shall not be loaded until the data is actually needed</td>
    <td>No</td>
    <td>false</td>
   </tr>
</tbody>
<table>



## Source

A Source is an object that basically defines the media of a configuration (e.g.: file, URL) and contains built-in logic for data access.

There are different implementations available for dedicated purposes, as enumerated in the following table:

<table>
<thead>
  <tr>
    <th>Module</th>
    <th>Source</th>
    <th>Purpose</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="5">confectory-core</td>
    <td>ClasspathFileSource</td>
    <td>Load a file resource from the Java classpath</td>
  </tr>
  <tr>
    <td>DynamicSource</td>
    <td>Determine the actual source dynamically by checking the string prefix</td>
  </tr>
  <tr>
    <td>FileSource</td>
    <td>Load a file from the file system</td>
  </tr>
  <tr>
    <td>StringSource</td>
    <td>Load contens of a string</td>
  </tr>
  <tr>
    <td>URLSource</td>
    <td>Load contents from a URL (local file or Web resource)</td>
  </tr>
</tbody>
</table>


## Mapper

A Mapper is an object that carries the business logic for parsing the input stream open by the Source and producing the final object, which can be typically an "object container" (such as HashMap or JSON object, for example), or even POJOs (user-defined beans), depending on the selected object.

There are several mappers available for different purposes, as enumerated in the following table:

<table>
<thead>
  <tr>
    <th>Module</th>
    <th>Mapper</th>
    <th>Output type</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="2">confectory-core</td>
    <td>PropertiesMapper</td>
    <td>java.util.Properties</td>
  </tr>
  <tr>
    <td>StringMapper</td>
    <td>java.util.String</td>
  </tr>
  <tr>
    <td rowspan="3">confectory-datamapper-lite</td>
    <td>JSONObjectMapper</td>
    <td rowspan="3">org.json.JSONObject</td>
  </tr>
  <tr>
    <td>XMLToJSONObjectMapper</td>
  </tr>
  <tr>
    <td>PropertiesToJSONObjectMapper</td>
  </tr>
  <tr>
    <td rowspan="2">confectory-datamapper-gson</td>
    <td>GsonJsonObjectMapper</td>
    <td>com.google.gson.JsonObject</td>
  </tr>
  <tr>
    <td>GsonJsonToObjectMapper&lt;T&gt;</td>
    <td> T (user-defined)</td>
  </tr>
  <tr>
    <td rowspan="2">confectory-datamapper-jackson2-json</td>
    <td>JacksonJsonNodeMapper</td>
    <td>com.fasterxml.jackson.databind.JsonNode</td>
  </tr>
  <tr>
    <td>JacksonJsonToObjectMapper&lt;T&gt;</td>
    <td>T (user-defined)</td>
  </tr>
  <tr>
    <td rowspan="2">confectory-datamapper-jackson2-toml</td>
    <td>JacksonTOMLToJsonNodeMapper</td>
    <td>com.fasterxml.jackson.databind.JsonNode</td>
  </tr>
  <tr>
    <td>JacksonTOMLToObjectMapper&lt;T&gt;</td>
    <td>T (user-defined)</td>
  </tr>
  <tr>
    <td rowspan="2">confectory-datamapper-jackson2-xml</td>
    <td>JacksonXMLToJsonNodeMapper</td>
    <td>com.fasterxml.jackson.databind.JsonNode</td>
  </tr>
  <tr>
    <td>JacksonXMLToObjectMapper&lt;T&gt;</td>
    <td>T (user-defined)</td>
  </tr>
  <tr>
    <td rowspan="2">confectory-datamapper-jackson2-yaml</td>
    <td>JacksonYAMLToJsonNodeMapper</td>
    <td>com.fasterxml.jackson.databind.JsonNode</td>
  </tr>
  <tr>
    <td>JacksonYAMLToObjectMapper&lt;T&gt;</td>
    <td>T (user-defined)</td>
  </tr>
  <tr>
    <td rowspan="2">confectory-datamapper-snakeyaml</td>
    <td>YAMLToJSONObjectMapper</td>
    <td>net.minidev.json.JSONObject</td>
  </tr>
  <tr>
    <td>YAMLToObjectMapper&lt;T&gt;</td>
    <td>T (user-defined)</td>
  </tr>
</tbody>
</table>