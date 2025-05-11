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

You can select GraphQL types and fields to analyze using a GSEL query. Let's find all the fields of type `Country` in
our schema: