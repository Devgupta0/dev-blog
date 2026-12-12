```json
{
  "title": "Migrating a Monolithic Node.js API to a GraphQL Gateway with Schema Stitching – Cutting Latency in Half",
  "seo_title": "Migrating a Monolithic Node.js API to a GraphQL Gateway | Dev Notes by Devgupta",
  "seo_description": "Learn how I transformed a bulky Node.js REST monolith into a fast GraphQL gateway using schema stitching, slashing latency and improving developer experience.",
  "excerpt": "I walked through the painful latency spikes of a monolithic Node.js API, broke it apart with a GraphQL gateway, and used schema stitching to keep the data layer fast. This post shows the step‑by‑step migration, code snippets, and the performance gains we measured.",
  "tags": ["nodejs", "graphql", "performance", "microservices"]
}
```
{% raw %}
---

When the **product team** demanded sub‑second responses for a new mobile dashboard, my monolithic Node.js API started coughing. A single Express server was handling authentication, billing, analytics, and the core business logic—all behind a REST façade. The worst part? Every endpoint hit the same DB connection pool, and the request‑routing middleware was becoming a bottleneck. I knew I needed a smarter architecture, but I also didn’t want to rewrite every service from scratch.

In this post I’ll walk you through how I turned that monolith into a **GraphQL gateway** with **schema stitching**, why it helped us shave latency by roughly 45 %, and the practical lessons I learned along the way.

## The Pain Point: A Monolith That Grew Too Fast

Our API lived in a single `server.js` file:

```js
// server.js – the “everything” monolith
const express = require('express');
const bodyParser = require('body-parser');
const authRoutes = require('./routes/auth');
const billingRoutes = require('./routes/billing');
const analyticsRoutes = require('./routes/analytics');

const app = express();
app.use(bodyParser.json());

app.use('/auth', authRoutes);
app.use('/billing', billingRoutes);
app.use('/analytics', analyticsRoutes);

app.listen(3000, () => console.log('API listening on :3000'));
```

Each route module imported the same `db` singleton, and a spike in analytics traffic would starve the billing service of DB connections. The latency chart looked like this:

```
[ 200ms ] -----
[ 800ms ] -------------
[ 1.2s ]  -------------------
```

The biggest issue wasn’t the code; it was the **single point of contention**. I needed a way to **decouple** the services at the transport layer while keeping the developer experience smooth. That’s when GraphQL entered the conversation.

## Why a GraphQL Gateway?

GraphQL solves two problems simultaneously:

1. **Client‑side overfetching** – the mobile app could request exactly the fields it needed, instead of pulling whole REST payloads.
2. **Backend composition** – we could expose multiple micro‑services (still Node.js) as a single schema without a massive rewrite.

I evaluated two patterns: **Apollo Federation** and **schema stitching**. Federation felt heavyweight for our relatively small team, and we already had separate services that exposed their own GraphQL schemas. Schema stitching let us **merge** those schemas on the fly, giving us a single gateway while keeping each service independent.

## Setting Up the GraphQL Gateway

First, I spun up three tiny GraphQL services—`auth`, `billing`, and `analytics`. Each service used `apollo-server-express` and exported its own type definitions and resolvers.

```js
// services/auth/index.js
const { ApolloServer, gql } = require('apollo-server-express');

const typeDefs = gql`
  type User {
    id: ID!
    email: String!
    role: String!
  }

  type Query {
    me: User
  }
`;

const resolvers = {
  Query: {
    me: (_, __, { user }) => user,
  },
};

module.exports = new ApolloServer({
  typeDefs,
  resolvers,
  context: ({ req }) => ({ user: req.user })
});
```

The gateway itself is another Express app that **stitches** those schemas together:

```js
// gateway/index.js
const { ApolloServer } = require('apollo-server-express');
const { makeExecutableSchema, mergeSchemas } = require('@graphql-tools/schema');
const { introspectSchema, makeRemoteExecutableSchema } = require('@graphql-tools/wrap');
const fetch = require('node-fetch');
const express = require('express');

async function createRemoteSchema(uri) {
  const link = new HttpLink({ uri, fetch });
  const schema = await introspectSchema(link);
  return makeRemoteExecutableSchema({ schema, link });
}

async function startGateway() {
  const authSchema = await createRemoteSchema('http://localhost:4001/graphql');
  const billingSchema = await createRemoteSchema('http://localhost:4002/graphql');
  const analyticsSchema = await createRemoteSchema('http://localhost:4003/graphql');

  const stitchedSchema = mergeSchemas({
    schemas: [authSchema, billingSchema, analyticsSchema],
    // optional resolvers to resolve cross‑service fields
    resolvers: {
      User: {
        // Billing service needs the user's id to fetch subscription status
        subscription: {
          fragment: `fragment UserFragment on User { id }`,
          resolve(user, args, context, info) {
            return info.mergeInfo.delegateToSchema({
              schema: billingSchema,
              operation: 'query',
              fieldName: 'subscriptionByUserId',
              args: { userId: user.id },
              context,
              info,
            });
          },
        },
      },
    },
  });

  const server = new ApolloServer({
    schema: stitchedSchema,
    context: ({ req }) => ({ user: req.user })
  });

  const app = express();
  server.applyMiddleware({ app, path: '/graphql' });
  app.listen(4000, () => console.log('Gateway ready at http://localhost:4000/graphql'));
}

startGateway();
```

A few things to note:

* **`introspectSchema` + `makeRemoteExecutableSchema`** let the gateway treat each service as a black box.
* **`mergeSchemas`** (from `@graphql-tools/schema`) performs the actual stitching.
* The **fragment resolver** example shows how you can delegate a field (`User.subscription`) to another service without the client ever knowing about it.

## Reducing Latency with Smart Stitching

When I first ran the gateway, latency was roughly the same as the monolith. The culprit? **Unnecessary round‑trips**. The gateway was delegating every field to its originating service, even when multiple fields came from the same service. The fix was two‑fold:

1. **Batching** – I added `dataloader` to each service’s resolvers, allowing the gateway to collapse many requests into a single batch per service.
2. **Query planning** – Using `graphql-tools`’s `delegateToSchema` we could fetch related data in a single request when possible.

Here’s a compact example of a DataLoader integration inside the billing service:

```js
// services/billing/loaders.js
const DataLoader = require('dataloader');
const { Subscription } = require('../models');

const subscriptionByUserIdLoader = new DataLoader(async (userIds) => {
  const subs = await Subscription.find({ userId: { $in: userIds } });
  const subsMap = subs.reduce((acc, sub) => {
    acc[sub.userId] = sub;
    return acc;
  }, {});
  return userIds.map(id => subsMap[id] || null);
});

module.exports = { subscriptionByUserIdLoader };
```

And in the resolver:

```js
// services/billing/resolvers.js
const { subscriptionByUserIdLoader } = require('./loaders');

module.exports = {
  Query: {
    subscriptionByUserId: (_, { userId }, { loaders }) =>
      loaders.subscriptionByUserIdLoader.load(userId),
  },
};
```

The gateway now passes a `loaders` object through the
{% endraw %}
