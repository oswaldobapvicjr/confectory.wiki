## 2.3.0 <sup>(2022-09)</sup> [![Maven Central](https://img.shields.io/maven-central/v/net.obvj/confectory?color=blue&versionPrefix=2.3.0)](https://search.maven.org/search?q=g:net.obvj%20AND%20a:confectory-*%20AND%20v:2.3.0)

#### New features/enhancements

- `[#89]` **[confectory-core]** Add new JsonMergeOption class
- `[#90]` **[confectory-core]** Support multiple distinct keys for JSON merger
- `[#91]` **[confectory-core]** Improve logging of JSON merger
- `[#92]` **[confectory-core]** Migrate JSON merger to project `net.obvj:jsonmerge`
- `[#96]` **[confectory-core]** Ugrade `net.obvj:jsonmerge` from 1.0.0 to 1.1.0

#### Security fixes

- `[#84]` **[confectory-core]** Avoid StringSource data output via `toString()`
- `[#93]` **[confectory-datamapper-gson]** Upgrade `com.google.code.gson:gson` from 2.9.0 to 2.9.1
- `[#94]` **[confectory-datamapper-snakeyaml]** Upgrade `org.yaml:snakeyaml` from 1.30 to 1.31
- `[#95]` **[confectory-datamapper-jackson2-\*]** Upgrade to Jackson 2.13.4

***

## 2.2.0 <sup>(2022-07)</sup> [![Maven Central](https://img.shields.io/maven-central/v/net.obvj/confectory?color=blue&versionPrefix=2.2.0)](https://search.maven.org/search?q=g:net.obvj%20AND%20a:confectory-*%20AND%20v:2.2.0)

#### New features/enhancements

- `[#80]` **[confectory-core]** Make JSON ConfigurationMerger generic for additional providers
- `[#81]` **[confectory-datamapper-gson]** New JSON ConfigurationMerger bridge for the Gson provider
- `[#82]` **[confectory-datamapper-json-org]** New JSON ConfigurationMerger bridge for the json.org provider
- `[#83]` **[confectory-datamapper-jackson2-\*]** New JSON ConfigurationMerger bridge for the Jackson provider
- `[#86]` **[confectory-core]** New method `Configuration.merge(other)`

#### Security fixes

- `[#79]` **[confectory-datamapper-jackson2-\*]** Upgrade to Jackson 2.13.3
- `[#88]` **[confectory-core]** Upgrade to Performetrics 2.3.0

***

## 2.1.0 <sup>(2022-04)</sup> [![Maven Central](https://img.shields.io/maven-central/v/net.obvj/confectory?color=blue&versionPrefix=2.1.0)](https://search.maven.org/search?q=g:net.obvj%20AND%20a:confectory-*%20AND%20v:2.1.0)

#### New features/enhancements

- `[#19]` **[confectory-core]** New PropertiesConfigurationMerger
- `[#20]` **[confectory-core]** New JSONObjectConfigurationMerger

#### Security fixes

- `[#76]` **[confectory-core]** Upgrade `org.slf4j:slf4j-api` from 1.7.35 to 1.7.36
- `[#78]` **[confectory-datamapper-jackson2-\*]** Upgrade to Jackson 2.13.2.2

***

## 2.0.0 <sup>(2022-03)</sup> [![Maven Central](https://img.shields.io/maven-central/v/net.obvj/confectory?color=blue&versionPrefix=2.0.0)](https://search.maven.org/search?q=g:net.obvj%20AND%20a:confectory-*%20AND%20v:2.0.0)

#### New features/enhancements

- `[#68]` **[confectory-core]** New INI-to-JSONObject Mapper
- `[#69]` **[confectory-core]** New INI-to-object Mapper
- `[#70]` **[confectory-datamapper-gson]** Upgrade `com.google.code.gson:gson` from 2.8.9 to 2.9.0
- `[#71]` **[confectory-core]** Secure thread-safety for the INI mappers
- `[#72]` **[confectory-core]** Upgrade `org.slf4j:slf4j-api` dependency from 1.7.33 to 1.7.35
- `[#73]` **[confectory-core]** Upgrade `com.jayway.jsonpath:json-path` from 2.6.0 to 2.7.0
- `[#74]` **[confectory-core]** New json-smart JSONObject mapper

***

## 1.2.0 <sup>(2022-02)</sup> [![Maven Central](https://img.shields.io/maven-central/v/net.obvj/confectory?color=blue&versionPrefix=1.2.0)](https://search.maven.org/search?q=g:net.obvj%20AND%20a:confectory-*%20AND%20v:1.2.0)

#### New features/enhancements

- `[#65]` **[confectory-core]** New PropertiesToObjectMapper
- `[#66]` **[confectory-core]** Add new method to get raw JSONPath results
- `[#67]` Module relocation from **datamapper-lite** to **datamapper-json-org**

***

