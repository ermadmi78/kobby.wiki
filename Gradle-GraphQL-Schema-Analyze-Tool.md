Sometimes choosing an effective GraphQL schema truncation strategy is a difficult task. And the Kobby schema analysis
tool can help us solve it.

To run the analysis tool, use the `kobbySchemaAnalyze` task for Gradle and the `schema-analyze` mojo for Maven:

* `gradle kobbySchemaAnalyze`
* `mvn io.github.ermadmi78:kobby-maven-plugin:schema-analyze`

By default, the analysis tool prints a report for the root of the GraphQL schema - the `Query`, `Mutation`, and
`Subscription` types.

<details>
  <summary>Analysis report</summary>

```text
[kobby] GraphQL schema ready to analyze! (Kobby pattern case sensitive)
[kobby] Analyzed schema weight: 15 (7 objects, 2 interfaces, 1 unions, 2 enums, 3 inputs).

Query (weight: 10)
  country: Country (weight: 9)
  countries: Country (weight: 9)
  film: Film (weight: 9)
  films: Film (weight: 9)
  actor: Actor (weight: 9)
  actors: Actor (weight: 9)
  taggable: Taggable (weight: 9)
Mutation (weight: 13)
  createCountry: Country (weight: 9)
  createFilm: Film (weight: 11)
  createActor: Actor (weight: 11)
  updateBirthday: Actor (weight: 9)
  associate: Boolean
  tagFilm: Boolean
  tagActor: Boolean
Subscription (weight: 10)
  countryCreated: Country (weight: 9)
  filmCreated: Film (weight: 9)
  actorCreated: Actor (weight: 9)
```

</details>

You can select GraphQL types and fields to analyze using a GSEL query. Let's find all the fields of type `Actor` in
our schema:

<details>
  <summary>Gradle:</summary>

```kotlin
kobby {
    schema {
        analyze {
            byQuery {
                forAny {
                    include {
                        dependency("Actor")
                    }
                }
            }
        }
    }
}
```

</details>

<details>
  <summary>Maven:</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
    <build>
        <plugins>
            <plugin>
                <groupId>io.github.ermadmi78</groupId>
                <artifactId>kobby-maven-plugin</artifactId>
                <executions>
                    <execution>
                        <phase>generate-sources</phase>
                        <goals>
                            <goal>generate-kotlin</goal>
                        </goals>
                    </execution>
                </executions>
                <configuration>
                    <schema>
                        <analyze>
                            <queries>
                                <query>
                                    <type>__any</type>
                                    <include>
                                        <dependency>Actor</dependency>
                                    </include>
                                </query>
                            </queries>
                        </analyze>
                    </schema>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>

```

</details>

<details>
  <summary>Analysis report</summary>

```text
[kobby] GraphQL schema ready to analyze! (Kobby pattern case sensitive)
[kobby] Analyzed schema weight: 15 (7 objects, 2 interfaces, 1 unions, 2 enums, 3 inputs).

Query (weight: 10)
  actor: Actor (weight: 9)
  actors: Actor (weight: 9)
Mutation (weight: 13)
  createActor: Actor (weight: 11)
  updateBirthday: Actor (weight: 9)
Subscription (weight: 10)
  actorCreated: Actor (weight: 9)
Country (weight: 9)
  actor: Actor (weight: 9)
  actors: Actor (weight: 9)
Film (weight: 9)
  actors: Actor (weight: 9)

[kobby] Analyzed schema weight: 15 (7 objects, 2 interfaces, 1 unions, 2 enums, 3 inputs).
```

</details>

Okay, but how is the `Actor` type accessible from the root of the GraphQL schema? This is important to know in order to
choose an adequate schema truncation strategy. Let's find all transitive dependencies of the `Actor` type from the root
of the GraphQL schema:

<details>
  <summary>Gradle:</summary>

```kotlin
kobby {
    schema {
        analyze {
            byQuery {
                forRoot {
                    include {
                        transitiveDependency("Actor")
                    }
                }
            }
        }
    }
}
```

</details>

<details>
  <summary>Maven:</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
    <build>
        <plugins>
            <plugin>
                <groupId>io.github.ermadmi78</groupId>
                <artifactId>kobby-maven-plugin</artifactId>
                <executions>
                    <execution>
                        <phase>generate-sources</phase>
                        <goals>
                            <goal>generate-kotlin</goal>
                        </goals>
                    </execution>
                </executions>
                <configuration>
                    <schema>
                        <analyze>
                            <queries>
                                <query>
                                    <type>__root</type>
                                    <include>
                                        <transitiveDependency>Actor</transitiveDependency>
                                    </include>
                                </query>
                            </queries>
                        </analyze>
                    </schema>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>

```

</details>

<details>
  <summary>Analysis report</summary>

