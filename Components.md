## Sources

This section enumerates Confetory sources by module:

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
    <td>Determine the actual Source by checking the string prefix</td>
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


## Mappers

This section enumerates Confectory mappers by module:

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
    <td>org.json.JSONObject</td>
  </tr>
  <tr>
    <td>XMLToJSONObjectMapper</td>
    <td>org.json.JSONObject</td>
  </tr>
  <tr>
    <td>PropertiesToJSONObjectMapper</td>
    <td>org.json.JSONObject</td>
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