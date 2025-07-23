The `syn-sniff` API is designed as a **compile-only** dependency. It is provided at runtime when the plugin is installed on the server. The API works both for Paper and Velocity plugins.

## Step 1: Add as a Dependency

The plugin is published on Maven Central:

[![Maven Central Version](https://img.shields.io/maven-central/v/io.github.duckulus/syn-sniff?link=https%3A%2F%2Fcentral.sonatype.com%2Fartifact%2Fio.github.duckulus%2Fsyn-sniff%2Foverview)](https://central.sonatype.com/artifact/io.github.duckulus/syn-sniff)

Artifact: [`io.github.duckulus:syn-sniff`](https://central.sonatype.com/artifact/io.github.duckulus/syn-sniff/overview)



### Maven

```xml
<dependency>
  <groupId>io.github.duckulus</groupId>
  <artifactId>syn-sniff</artifactId>
  <version>REPLACE_WITH_LATEST</version>
  <scope>provided</scope>
</dependency>
```

### Gradle (Kotlin)

```kts
dependencies {
  compileOnly("io.github.duckulus:syn-sniff:REPLACE_WITH_LATEST")
}
```

## Step 2: Declare plugin Dependency

### Paper

Make sure to declare the dependency in `plugin.yml`
```yml
depend: [ SynSniff ]
```

### Velocity

Add the Dependency to your plugin description
```java
@Plugin(id="foo", dependencies = {
        @Dependency(id = "syn-sniff")
})
public class FooPlugin { }
```