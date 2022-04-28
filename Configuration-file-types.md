There is a great variety of file types to store application configuration data, each one with particular features, advantages, and disadvantages.

Some applications use **binary formats**, typically for speed and size optimization, or simply for the purpose of data obfuscation.

**Text-based formats**, on the other hand, may provide more usability and interoperability/portability, with the most popular file types being **.properties**, **.ini**, **.xml**, **.json**, **.yaml/.yml**, and **.toml**.

## Properties

This is the simplest and most popular type used by Java applications as the JVM provides out-of-the-box support for this file format.

Each line stores a single property that consists of a pair of strings, in the formats `key=value`, `key:value`, or `key value`. Keys cannot contain middle spaces. Single-quotes and double-quotes are considered part of the string. Leading spaces are insignificant but trailing spaces in the value part are not trimmed. Lines starting with either the `#` or `!` sign are interpreted as comment lines.

## INI

## XML

## JSON

## YAML

## TOML



