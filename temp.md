Kobby [5.1.0-beta.01](https://github.com/ermadmi78/kobby/releases/tag/5.1.0-beta.01) is released.

First, the model of generated exceptions has been improved. Data and extensions from GraphQL response are now published in the exception:
```kotlin
public open class CinemaException(
  message: String,
  public val request: CinemaRequest,
  public val errors: List<CinemaError>? = null,
  public val extensions: JsonObject? = null,
) : RuntimeException(message + (errors?.joinToString(",\n  ", "\n  ", "\n") { it.toString() } ?: ""))

public class CinemaQueryException(
    message: String,
    request: CinemaRequest,
    errors: List<CinemaError>? = null,
    extensions: JsonObject? = null,
    public val `data`: QueryDto? = null,
) : CinemaException(message, request, errors, extensions)

public class CinemaMutationException(
    message: String,
    request: CinemaRequest,
    errors: List<CinemaError>? = null,
    extensions: JsonObject? = null,
    public val `data`: MutationDto? = null,
) : CinemaException(message, request, errors, extensions)

public class CinemaSubscriptionException(
    message: String,
    request: CinemaRequest,
    errors: List<CinemaError>? = null,
    extensions: JsonObject? = null,
    public val `data`: SubscriptionDto? = null,
) : CinemaException(message, request, errors, extensions)
```

Secondly, you can now customize the errors handling strategy from the GraphQL response.
By default, if an errors is returned in the response, the adapter throws an exception.
Now you can disable exception throwing in adapter and handle the GraphQL error at the entity level by means of `adapter.throwException` property.

**Gradle**
```kotlin
kobby {
    kotlin {
        adapter {
            throwException = false
        }
    }
}
```

<details>
  <summary>Maven:</summary>

```xml
    <build>
        <plugins>
            <plugin>
                <groupId>io.github.ermadmi78</groupId>
                <artifactId>kobby-maven-plugin</artifactId>
                <version>${kobby.version}</version>
                <executions>
                    <execution>
                        <phase>generate-sources</phase>
                        <goals>
                            <goal>generate-kotlin</goal>
                        </goals>
                    </execution>
                </executions>
                <configuration>
                    <kotlin>
                        <adapter>
                            <throwException>false</throwException>
                        </adapter>
                    </kotlin>
                </configuration>
            </plugin>
        </plugins>
    </build>
```

</details>

When this setting is applied, the Kobby plugin will generate a GraphQL response interface:

```kotlin
public interface CinemaResponse {
  /**
   * GraphQL response errors access function generated for adapters with extended API.
   */
  public fun __errors(): List<CinemaError>

  /**
   * GraphQL response extensions access function generated for adapters with extended API.
   */
  public fun __extensions(): JsonObject
}
```

And root entities (Query, Mutation and Subscription) will now implement this interface:

```kotlin
public interface Query : CinemaResponse {
  override fun __errors(): List<CinemaError>
  override fun __extensions(): JsonObject
}

public interface Mutation : CinemaResponse {
    override fun __errors(): List<CinemaError>
    override fun __extensions(): JsonObject
}

public interface Subscription : CinemaResponse {
    override fun __errors(): List<CinemaError>
    override fun __extensions(): JsonObject
}
```

The `__errors()` function returns errors from the GraphQL response.
The `__extensions()` function returns extensions from the GraphQL response.

You can customize the names of these functions using the settings.

**Gradle**
```kotlin
kobby {
    kotlin {
        entity {
            errorsFunName = "myErrors"
            extensionsFunName = "myExtensions"
        }
        adapter {
            throwException = false
        }        
    }
}
```

<details>
  <summary>Maven:</summary>

```xml
    <build>
        <plugins>
            <plugin>
                <groupId>io.github.ermadmi78</groupId>
                <artifactId>kobby-maven-plugin</artifactId>
                <version>${kobby.version}</version>
                <executions>
                    <execution>
                        <phase>generate-sources</phase>
                        <goals>
                            <goal>generate-kotlin</goal>
                        </goals>
                    </execution>
                </executions>
                <configuration>
                    <kotlin>
                        <entity>
                            <errorsFunName>myErrors</errorsFunName>
                            <extensionsFunName>myExtensions</extensionsFunName>
                        </entity>                        
                        <adapter>
                            <throwException>false</throwException>
                        </adapter>
                    </kotlin>
                </configuration>
            </plugin>
        </plugins>
    </build>
```

</details>