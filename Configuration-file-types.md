There is a great variety of file types to store application configuration data, each one with particular features, advantages, and disadvantages.

Some applications use **binary formats**, typically for speed and size optimization, or simply for the purpose of data obfuscation.

**Text-based formats**, on the other hand, may provide more usability and interoperability, with the most popular file types being **.properties**, **.ini**, **.xml**, **.json**, **.yaml/.yml**, and **.toml**.

## Properties

This is the simplest and most popular type used by Java applications as the JVM provides out-of-the-box support for this file format.

Each line represents a single property that consists of a pair of strings, in the formats `key=value`, `key:value`, or `key value`. Keys cannot contain middle spaces. Single-quotes and double-quotes are considered part of the string. Leading spaces are insignificant but trailing spaces in the value part are not trimmed. Lines starting with either the `#` or `!` sign are interpreted as comment lines.

````properties
# Comment line
database.host=10.110.1.12
database.port=1910
````

## INI

Although not standardized, the INI format is similar to Properties, with an additional feature that the key/value pairs can be organized into sections, still keeping the format simple and human-readable. It also supports comment lines (starting with either the `#` or `!` sign) and middle spaces in the key part.

````ini
# Comment line
[database]
server=10.110.1.12
port=1910

[web]
server=10.110.1.24
port=8080
````

## XML

A structured and standardized language, designed for simplicity, generality, and interoperability across the World Wide Web. Among other features, it supports schemas for data interpretation and validation, custom type creation, and namespaces to avoid element collisions. The contents of an XML document are organized hierarchically through elements and attributes, and the language supports comments as well.

The format is still widely used but already considered too complex and verbose, increasing storage capacity and bandwidth needs, compared to other formats.

````xml
<!-- Comment line -->
<application>
  <layers>
    <layer name="database">
      <server>10.110.1.12</server>
      <port>1910</port>
    </layer>
    <layer name="web">
      <server>10.110.1.24</server>
      <port>8080</port>
    </layer>
  </layers>
</application>
````

## JSON

## YAML

## TOML