```text
[kobby] GraphQL schema ready to analyze! (Kobby pattern case sensitive)
[kobby] Analyzed schema weight: 15 (7 objects, 2 interfaces, 1 unions, 2 enums, 3 inputs).

Query (weight: 10)
  country: Country (weight: 9)
  countries: Country (weight: 9)
  film: Film (weight: 9)
  films: Film (weight: 9)
  actor: Actor (weight: 9)
  actors: Actor (weight: 9)
  taggable: Taggable (weight: 9)
Mutation (weight: 13)
  createCountry: Country (weight: 9)
  createFilm: Film (weight: 11)
  createActor: Actor (weight: 11)
  updateBirthday: Actor (weight: 9)
Subscription (weight: 10)
  countryCreated: Country (weight: 9)
  filmCreated: Film (weight: 9)
  actorCreated: Actor (weight: 9)

[kobby] Analyzed schema weight: 15 (7 objects, 2 interfaces, 1 unions, 2 enums, 3 inputs).
```

</details>

As we can see, the `Actor` type is accessible from almost all fields of the schema root. But how can we find out more
details about the access paths to the `Actor` type from the schema root? Let's increase the report depth. By default,
the depth is 1. Let's make it 2:

<details>
  <summary>Gradle:</summary>

```kotlin
kobby {
    schema {
        analyze {
            depth = 2
            byQuery {
                forRoot {
                    include {
                        transitiveDependency("Actor")
                    }
                }
            }
        }
    }
}
```

</details>

<details>
  <summary>Maven:</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
    <build>
        <plugins>
            <plugin>
                <groupId>io.github.ermadmi78</groupId>
                <artifactId>kobby-maven-plugin</artifactId>
                <executions>
                    <execution>
                        <phase>generate-sources</phase>
                        <goals>
                            <goal>generate-kotlin</goal>
                        </goals>
                    </execution>
                </executions>
                <configuration>
                    <schema>
                        <analyze>
                            <depth>2</depth>
                            <queries>
                                <query>
                                    <type>__root</type>
                                    <include>
                                        <transitiveDependency>Actor</transitiveDependency>
                                    </include>
                                </query>
                            </queries>
                        </analyze>
                    </schema>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>

```

</details>

<details>
  <summary>Analysis report</summary>

```text
[kobby] GraphQL schema ready to analyze! (Kobby pattern case sensitive)
[kobby] Analyzed schema weight: 15 (7 objects, 2 interfaces, 1 unions, 2 enums, 3 inputs).

Query (weight: 10)
  country: Country (weight: 9)
    film: Film (weight: 9)
    films: Film (weight: 9)
    actor: Actor (weight: 9)
    actors: Actor (weight: 9)
    taggable: Taggable (weight: 9)
    native: Native (weight: 9)
  countries: Country (weight: 9)
    film: Film (weight: 9)
    films: Film (weight: 9)
    actor: Actor (weight: 9)
    actors: Actor (weight: 9)
    taggable: Taggable (weight: 9)
    native: Native (weight: 9)
  film: Film (weight: 9)
    country: Country (weight: 9)
    actors: Actor (weight: 9)
  films: Film (weight: 9)
    country: Country (weight: 9)
    actors: Actor (weight: 9)
  actor: Actor (weight: 9)
    country: Country (weight: 9)
    films: Film (weight: 9)
  actors: Actor (weight: 9)
    country: Country (weight: 9)
    films: Film (weight: 9)
  taggable: Taggable (weight: 9)
    Film (weight: 9)
      country: Country (weight: 9)
      actors: Actor (weight: 9)
    Actor (weight: 9)
      country: Country (weight: 9)
      films: Film (weight: 9)
Mutation (weight: 13)
  createCountry: Country (weight: 9)
    film: Film (weight: 9)
    films: Film (weight: 9)
    actor: Actor (weight: 9)
    actors: Actor (weight: 9)
    taggable: Taggable (weight: 9)
    native: Native (weight: 9)
  createFilm: Film (weight: 11)
    country: Country (weight: 9)
    actors: Actor (weight: 9)
  createActor: Actor (weight: 11)
    country: Country (weight: 9)
    films: Film (weight: 9)
  updateBirthday: Actor (weight: 9)
    country: Country (weight: 9)
    films: Film (weight: 9)
Subscription (weight: 10)
  countryCreated: Country (weight: 9)
    film: Film (weight: 9)
    films: Film (weight: 9)
    actor: Actor (weight: 9)
    actors: Actor (weight: 9)
    taggable: Taggable (weight: 9)
    native: Native (weight: 9)
  filmCreated: Film (weight: 9)
    country: Country (weight: 9)
    actors: Actor (weight: 9)
  actorCreated: Actor (weight: 9)
    country: Country (weight: 9)
    films: Film (weight: 9)

