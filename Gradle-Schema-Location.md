Kobby uses GraphQL schema to generate Kotlin DSL client. By default, Kobby looks for all files with extension `graphqls`
in project `src/main/resources` directory and all its subdirectories. You can change this behaviour by means of `schema`
section in `kobby` plugin extension.

## Explicitly specification of schema files location

You can specify schema files location explicitly by means of `files` property:

```kotlin
kobby {
    schema {
        files = files(
            "src/main/resources/my/package/name/query.graphqls",
            "src/main/resources/my/package/name/mutation.graphqls",
            "src/main/resources/my/package/name/subscription.graphqls"
        )
    }
}
```

The `files` property is of
type [FileCollection](https://docs.gradle.org/current/javadoc/org/gradle/api/file/FileCollection.html), so you can use
the rich [Gradle File API](https://docs.gradle.org/current/userguide/working_with_files.html) to configure it.

## Schema files search configuration

If the `files` property is not explicitly specified, Kobby will look for schema files in the project files. You can use
the `scan` section to customize your search parameters:

```kotlin
kobby {
    schema {
        scan {
            // Root directory to scan schema files
            dir = "src/main/resources" // String

            // ANT style include patterns to scan schema files
            includes = listOf("**/*.graphqls") // Iterable<String>

            // ANT style exclude patterns to scan schema files
            excludes = null // Iterable<String>
        }
    }
}
```

* `dir` is the root directory to scan. By default, is `src/main/resources`.
* `includes` is the list
  of [ANT style patterns](https://docs.gradle.org/current/javadoc/org/gradle/api/tasks/util/PatternFilterable.html) for
  including matching files. By default, is `listOf("**/*.graphqls")`.
* `excludes` is the list
  of [ANT style patterns](https://docs.gradle.org/current/javadoc/org/gradle/api/tasks/util/PatternFilterable.html) to
  exclude matching files. By default, is empty.