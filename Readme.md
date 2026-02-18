# GraphQL Query Reference Guide

A comprehensive reference guide for GraphQL queries with precise syntax and descriptions.

---

## Table of Contents
1. [Basic Query Operations](#basic-query-operations)
2. [Queries with Arguments](#queries-with-arguments)
3. [Variables in Queries](#variables-in-queries)
4. [Aliases and Fragments](#aliases-and-fragments)
5. [Directives](#directives)
6. [Mutations](#mutations)
7. [Subscriptions](#subscriptions)
8. [Pagination Queries](#pagination-queries)
9. [Filtering & Sorting](#filtering--sorting)
10. [Introspection Queries](#introspection-queries)
11. [Advanced Patterns](#advanced-patterns)
12. [Quick Reference Summary](#quick-reference-summary)

---

## Basic Query Operations

### 1. Fetch all users with specific fields

```graphql
query {
  users {
    id
    name
  }
}
```

**Description:** Fetch all users with only id and name fields. Demonstrates field selection.

---

### 2. Get single user by ID

```graphql
query {
  user(id: 1) {
    id
    name
    email
  }
}
```

**Description:** Get single user by ID argument. Returns null if not found.

---

### 3. Nested query - User with posts

```graphql
query {
  user(id: 1) {
    name
    posts {
      title
      content
    }
  }
}
```

**Description:** Nested query: User with their posts. Single request for related data. Solves N+1 with DataLoader.

---

### 4. Deep nesting - 3 levels

```graphql
query {
  user(id: 1) {
    name
    posts {
      title
      comments {
        text
        user {
          name
        }
      }
    }
  }
}
```

**Description:** Deep nesting: 3 levels of relationships (User → Posts → Comments). All in single HTTP request.

---

### 5. Multiple root queries

```graphql
query {
  allUsers {
    id
    name
  }
  allPosts {
    title
    author {
      name
    }
  }
}
```

**Description:** Multiple root queries in single request. Both execute, results combined.

---

## Queries with Arguments

### 6. Single argument query

```graphql
query {
  user(id: 123) {
    name
    email
  }
}
```

**Description:** Single argument query. Filters by exact ID.

---

### 7. Multiple arguments - Pagination

```graphql
query {
  users(limit: 10, offset: 0) {
    id
    name
  }
}
```

**Description:** Multiple arguments for filtering. Pagination with limit and offset. Returns first 10 users.

---

### 8. String argument

```graphql
query {
  searchUsers(name: "John Doe") {
    id
    name
    email
  }
}
```

**Description:** String argument with special characters. Searches by name (case-sensitive).

---

### 9. Boolean argument

```graphql
query {
  posts(published: true, limit: 5) {
    id
    title
    publishedAt
  }
}
```

**Description:** Boolean argument for conditional logic. Filter published posts, return first 5.

---

### 10. Enum argument

```graphql
query {
  users(sortBy: NAME_ASC) {
    name
  }
}
```

**Description:** Enum argument for predefined values. Sort by name ascending. Server validates enum value.

---

## Variables in Queries

### 11. Required variable

```graphql
query GetUser($userId: ID!) {
  user(id: $userId) {
    name
    email
  }
}
```

**Variables:**
```json
{
  "userId": "123"
}
```

**Description:** Variable definition with required type. $userId must be provided, cannot be null. Variables sent separately from query.

---

### 12. Optional variables

```graphql
query GetUsers($limit: Int, $offset: Int) {
  users(limit: $limit, offset: $offset) {
    id
    name
  }
}
```

**Variables:**
```json
{
  "limit": 10,
  "offset": 0
}
```

**Description:** Optional variables (no ! mark). Can be omitted, server uses defaults.

---

### 13. Variable with default value

```graphql
query GetUser($userId: ID! = "1") {
  user(id: $userId) {
    name
  }
}
```

**Variables (optional):**
```json
{
  "userId": "5"
}
```

**Description:** Variable with default value. Uses "1" if $userId not provided.

---

### 14. Multiple typed variables

```graphql
query SearchUsers(
  $name: String!
  $minAge: Int
  $limit: Int! = 10
) {
  users(name: $name, minAge: $minAge, limit: $limit) {
    name
    age
  }
}
```

**Variables:**
```json
{
  "name": "John",
  "minAge": 25
}
```

**Description:** Multiple typed variables. Type safety: server validates types. $name required, $minAge optional, $limit has default value 10.

---

## Aliases and Fragments

### 15. Aliases

```graphql
query {
  firstUser: user(id: 1) {
    name
  }
  secondUser: user(id: 2) {
    name
  }
}
```

**Description:** Aliases rename fields in response. Avoid field name conflicts. Response keys: firstUser, secondUser.

---

### 16. Fragment - Reusable fields

```graphql
fragment UserFields on User {
  id
  name
  email
}

query {
  user1: user(id: 1) {
    ...UserFields
  }
  user2: user(id: 2) {
    ...UserFields
  }
}
```

**Description:** Fragment defines reusable field set. Used with ...FragmentName syntax. Reduces duplication in queries.

---

### 17. Nested fragment

```graphql
fragment UserWithPosts on User {
  id
  name
  posts {
    title
    createdAt
  }
}

query {
  user(id: 1) {
    ...UserWithPosts
  }
}
```

**Description:** Nested fragment with relationships. Include posts in fragment definition.

---

### 18. Inline fragment - Union types

```graphql
query {
  search(text: "hello") {
    ... on User {
      name
      email
    }
    ... on Post {
      title
      content
    }
  }
}
```

**Description:** Inline fragment for conditional types. Union/Interface type handling. Different fields per type.

---

## Directives

### 19. @include directive

```graphql
query GetUser($withEmail: Boolean!) {
  user(id: 1) {
    name
    email @include(if: $withEmail)
  }
}
```

**Variables:**
```json
{
  "withEmail": true
}
```

**Description:** @include directive conditionally includes field. Field included only if $withEmail is true.

---

### 20. @skip directive

```graphql
query GetUser($skipPosts: Boolean!) {
  user(id: 1) {
    name
    posts @skip(if: $skipPosts) {
      title
    }
  }
}
```

**Variables:**
```json
{
  "skipPosts": false
}
```

**Description:** @skip directive conditionally excludes field. Field skipped if $skipPosts is true.

---

### 21. Combined directives

```graphql
query GetUser(
  $withEmail: Boolean!
  $withPosts: Boolean!
) {
  user(id: 1) {
    name
    email @include(if: $withEmail)
    posts @include(if: $withPosts) {
      title
    }
  }
}
```

**Variables:**
```json
{
  "withEmail": true,
  "withPosts": false
}
```

**Description:** Combined directives on same query. Multiple conditional fields.

---

## Mutations

### 22. Simple mutation

```graphql
mutation {
  createUser(name: "John", email: "john@test.com") {
    id
    name
    email
  }
}
```

**Description:** Simple mutation with inline arguments. Creates user, returns specified fields.

---

### 23. Mutation with variables

```graphql
mutation CreateUser($name: String!, $email: String!) {
  createUser(name: $name, email: $email) {
    id
    name
    email
    createdAt
  }
}
```

**Variables:**
```json
{
  "name": "Alice",
  "email": "alice@test.com"
}
```

**Description:** Mutation with variables (recommended). Reusable, type-safe mutation.

---

### 24. Mutation with Input Type

```graphql
mutation CreatePost($input: CreatePostInput!) {
  createPost(input: $input) {
    id
    title
    author {
      name
    }
  }
}
```

**Variables:**
```json
{
  "input": {
    "title": "GraphQL Guide",
    "content": "...",
    "authorId": 1
  }
}
```

**Description:** Mutation with Input Object Type. Groups related arguments.

---

### 25. Multiple sequential mutations

```graphql
mutation {
  user1: createUser(name: "A", email: "a@test.com") {
    id
  }
  user2: createUser(name: "B", email: "b@test.com") {
    id
  }
}
```

**Description:** Multiple sequential mutations. Executes in order: user1, then user2. NOT parallel (unlike queries).

---

### 26. Update mutation

```graphql
mutation UpdateUser($id: ID!, $name: String) {
  updateUser(id: $id, name: $name) {
    id
    name
    email
    updatedAt
  }
}
```

**Variables:**
```json
{
  "id": "123",
  "name": "John Updated"
}
```

**Description:** Update mutation with partial data. Only updates provided fields. Email unchanged.

---

### 27. Delete mutation

```graphql
mutation DeletePost($id: ID!) {
  deletePost(id: $id)
}
```

**Variables:**
```json
{
  "id": "456"
}
```

**Response:**
```json
{
  "data": {
    "deletePost": true
  }
}
```

**Description:** Delete mutation returning Boolean. Returns true if deleted, false if not found.

---

## Subscriptions

### 28. Basic subscription

```graphql
subscription {
  postCreated {
    id
    title
    author {
      name
    }
  }
}
```

**Description:** Subscribe to new posts. Server pushes data via WebSocket. Receives updates in real-time.

---

### 29. Subscription with argument

```graphql
subscription OnUserStatusChange($userId: ID!) {
  userStatusChanged(userId: $userId) {
    id
    status
    lastSeen
  }
}
```

**Variables:**
```json
{
  "userId": "123"
}
```

**Description:** Subscription with argument. Only receive updates for specific user.

---

### 30. Chat subscription

```graphql
subscription OnNewMessage($roomId: ID!) {
  messageAdded(roomId: $roomId) {
    id
    text
    sender {
      name
      avatar
    }
    createdAt
  }
}
```

**Variables:**
```json
{
  "roomId": "room-1"
}
```

**Description:** Chat room subscription. Real-time message delivery.

---

## Pagination Queries

### 31. Offset-based pagination

```graphql
query {
  users(limit: 10, offset: 0) {
    id
    name
  }
}
```

**Description:** Offset-based pagination. limit: items per page, offset: skip N items. Page 1: offset=0, Page 2: offset=10.

---

### 32. Pagination with connection

```graphql
query GetUsers($limit: Int!, $offset: Int!) {
  users(limit: $limit, offset: $offset) {
    nodes {
      id
      name
    }
    totalCount
    hasMore
  }
}
```

**Variables:**
```json
{
  "limit": 10,
  "offset": 0
}
```

**Description:** Pagination with connection pattern. Returns metadata about pagination.

---

### 33. Cursor-based pagination (Relay)

```graphql
query GetUsers($first: Int!, $after: String) {
  users(first: $first, after: $after) {
    edges {
      node {
        id
        name
      }
      cursor
    }
    pageInfo {
      hasNextPage
      endCursor
    }
  }
}
```

**Variables:**
```json
{
  "first": 10,
  "after": "cursor123"
}
```

**Description:** Cursor-based pagination (Relay spec). More stable than offset for real-time data.

---

## Filtering & Sorting

### 34. Complex filter

```graphql
query SearchUsers($filter: UserFilter!) {
  users(filter: $filter) {
    id
    name
    age
    email
  }
}
```

**Variables:**
```json
{
  "filter": {
    "name": "John",
    "minAge": 25,
    "maxAge": 40
  }
}
```

**Description:** Complex filter with input type.

---

### 35. Sorting

```graphql
query {
  users(sortBy: NAME_ASC) {
    name
    email
  }
}
```

**Description:** Sorting by field with direction. Enum values: NAME_ASC, NAME_DESC, CREATED_AT_ASC, etc.

---

### 36. Combined filter, sort, pagination

```graphql
query GetPosts(
  $status: PostStatus!
  $sortBy: PostSort!
  $limit: Int!
) {
  posts(
    filter: { status: $status }
    sortBy: $sortBy
    limit: $limit
  ) {
    title
    createdAt
  }
}
```

**Variables:**
```json
{
  "status": "PUBLISHED",
  "sortBy": "CREATED_AT_DESC",
  "limit": 20
}
```

**Description:** Combined filter, sort, and pagination.

---

## Introspection Queries

### 37. Get all types

```graphql
query {
  __schema {
    types {
      name
      kind
    }
  }
}
```

**Description:** Get all types in schema. Returns list of all GraphQL types including scalars, objects, enums.

---

### 38. Get type details

```graphql
query {
  __type(name: "User") {
    name
    fields {
      name
      type {
        name
        kind
      }
    }
  }
}
```

**Description:** Get details of specific type. Returns all fields, their types. Useful for auto-documentation.

---

### 39. Get all queries

```graphql
query {
  __schema {
    queryType {
      fields {
        name
        description
        args {
          name
          type {
            name
          }
        }
      }
    }
  }
}
```

**Description:** Get all available queries. Lists root query fields. Shows API capabilities.

---

## Advanced Patterns

### 40. Batching multiple operations

```graphql
query {
  user1: user(id: 1) { name }
  user2: user(id: 2) { name }
  user3: user(id: 3) { name }
  allPosts { title }
  postCount
}
```

**Description:** Batching multiple operations. Single HTTP request. Reduces network overhead. Response has all results.

---

### 41. Deep nested query

```graphql
query GetUserData($userId: ID!) {
  user(id: $userId) {
    name
    posts {
      title
      comments {
        text
        author {
          name
          email
        }
      }
    }
    followers {
      name
    }
  }
}
```

**Variables:**
```json
{
  "userId": "1"
}
```

**Description:** Query with multiple nested levels. Demonstrates deep data fetching. User → Posts → Comments → User (4 levels deep).

---

## Quick Reference Summary

### GraphQL Query Components

| Component | Description | Example |
|-----------|-------------|---------|
| `query` | Read operation (GET) | `query { users { name } }` |
| `mutation` | Write operation (POST/PUT/DELETE) | `mutation { createUser(...) }` |
| `subscription` | Real-time updates (WebSocket) | `subscription { postCreated }` |
| `fragment` | Reusable field selections | `fragment UserFields on User { ... }` |
| `variable` | Dynamic query parameters | `$name: Type!` |
| `alias` | Rename fields | `user1: user(id: 1)` |
| `directive` | Modify execution | `@include`, `@skip` |
| `argument` | Filter/parameters | `id: 123`, `limit: 10` |
| `!` | Required/non-null field | `String!` |
| `[]` | Array/list type | `[User!]!` |
| `...` | Fragment spread operator | `...UserFields` |
| `__schema` | Introspection query prefix | `__schema { types }` |

---

### Type System

| Type | Description | Example |
|------|-------------|---------|
| `Int` | Signed 32-bit integer | `age: Int` |
| `Float` | Signed double-precision float | `price: Float` |
| `String` | UTF-8 character sequence | `name: String!` |
| `Boolean` | true/false | `published: Boolean` |
| `ID` | Unique identifier | `id: ID!` |
| `[Type]` | List/Array | `tags: [String]` |
| `Type!` | Non-null (required) | `email: String!` |
| `[Type!]!` | Non-null array of non-null items | `posts: [Post!]!` |

---

### Common Patterns

#### Query Pattern
```graphql
query QueryName($var: Type!) {
  fieldName(arg: $var) {
    field1
    field2
    nestedField {
      field3
    }
  }
}
```

#### Mutation Pattern
```graphql
mutation MutationName($input: InputType!) {
  mutationName(input: $input) {
    id
    field1
    field2
  }
}
```

#### Subscription Pattern
```graphql
subscription SubscriptionName($arg: Type!) {
  subscriptionName(arg: $arg) {
    id
    field1
    field2
  }
}
```

---

### Best Practices

1. **Always use variables** instead of inline arguments
2. **Name your queries** for better debugging
3. **Request only needed fields** to reduce payload
4. **Use fragments** to avoid duplication
5. **Implement pagination** for large datasets
6. **Handle errors properly** in mutations
7. **Use DataLoader** to solve N+1 problem
8. **Disable introspection** in production
9. **Implement rate limiting** on server
10. **Use persisted queries** for security

---

### HTTP Request Format

**Query via POST:**
```bash
curl -X POST http://localhost:8080/graphql \
  -H "Content-Type: application/json" \
  -d '{
    "query": "query GetUser($id: ID!) { user(id: $id) { name } }",
    "variables": { "id": "123" }
  }'
```

**Response Format:**
```json
{
  "data": {
    "user": {
      "name": "John Doe"
    }
  },
  "errors": []
}
```

---

### Error Response Format

```json
{
  "data": {
    "user": null
  },
  "errors": [
    {
      "message": "User not found",
      "locations": [{ "line": 2, "column": 3 }],
      "path": ["user"],
      "extensions": {
        "code": "NOT_FOUND",
        "userId": "123"
      }
    }
  ]
}
```

---

## Resources

- **Official GraphQL Docs:** https://graphql.org/
- **GraphQL Spec:** https://spec.graphql.org/
- **Spring for GraphQL:** https://spring.io/projects/spring-graphql
- **GraphiQL:** Interactive GraphQL IDE
- **Apollo Client:** Popular GraphQL client
- **Relay:** Facebook's GraphQL client

---

**Created by:** Mani Kumar Kathi  
**Repository:** https://github.com/manikumar-kathi-ca/graphql  
**Date:** February 2026
