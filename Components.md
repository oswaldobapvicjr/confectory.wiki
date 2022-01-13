## Configuration

A Configuration is basically the combination of a **Source** and a **Mapper** to load data from different media and formats. In addition to this combination, there is a set of auxiliary attributes that may modify the behavior or qualify the output of this loading:

<table>
<thead>
  <tr>
    <th>Attribute</th>
    <th>Data type</th>
    <th>Description</th>
    <th>Mandatory</th>
    <th>Default value</th>
   </tr>
</thead>
<tbody>
  <tr>
    <td>source</td>
    <td>[[Source|Components#Source]]</td>
    <td>The source associated with this configuration (see [[Sources|Components#Source]])</td>
    <td>Yes</td>
    <td>N/A</td>
   </tr>
  <tr>
    <td>mapper</td>
    <td>[[Mapper|Components#Mapper]]</td>
    <td>The mapper associated with this configuration (see [[Sources|Components#Mapper]])</td>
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
    <td>A flag determining that this configuration source is optional, o no exception will be raised if the
        source can not be found</td>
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

This section enumerates Confetory sources by module.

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

This section enumerates Confectory mappers by module.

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