[kobby] Analyzed schema weight: 15 (7 objects, 2 interfaces, 1 unions, 2 enums, 3 inputs).
```

</details>

To output a report with infinite depth, set the report depth to -1. This way, you will see the full dependency paths in
the report (except for infinite dependency loops - they are artificially broken). But the report can be very large.

Okay, so what about the weight in the report? What is it? It's the number of GraphQL types (excluding scalars) that are
reachable for a query on a field that returns the given type. Using weights, we can estimate which fields contribute the
most to the number of data types generated by the Kobby plugin. Let's find fields with a given weight range:

<details>
  <summary>Gradle:</summary>

```kotlin
kobby {
    schema {
        analyze {
            byQuery {
                forRoot {
                    include {
                        minWeight(10)
                        maxWeight(20)
                    }
                }
            }
        }
    }
}
```

</details>

<details>
  <summary>Maven:</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
    <build>
        <plugins>
            <plugin>
                <groupId>io.github.ermadmi78</groupId>
                <artifactId>kobby-maven-plugin</artifactId>
                <executions>
                    <execution>
                        <phase>generate-sources</phase>
                        <goals>
                            <goal>generate-kotlin</goal>
                        </goals>
                    </execution>
                </executions>
                <configuration>
                    <schema>
                        <analyze>
                            <queries>
                                <query>
                                    <type>__root</type>
                                    <include>
                                        <minWeight>10</minWeight>
                                        <maxWeight>20</maxWeight>
                                    </include>
                                </query>
                            </queries>
                        </analyze>
                    </schema>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>

```

</details>

<details>
  <summary>Analysis report</summary>

```text
[kobby] GraphQL schema ready to analyze! (Kobby pattern case sensitive)
[kobby] Analyzed schema weight: 15 (7 objects, 2 interfaces, 1 unions, 2 enums, 3 inputs).

Mutation (weight: 13)
  createFilm: Film (weight: 11)
  createActor: Actor (weight: 11)

[kobby] Analyzed schema weight: 15 (7 objects, 2 interfaces, 1 unions, 2 enums, 3 inputs).
```

</details>

Okay. What other details can we see in the report? Let's enable all available options:

<details>
  <summary>Gradle:</summary>

```kotlin
kobby {
    schema {
        analyze {
            truncatedSchema = true
            depth = 1
            reportLengthLimit = 10000
            printMinWeight = 0
            printOverride = true
            printArgumentTypes = true
            printSuperTypes = true
            printSubTypes = true
            regexEnabled = false
            caseSensitive = true
            byQuery {
                forType("Country") {}
            }
        }
    }
}
```

</details>

<details>
  <summary>Maven:</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
    <build>
        <plugins>
            <plugin>
                <groupId>io.github.ermadmi78</groupId>
                <artifactId>kobby-maven-plugin</artifactId>
                <executions>
                    <execution>
                        <phase>generate-sources</phase>
                        <goals>
                            <goal>generate-kotlin</goal>
                        </goals>
                    </execution>
                </executions>
                <configuration>
                    <schema>
                        <analyze>
                            <truncatedSchema>true</truncatedSchema>
                            <depth>1</depth>
                            <reportLengthLimit>10000</reportLengthLimit>
                            <printMinWeight>0</printMinWeight>
                            <printOverride>true</printOverride>
                            <printArgumentTypes>true</printArgumentTypes>
                            <printSuperTypes>true</printSuperTypes>
                            <printSubTypes>true</printSubTypes>
                            <regexEnabled>false</regexEnabled>
                            <caseSensitive>true</caseSensitive>
                            <queries>
                                <query>
                                    <type>Country</type>
                                </query>
                            </queries>
                        </analyze>
                    </schema>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>

```

</details>

<details>
  <summary>Analysis report</summary>

```text
[kobby] GraphQL schema ready to analyze! (Kobby pattern case sensitive)
[kobby] Analyzed schema weight: 15 (7 objects, 2 interfaces, 1 unions, 2 enums, 3 inputs).

Country (weight: 9) <- Entity
  id^: ID (weight: 0)
  fields(String)^: JSON (weight: 0)
  name: String (weight: 0)
  film(ID): Film (weight: 9) <- Entity, Taggable, Native
  films(String, Genre, Int): Film (weight: 9) <- Entity, Taggable, Native
  actor(ID): Actor (weight: 9) <- Entity, Taggable, Native
  actors(String, Date, Gender, Int): Actor (weight: 9) <- Entity, Taggable, Native
  taggable(String): Taggable (weight: 9) <- Entity -> Film, Actor
  native: Native (weight: 9) -> Film, Actor

[kobby] Analyzed schema weight: 15 (7 objects, 2 interfaces, 1 unions, 2 enums, 3 inputs).
```

</details>

* `truncatedSchema` - Use a truncated or original schema for analysis (default `true` - truncated schema).
* `depth` - GraphQL schema analysis depth. Use -1 to analyse a schema with unlimited depth. (default 1).
* `reportLengthLimit` - GraphQL schema analysis report length limit. Use -1 to print a report with unlimited length (
  default 10000).
* `printMinWeight` - The minimum weight of a GraphQL type that should be printed in the report (default 2).
* `printOverride` - Print "override sign" (`^`) in report for overridden GraphQL type fields.
* `printArgumentTypes` - Print GraphQL field argument types in a report.
* `printSuperTypes` - Print GraphQL field supertypes in report (`<-` followed by a list of supertypes).
* `printSubTypes` - Print GraphQL field subtypes in report (`->` followed by a list of subtypes).
* `regexEnabled` - Is Regex enabled in GraphQL schema analyze query (by default uses Kobby Pattern).
* `caseSensitive` - Are patterns used in a GraphQL schema analyze query case sensitive (default `true`).
