The Kobby plugin provides the ability to customize the generated client DSL by means
of [GraphQL schema directives](http://spec.graphql.org/June2018/#sec-Language.Directives) and
[Kotlin extension functions](https://kotlinlang.org/docs/extensions.html).

* [Directive @default](Directive-@default)
* [Directive @required](Directive-@required)
* [Directive @primaryKey](Directive-@primaryKey)
* [Directive @selection](Directive-@selection)

## Restrictions

In case of a field is marked with several directives at once - `@default`, `@required`, `@primaryKey`, the behavior of
the Kobby Plugin is undefined!