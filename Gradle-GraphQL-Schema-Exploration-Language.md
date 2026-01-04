# Table of contents

* **[Introduction](#Introduction)**
* **[Kobby Pattern](#Kobby-Pattern)**
* **[GSEL query syntax](#GSEL-query-syntax)**
    * **[Schema Query](#Schema-Query)**
        * [forType](#Select-type-by-pattern)
        * [forQuery](#Select-Query-type)
        * [forMutation](#Select-Mutation-type)
        * [forSubscription](#Select-Subscription-type)
        * [forRoot](#Select-root-types)
        * [forAny](#Select-any-type)
        * [forAnyObject](#Select-any-object-type)
        * [forAnyInterface](#Select-any-interface-type)
        * [forAnyUnion](#Select-any-union-type)
        * [forAnyEnum](#Select-any-enum-type)
        * [forAnyInput](#Select-any-input-type)
    * **[Operation Query](#Operation-Query)**
        * [include](#Include-operation)
        * [exclude](#Exclude-operation)
    * **[Type Query](#Type-Query)**
        * [enumValue](#Select-enum-value-by-pattern)
        * [field](#Select-field-by-pattern)
        * [anyOverriddenField](#Select-any-overridden-field)
        * [dependency](#Select-dependency-by-pattern)
        * [anyScalarDependency](#Select-any-scalar-dependency)
        * [anyObjectDependency](#Select-any-object-dependency)
        * [anyInterfaceDependency](#Select-any-interface-dependency)
        * [anyUnionDependency](#Select-any-union-dependency)
        * [anyEnumDependency](#Select-any-enum-dependency)
        * [subTypeDependency](#Select-subtype-dependency-by-pattern)
        * [superTypeDependency](#Select-supertype-dependency-by-pattern)
        * [argumentDependency](#Select-argument-dependency-by-pattern)
        * [anyScalarArgumentDependency](#Select-any-scalar-argument-dependency)
        * [anyEnumArgumentDependency](#Select-any-enum-argument-dependency)
        * [anyInputArgumentDependency](#Select-any-input-argument-dependency)
        * [transitiveDependency](#Select-transitive-dependency-by-pattern)
        * [minWeight](#Select-fields-whose-weight-at-least-the-minimum-weight)
        * [maxWeight](#Select-fields-whose-weight-not-greater-than-the-maximum-weight)

# Introduction

The GraphQL Schema Exploration Language (GSEL) was developed to enable searching for fields in various GraphQL types
based on a set of conditions. The Kobby plugin uses this language
to [truncate GraphQL schemas](Gradle-GraphQL-Schema-Truncation) before generating DSL,
as well as to serve as a [GraphQL schema analysis tool](Gradle-GraphQL-Schema-Analysis-Tool).

Queries in this language look like this:

```kotlin
kobby {
    schema {
        analyze {
            byQuery {
                forType("Genre") {
                    // Select values 'COMEDY' and 'HORROR' in the 'Genre' enumeration.
                    include {
                        enumValue("COMEDY|HORROR")
                    }
                }
                forQuery {
                    // Select all 'Query' type fields except 'film' and 'films'.
                    exclude {
                        field("film")
                        field("films")
                    }
                }
                forMutation {
                    // Select all 'Mutation' type fields where one of the argument types is `FilmInput`.
                    include {
                        argumentDependency("FilmInput")
                    }
                }
                forAny {
                    // For any type, select all fields of type 'Country' or 'Film'.
                    include {
                        dependency("Country|Film")
                    }
                }
            }
        }
    }
}
```

# Kobby Pattern

The GSEL query uses the Kobby pattern matching tool to find target types or fields. The Kobby pattern syntax is as
follows: [  ↑  ](#Table-of-contents)

* `?` - matches one character.
* `*` - matches zero or more characters.
* `|` - OR operator.
* `__query` - alias for `Query` type.
* `__mutation` - alias for `Mutation` type.
* `__subscription` - alias for `Subscription` type.
* `__root` - alias for `Query`, `Mutation` and `Subscription` types.
* `__any` - alias for any type in the GraphQL schema.
* `__anyScalar` - alias for any scalar in the GraphQL schema.
* `__anyObject` - alias for any object in the GraphQL schema.
* `__anyInterface` - alias for any interface in the GraphQL schema.
* `__anyUnion` - alias for any union in the GraphQL schema.
* `__anyEnum` - alias for any enum in the GraphQL schema.
* `__anyInput` - alias for any input object in the GraphQL schema.

For example:

```kotlin
forType("__root|Actor*") {
    include {
        argumentDependency("__anyEnum|Film*")
    }
}
```

# GSEL query syntax

The GSEL query consists of 3 nested layers: [  ↑  ](#Table-of-contents)

1. [Schema Query](#Schema-Query) layer — responsible for searching types in a GraphQL schema (the `forXXX` queries).
2. [Operation Query](#Operation-Query) layer — responsible for applying the type subquery to the target GraphQL type
   (`include` and `exclude` operations).
3. [Type Query](#Type-Query) layer — responsible for selecting fields in the target GraphQL type.

```kotlin
forType("Actor") { // Schema Query layer
    include { // Operation Query layer
        dependency("Country") // Type Query layer
    }
}
```

The GSEL query may contain multiple `forXXX` schema queries. In this case, the schema queries conditions are combined
using the "or" operator:

```kotlin
// Find the fields in the "Actor" type or in the "Movie" type.  

forType("Actor") {
    include {
        dependency("Country")
    }
}

forType("Film") {
    include {
        dependency("Country")
    }
}
```

To simplify this query, you can use the [Kobby Pattern](#Kobby-Pattern):

```kotlin
forType("Actor|Film") {
    include {
        dependency("Country")
    }
}
```

## Schema Query

The part of the query that is responsible for selecting the GraphQL types in which to look for fields.
[  ↑  ](#Table-of-contents)

### Select type by pattern

`fun forType(pattern: String)` [  ↑  ](#Table-of-contents)

Apply the operation subquery to all types in the GraphQL schema that match the [pattern](#Kobby-Pattern).

```kotlin
forType("Actor") {
    // Operation subquery
}
```

### Select Query type

`fun forQuery()` [  ↑  ](#Table-of-contents)

Apply the operation subquery to a `Query` type in the GraphQL schema. Synonym for `forType("__query")`.

```kotlin
forQuery {
    // Operation subquery
}
```

### Select Mutation type

`fun forMutation()` [  ↑  ](#Table-of-contents)

Apply the operation subquery to a `Mutation` type in the GraphQL schema. Synonym for `forType("__mutation")`.

```kotlin
forMutation {
    // Operation subquery
}
```

### Select Subscription type

`fun forSubscription()` [  ↑  ](#Table-of-contents)

Apply the operation subquery to a `Subscription` type in the GraphQL schema. Synonym for `forType("__subscription")`.

```kotlin
forSubscription {
    // Operation subquery
}
```

### Select root types

`fun forRoot()` [  ↑  ](#Table-of-contents)

Apply the operation subquery to root types in the GraphQL schema - `Query`, `Mutation` and `Subscription`. Synonym for
`forType("__root")`.

```kotlin
forRoot {
    // Operation subquery
}
```

### Select any type

`fun forAny()` [  ↑  ](#Table-of-contents)

Apply the operation subquery to any type in the GraphQL schema. Synonym for `forType("__any")`.

```kotlin
forAny {
    // Operation subquery
}
```

### Select any object type

`fun forAnyObject()` [  ↑  ](#Table-of-contents)

Apply the operation subquery to any object in the GraphQL schema. Synonym for `forType("__anyObject")`.

```kotlin
forAnyObject {
    // Operation subquery
}
```

### Select any interface type

`fun forAnyInterface()` [  ↑  ](#Table-of-contents)

Apply the operation subquery to any interface in the GraphQL schema. Synonym for `forType("__anyInterface")`.

```kotlin
forAnyInterface {
    // Operation subquery
}
```

### Select any union type

`fun forAnyUnion()` [  ↑  ](#Table-of-contents)

Apply the operation subquery to any union in the GraphQL schema. Synonym for `forType("__anyUnion")`.

```kotlin
forAnyUnion {
    // Operation subquery
}
```

### Select any enum type

`fun forAnyEnum()` [  ↑  ](#Table-of-contents)

Apply the operation subquery to any enum in the GraphQL schema. Synonym for `forType("__anyEnum")`.

```kotlin
forAnyEnum {
    // Operation subquery
}
```

### Select any input type

`fun forAnyInput()` [  ↑  ](#Table-of-contents)

Apply the operation subquery to any input object in the GraphQL schema. Synonym for `forType("__anyInput")`.

```kotlin
forAnyInput {
    // Operation subquery
}
```

## Operation Query

The part of the query responsible for applying the type subquery to the target GraphQL type. [  ↑  ](#Table-of-contents)

An "Operation Query" contains both `include` and `exclude` operation. The `exclude` operation excludes all fields that
match the `include` operation from the query result. If the `include` operation is not specified, the "include all"
operation is assumed to apply.

For example, this query will find all fields of type `Film` in the `Query` type and exclude the field named "films" from
the query results.

```kotlin
forType("__query") {
    include {
        dependency("Film")
    }
    exclude {
        field("films")
    }
}
```

### Include operation

`fun include()` [  ↑  ](#Table-of-contents)

Apply the type subquery to a target GraphQL type. Put fields of the target type that match the
subquery into the query result.

```kotlin
forType("Actor") {
    include {
        // Type subquery
    }
}
```

### Exclude operation

`fun exclude()` [  ↑  ](#Table-of-contents)

Apply the type subquery to a target GraphQL type. Put fields of the target type that do not match the
subquery into the query result.

```kotlin
forType("Actor") {
    exclude {
        // Type subquery
    }
}
```

## Type Query

The part of the query that is responsible for selecting fields in the target GraphQL type. [  ↑  ](#Table-of-contents)

A "Type Query" may contain multiple conditions. In this case, the conditions are combined using the "or" operator:

```kotlin 
forQuery { // For type Query 
    include {
        field("country") // include a field named "country",
        field("countries") // or a field named "countries",
        dependency("Film") // or a field of type "Film"
        dependency("Actor") // or a field of type "Actor"
    }
}
```

To simplify this query, you can use the [Kobby Pattern](#Kobby-Pattern):

```kotlin 
forQuery {
    include {
        field("country|countries")
        dependency("Film|Actor")
    }
}
```

### Select enum value by pattern

`fun enumValue(pattern: String)` [  ↑  ](#Table-of-contents)

Select enum values whose name matches the [pattern](#Kobby-Pattern).

```kotlin
forType("Genre") {
    exclude {
        enumValue("DRAMA|COMEDY")
    }
}
```

### Select field by pattern

`fun field(pattern: String)` [  ↑  ](#Table-of-contents)

Select fields whose name matches the [pattern](#Kobby-Pattern).

```kotlin
forQuery {
    include {
        field("country|countries")
    }
}
```

### Select any overridden field

`fun anyOverriddenField()` [  ↑  ](#Table-of-contents)

Select fields that override any fields from the supertype.

```kotlin
forType("Actor") {
    include {
        anyOverriddenField()
    }
}
```

### Select dependency by pattern

`fun dependency(pattern: String)` [  ↑  ](#Table-of-contents)

Select fields whose type matches the [pattern](#Kobby-Pattern).

```kotlin 
forQuery {
    include {
        dependency("Film|Actor")
    }
}
```

### Select any scalar dependency

`fun anyScalarDependency()` [  ↑  ](#Table-of-contents)

Select fields whose type is scalar. Synonym for `dependency("__anyScalar")`.

```kotlin
forType("Film") {
    exclude {
        anyScalarDependency()
    }
}
```

### Select any object dependency

`fun anyObjectDependency()` [  ↑  ](#Table-of-contents)

Select fields whose type is object. Synonym for `dependency("__anyObject")`.

```kotlin
forType("Film") {
    include {
        anyObjectDependency()
    }
}
```

### Select any interface dependency

`fun anyInterfaceDependency()` [  ↑  ](#Table-of-contents)

Select fields whose type is interface. Synonym for `dependency("__anyInterface")`.

```kotlin
forType("Country") {
    include {
        anyInterfaceDependency()
    }
}
```

### Select any union dependency

`fun anyUnionDependency()` [  ↑  ](#Table-of-contents)

Select fields whose type is union. Synonym for `dependency("__anyUnion")`.

```kotlin
forType("Country") {
    include {
        anyUnionDependency()
    }
}
```

### Select any enum dependency

`fun anyEnumDependency()` [  ↑  ](#Table-of-contents)

Select fields whose type is enum. Synonym for `dependency("__anyEnum")`.

```kotlin
forType("Film") {
    include {
        anyEnumDependency()
    }
}
```

### Select subtype dependency by pattern

`fun subTypeDependency(pattern: String)` [  ↑  ](#Table-of-contents)

Select fields where one of the subtypes matches the [pattern](#Kobby-Pattern).

```kotlin
forAny {
    include {
        subTypeDependency("Actor|Film")
    }
}
```

### Select supertype dependency by pattern

`fun superTypeDependency(pattern: String)` [  ↑  ](#Table-of-contents)

Select fields where one of the supertypes matches the [pattern](#Kobby-Pattern).

```kotlin
forAny {
    include {
        superTypeDependency("Taggable|Native")
    }
}
```

### Select argument dependency by pattern

`fun argumentDependency(pattern: String)` [  ↑  ](#Table-of-contents)

Select fields where one of the argument types matches the [pattern](#Kobby-Pattern).

```kotlin
forMutation {
    include {
        argumentDependency("ActorInput|FilmInput")
    }
}
```

### Select any scalar argument dependency

`fun anyScalarArgumentDependency()` [  ↑  ](#Table-of-contents)

Select fields where one of the arguments is of type scalar. Synonym for `argumentDependency("__anyScalar")`.

```kotlin
forType("Country") {
    exclude {
        anyScalarArgumentDependency()
    }
}
```

### Select any enum argument dependency

`fun anyEnumArgumentDependency()` [  ↑  ](#Table-of-contents)

Select fields where one of the arguments is of type enum. Synonym for `argumentDependency("__anyEnum")`.

```kotlin
forMutation {
    include {
        anyEnumArgumentDependency()
    }
}
```

### Select any input argument dependency

`fun anyInputArgumentDependency()` [  ↑  ](#Table-of-contents)

Select fields where one of the arguments is of type input object. Synonym for `argumentDependency("__anyInput")`.

```kotlin
forMutation {
    include {
        anyInputArgumentDependency()
    }
}
```

### Select transitive dependency by pattern

`fun transitiveDependency(pattern: String)` [  ↑  ](#Table-of-contents)

Select fields where one of the transitive dependencies matches the [pattern](#Kobby-Pattern).

The transitive dependencies of a GraphQL field are all types (except scalars)
returned by a query on that field, as well as the types of the field's arguments.

```kotlin
forAny {
    include {
        transitiveDependency("Tag")
    }
}
```

### Select fields whose weight at least the minimum weight

`fun minWeight(minWeight: Int)` [  ↑  ](#Table-of-contents)

Select fields whose weight is greater than or equal to the `minWeight` param.

The weight of a GraphQL type is the number of types (excluding scalars)
that are available for querying on a field that returns the given type.

The weight of a GraphQL field is the weight of its type plus the weights of the types of its arguments.

```kotlin
forMutation {
    include {
        minWeight(9)
    }
}
```

### Select fields whose weight not greater than the maximum weight

`fun maxWeight(maxWeight: Int)` [  ↑  ](#Table-of-contents)

Select fields whose weight is less than or equal to the `maxWeight` param.

The weight of a GraphQL type is the number of types (excluding scalars)
that are available for querying on a field that returns the given type.

The weight of a GraphQL field is the weight of its type plus the weights of the types of its arguments.

```kotlin
forMutation {
    include {
        maxWeight(9)
    }
}
```