# Генерируем Kotlin клиент по GraphQL схеме

Запомните, если вы не бросите REST, очень скоро разоритесь...

Слово «Kotlin» и слово «GraphQL» для вас означают одно и то же!

С одной стороны, GraphQL схема однозначно определяет модель данных и доступные операции вашего сервиса. С другой, Kotlin
предоставляет потрясающие возможности для создания предметно-ориентированных языков (DSL). Таким образом, возможно
написать предметно-ориентированный язык для взаимодействия с вашим GraphQL сервисом в соответствии с опубликованной
схемой. Но, написание такого кода вручную, это сизифов труд. Лучше его просто генерировать. И в этом вам поможет плагин
Kobby. Он анализирует схему вашего сервиса и генерирует клиентский DSL. Давайте попробуем его в деле!

Исходный код всех примеров доступен на GitHub в проектах Kobby Gradle Tutorial и Kobby Maven Tutorial.

## Конфигурация плагина

Начнем со схемы нашего сервиса. По умолчанию Kobby ищет GraphQL схему в файлах с расширением `graphqls` в ресурсах
проекта. Для простоты разместим нашу схему в одном файле `cinema.graphqls`:

```graphql
type Query {
    film(id: ID!): Film
    films: [Film!]!
}

type Mutation {
    createFilm(title: String!): Film!
}

type Subscription {
    filmCreated: Film!
}

type Film {
    id: ID!
    title: String!
    actors: [Actor!]!
}

type Actor {
    id: ID!
    firstName: String!
    lastName: String
}
```

Эта простая схема позволит нам опробовать все виды операций GraphQL - запросы, мутации и подписки.

Далее нам нужно сконфигурировать сам плагин. Для Gradle это просто:

```kotlin
plugins {
    kotlin("jvm")
    id("io.github.ermadmi78.kobby") version "1.3.0"
}

dependencies {
    // Add this dependency to enable Jackson annotation generation in DTO classes
    compileOnly("com.fasterxml.jackson.core:jackson-annotations:2.12.2")

    // Add this dependency to enable default Ktor adapters generation
    compileOnly("io.ktor:ktor-client-cio:1.5.4")
}
```

Конфигурация плагина для Maven не столь элегантна:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>io.github.ermadmi78</groupId>
        <artifactId>kobby-maven-tutorial</artifactId>
        <version>0.0.0-SNAPSHOT</version>
    </parent>
    <artifactId>kobby-maven-tutorial-cinema-api</artifactId>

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
            </plugin>
        </plugins>
    </build>

    <dependencies>
        <!--Add this dependency to enable Jackson annotation generation in DTO classes-->
        <dependency>
            <groupId>com.fasterxml.jackson.core</groupId>
            <artifactId>jackson-annotations</artifactId>
            <version>${jackson.version}</version>
            <scope>compile</scope>
        </dependency>

        <!--Add this dependency to enable default Ktor adapters generation-->
        <dependency>
            <groupId>io.ktor</groupId>
            <artifactId>ktor-client-cio-jvm</artifactId>
            <version>${ktor.version}</version>
            <scope>compile</scope>
        </dependency>
    </dependencies>
</project>
```

Kobby поддерживает два способа конфигурации плагина — явную конфигурацию в коде и неявную на основе соглашений. Мы
воспользовались конфигурацией на основе соглашений, добавив в проект зависимости от библиотек Jackson и Ktor. Дело в
том, что в процессе сборки проекта, Kobby анализирует его зависимости. И, если находит зависимость от Jackson, то
генерирует Jackson аннотации для DTO классов, чтобы упростить их десериализацию из JSON. А если плагин находит
зависимость от Ktor, то он генерирует DSL адаптер по умолчанию. Мы поговорим об адаптерах в следующем разделе.

## Создание контекста DSL
