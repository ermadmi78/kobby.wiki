In the [previous article](Overview-of-generated-GraphQL-DSL), we got acquainted with the basic concepts of a generated
DSL - projections, entities and data transfer objects. Now let's see how Kobby works with complex GraphQL data types -
interfaces and unions.

## GraphQL Interface

Let define a GraphQL schema:

```graphql
type Query {
    shapes: [Shape!]!
}

interface Shape {
    background: String!
}

type Circle implements Shape {
    background: String!
    radius: Int!
}

type Rectangle implements Shape {
    background: String!
    width: Int!
    height: Int!
}
```

This schema allows you to build GraphQL queries of the form:

```graphql
query {
    shapes {
        background
        ... on Circle {
            radius
        }
        ... on Rectangle {
            width
            height
        }
    }
}
```

### Projection

To support the construction of such queries, Kobby generates the following projection graph:

```kotlin
@ExampleDSL
public interface QueryProjection {
    public fun shapes(__projection: ShapeQualifiedProjection.() -> Unit = {}): Unit
}

@ExampleDSL
public interface ShapeProjection {
    public fun background(): Unit
}

@ExampleDSL
public interface ShapeQualification {
    public fun __onCircle(__projection: CircleProjection.() -> Unit): Unit
    public fun __onRectangle(__projection: RectangleProjection.() -> Unit): Unit
}

@ExampleDSL
public interface ShapeQualifiedProjection : ShapeProjection, ShapeQualification

@ExampleDSL
public interface CircleProjection : ShapeProjection {
    public override fun background(): Unit
    public fun radius(): Unit
}

@ExampleDSL
public interface RectangleProjection : ShapeProjection {
    public override fun background(): Unit
    public fun width(): Unit
    public fun height(): Unit
}
```

As you can see for the `Shape` interface, besides the projection, Kobby generates two more
interfaces: `ShapeQualification` and `ShapeQualifiedProjection`.

- the `ShapeProjection` interface is responsible for defining the fields of the `Shape` interface in a query, and is
  also the basic interface for projections of inherited types.
- the `ShapeQualification` interface is responsible for defining fields of inherited types in a query.
- the `ShapeQualifiedProjection` is just "projection" + "qualification" interface.

With the help of such additional interfaces for projection, we can build queries for complex data types:

```kotlin
fun main() = runBlocking {
    val context: ExampleContext = exampleContextOf(createMyAdapter())
    val response: Query = context.query {
        shapes {
            background()
            __onCircle {
                radius()
            }
            __onRectangle {
                width()
                height()
            }
        }
    }
}
```

### Entity

In entities graph the `Shape` entity is the base interface for inherited entities:

```kotlin
public interface Query : ExampleContext {
    public val shapes: List<Shape>
}

public interface Shape : ExampleContext {
    public val background: String
}

public interface Circle : ExampleContext, Shape {
    public override val background: String
    public val radius: Int
}

public interface Rectangle : ExampleContext, Shape {
    public override val background: String
    public val width: Int
    public val height: Int
}
```

This entity hierarchy allows you to intuitively handle the results of complex queries:

```kotlin
 val response: Query = context.query {
    shapes {
        background()
        __onCircle {
            radius()
        }
        __onRectangle {
            width()
            height()
        }
    }
}
response.shapes.forEach { shape: Shape ->
    when (shape) {
        is Circle ->
            println("${shape.background} circle with radius ${shape.radius}")
        is Rectangle ->
            println(
                "${shape.background} rectangle " +
                        "with width ${shape.width} and height ${shape.height}"
            )
    }
}
```