## 1.1.0 <sup>(2022-01)</sup> [![Maven Central](https://img.shields.io/maven-central/v/net.obvj/confectory?color=blue&versionPrefix=1.1.0)](https://search.maven.org/search?q=g:net.obvj%20AND%20a:confectory-*%20AND%20v:1.1.0)

#### New features/enhancements

- `[#62]` New module **confectory-datamapper-snakeyaml** created
- `[#64]` New module **confectory-datamapper-jackson2-toml** created

***

## 1.0.1 <sup>(2022-01)</sup> [![Maven Central](https://img.shields.io/maven-central/v/net.obvj/confectory?color=blue&versionPrefix=1.0.1)](https://search.maven.org/search?q=g:net.obvj%20AND%20a:confectory-*%20AND%20v:1.0.1)

#### Security fixes

- `[#59]` **[confectory-datamapper-jackson2\*]** Upgrade to Jackson 2.13.1 to fix a DoS vulnerability issue

***

## 1.0.0 <sup>(2021-12)</sup> [![Maven Central](https://img.shields.io/maven-central/v/net.obvj/confectory?color=blue&versionPrefix=1.0.0)](https://search.maven.org/search?q=g:net.obvj%20AND%20a:confectory-*%20AND%20v:1.0.0)

#### New features/enhancements

- `[#51]` **[confectory-core]** ConfigurationContainer API improvements
- `[#54]` **[confectory-core]** Type-safe Configuration Container introduced
- `[#57]` **[confectory-core]** Adding omitted exception details from optional configuration loading

#### Bug fixes

- `[#52]` **[confectory-core]** Lower-precedence values returned by the ConfigurationContainer

***

## 0.4.0 <sup>(2021-11)</sup> [![Maven Central](https://img.shields.io/maven-central/v/net.obvj/confectory?color=blue&versionPrefix=0.4.0)](https://search.maven.org/search?q=g:net.obvj%20AND%20a:confectory-*%20AND%20v:0.4.0)

#### New features/enhancements

- `[#17]` Introducing the **confectory-datamapper-gson** module
- `[#18]` **[confectory-core]** New URL Source
- `[#47]` **[confectory-core]** Strict Configuration data retrieval
- `[#48]` **[confectory-core]** Lazy Configuration loading

***

## 0.3.1 <sup>(2021-10)</sup> [![Maven Central](https://img.shields.io/maven-central/v/net.obvj/confectory?color=blue&versionPrefix=0.3.1)](https://search.maven.org/search?q=g:net.obvj%20AND%20a:confectory-*%20AND%20v:0.3.1)

#### Bug fixes

- `[#43]` **[confectory-datamapper-jackson2\*]** JSONPath not supported by Jackson's XML-to-JsonNode mapper

***

## 0.3.0 <sup>(2021-10)</sup> [![Maven Central](https://img.shields.io/maven-central/v/net.obvj/confectory?color=blue&versionPrefix=0.3.0)](https://search.maven.org/search?q=g:net.obvj%20AND%20a:confectory-*%20AND%20v:0.3.0)

#### New features/enhancements

- `[#14]` Introducing the **confectory-datamapper-jackson2-json** module
- `[#15]` Introducing the **confectory-datamapper-jackson2-xml** module
- `[#16]` Introducing the **confectory-datamapper-jackson2-yaml** module
- `[#38]` **[confectory-datamapper-jackson2\*]** Jackson mappers to produce user-defined beans
- `[#40]` **[confectory-core]** DynamicSource must differentiate a mapping error from a file-not-found issue

***

## 0.2.0 <sup>(2021-09)</sup> [![Maven Central](https://img.shields.io/maven-central/v/net.obvj/confectory?color=blue&versionPrefix=0.2.0)](https://search.maven.org/search?q=g:net.obvj%20AND%20a:confectory-*%20AND%20v:0.2.0)

#### New features/enhancements

- `[#12]` Introducing the **confectory-datamapper-lite** module
- `[#13]` **[confectory-datamapper-lite]** Retrieving JSON configuration data using JSONPath
- `[#31]` **[confectory-core]** DataFetchStrategy enhancement

***

## 0.1.0 <sup>(2021-08)</sup> [![Maven Central](https://img.shields.io/maven-central/v/net.obvj/confectory?color=blue&versionPrefix=0.1.0)](https://search.maven.org/search?q=g:net.obvj%20AND%20a:confectory-*%20AND%20v:0.1.0)

#### New features/enhancements

- `[#02]` **[confectory-core]** Introducing the ConfigurationBuilder with support to Properties files
- `[#04]` **[confectory-core]** Supporting optional configuration/properties
- `[#05]` **[confectory-core]** CI implementation setup with GitHub Actions
- `[#06]` **[confectory-core]** Introducing the ConfigurationContainer
- `[#07]` **[confectory-core]** Introducing the Confectory façade and the default/static container
- `[#08]` **[confectory-core]** Measuring loading times for file sources
- `[#24]` **[confectory-core]** New ConfigurationContainer data-fetch strategies
- `[#25]` **[confectory-core]** Introducing the new DynamicSource
