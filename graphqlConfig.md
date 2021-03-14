Use `cy.graphqlConfig` to configure GraphQL mock for whole test case.

## Usage 
```ts
before(() => {
   cy.graphqlConfig({
      schemaString: schema,
      options: { url: 'http://localhost:4000/graphql' },
   });
});
```

## Arguments
* **schemaString** `string`

The GraphQL specification includes a human-readable schema definition language (or SDL) that you use to define your schema and store it as a string ( [read more](https://www.apollographql.com/docs/apollo-server/schema/schema/) ).

* **schemaUrl** `string`

URL to [schema`s introspection](https://graphql.org/learn/introspection/) exposed as HTTP endpoint. You can find example of implementation [here](https://github.com/pepeeja/cypress-graphql/blob/main/example/src/server/index.js#L43).

* **clientSchema** `string`

The GraphQL specification created with client tools.

* **options** `MockOptions`

  Inherits `cy.intercept` arguments https://docs.cypress.io/api/commands/intercept.html#Arguments

  * **delay** `number`

    Delay in `ms` which will be applied for each request.

  * **times** `number`

    Amount of times each `cy.graphqlMock` command will be executed.