# Spring Boot GraphQL Annotations - Quick Reference

Complete guide to Spring Boot GraphQL annotations with examples.

---

## Table of Contents
1. [Query Mapping Annotations](#query-mapping-annotations)
2. [Mutation Mapping Annotations](#mutation-mapping-annotations)
3. [Subscription Mapping Annotations](#subscription-mapping-annotations)
4. [Schema Mapping Annotations](#schema-mapping-annotations)
5. [Argument Annotations](#argument-annotations)
6. [Context Annotations](#context-annotations)
7. [Batch Mapping Annotations](#batch-mapping-annotations)
8. [Configuration Annotations](#configuration-annotations)

---

## Query Mapping Annotations

### @QueryMapping

Maps a method to a GraphQL query field.

**Basic Usage:**
```java
@Controller
public class UserController {
    
    @QueryMapping
    public List<User> users() {
        return userRepository.findAll();
    }
}
```

**Schema:**
```graphql
type Query {
  users: [User!]!
}
```

---

**With Custom Name:**
```java
@QueryMapping(name = "allUsers")
public List<User> getUsers() {
    return userRepository.findAll();
}
```

**Schema:**
```graphql
type Query {
  allUsers: [User!]!
}
```

---

**With Arguments:**
```java
@QueryMapping
public User user(@Argument Long id) {
    return userRepository.findById(id)
        .orElseThrow(() -> new RuntimeException("User not found"));
}
```

**Schema:**
```graphql
type Query {
  user(id: ID!): User
}
```

---

## Mutation Mapping Annotations

### @MutationMapping

Maps a method to a GraphQL mutation field.

**Create Operation:**
```java
@MutationMapping
public User createUser(@Argument String name, @Argument String email) {
    User user = User.builder()
        .name(name)
        .email(email)
        .build();
    return userRepository.save(user);
}
```

**Schema:**
```graphql
type Mutation {
  createUser(name: String!, email: String!): User!
}
```

---

**Update Operation:**
```java
@MutationMapping
public User updateUser(@Argument Long id, @Argument String name) {
    User user = userRepository.findById(id)
        .orElseThrow(() -> new RuntimeException("User not found"));
    
    if (name != null) {
        user.setName(name);
    }
    
    return userRepository.save(user);
}
```

**Schema:**
```graphql
type Mutation {
  updateUser(id: ID!, name: String): User!
}
```

---

**Delete Operation:**
```java
@MutationMapping
public Boolean deleteUser(@Argument Long id) {
    if (!userRepository.existsById(id)) {
        return false;
    }
    userRepository.deleteById(id);
    return true;
}
```

**Schema:**
```graphql
type Mutation {
  deleteUser(id: ID!): Boolean!
}
```

---

**With Input Type:**
```java
@MutationMapping
public Post createPost(@Argument CreatePostInput input) {
    User author = userRepository.findById(input.getAuthorId())
        .orElseThrow(() -> new RuntimeException("Author not found"));
    
    Post post = Post.builder()
        .title(input.getTitle())
        .content(input.getContent())
        .author(author)
        .build();
    
    return postRepository.save(post);
}
```

**Schema:**
```graphql
input CreatePostInput {
  title: String!
  content: String!
  authorId: ID!
}

type Mutation {
  createPost(input: CreatePostInput!): Post!
}
```

---

## Subscription Mapping Annotations

### @SubscriptionMapping

Maps a method to a GraphQL subscription field.

**Basic Subscription:**
```java
@SubscriptionMapping
public Flux<Post> postCreated() {
    return postPublisher.asFlux();
}
```

**Schema:**
```graphql
type Subscription {
  postCreated: Post!
}
```

---

**With Argument:**
```java
@SubscriptionMapping
public Flux<Message> messageAdded(@Argument String roomId) {
    return messageSink.asFlux()
        .filter(msg -> msg.getRoomId().equals(roomId));
}
```

**Schema:**
```graphql
type Subscription {
  messageAdded(roomId: ID!): Message!
}
```

---

**Complete Example with Publisher:**
```java
@Controller
public class SubscriptionController {
    
    private final Sinks.Many<Post> postSink = 
        Sinks.many().multicast().onBackpressureBuffer();
    
    @SubscriptionMapping
    public Flux<Post> postCreated() {
        return postSink.asFlux();
    }
    
    // Publish from mutation
    @MutationMapping
    public Post createPost(@Argument CreatePostInput input) {
        Post post = postRepository.save(createPostFrom(input));
        postSink.tryEmitNext(post);
        return post;
    }
}
```

---

## Schema Mapping Annotations

### @SchemaMapping

Maps a method to resolve a field on a specific GraphQL type.

**Resolve Nested Field:**
```java
@SchemaMapping(typeName = "User", field = "posts")
public List<Post> userPosts(User user) {
    return postRepository.findByAuthorId(user.getId());
}
```

**Schema:**
```graphql
type User {
  id: ID!
  name: String!
  posts: [Post!]!
}
```

---

**Short Form (type name inferred from parameter):**
```java
@SchemaMapping
public List<Post> posts(User user) {
    return postRepository.findByAuthorId(user.getId());
}
```

---

**With DataLoader (N+1 solution):**
```java
@SchemaMapping
public CompletableFuture<List<Post>> posts(
        User user, 
        DataLoader<Long, List<Post>> postsLoader) {
    return postsLoader.load(user.getId());
}
```

---

**Multiple Resolvers:**
```java
@Controller
public class FieldResolver {
    
    @SchemaMapping(typeName = "User", field = "posts")
    public List<Post> userPosts(User user) {
        return postRepository.findByAuthorId(user.getId());
    }
    
    @SchemaMapping(typeName = "User", field = "comments")
    public List<Comment> userComments(User user) {
        return commentRepository.findByUserId(user.getId());
    }
    
    @SchemaMapping(typeName = "Post", field = "comments")
    public List<Comment> postComments(Post post) {
        return commentRepository.findByPostId(post.getId());
    }
}
```

---

## Argument Annotations

### @Argument

Extracts a GraphQL argument value.

**Single Argument:**
```java
@QueryMapping
public User user(@Argument Long id) {
    return userRepository.findById(id).orElse(null);
}
```

---

**Multiple Arguments:**
```java
@QueryMapping
public List<User> users(
        @Argument Integer limit,
        @Argument Integer offset) {
    
    return userRepository.findAll(
        PageRequest.of(offset, limit)
    ).getContent();
}
```

---

**Custom Argument Name:**
```java
@QueryMapping
public User user(@Argument(name = "userId") Long id) {
    return userRepository.findById(id).orElse(null);
}
```

**Schema:**
```graphql
type Query {
  user(userId: ID!): User
}
```

---

**With Default Value:**
```java
@QueryMapping
public List<User> users(
        @Argument(name = "limit") @DefaultValue("10") Integer limit,
        @Argument(name = "offset") @DefaultValue("0") Integer offset) {
    
    return userRepository.findAll(
        PageRequest.of(offset, limit)
    ).getContent();
}
```

---

**Input Object:**
```java
@MutationMapping
public User createUser(@Argument CreateUserInput input) {
    User user = User.builder()
        .name(input.getName())
        .email(input.getEmail())
        .age(input.getAge())
        .build();
    
    return userRepository.save(user);
}
```

---

### @Arguments

Binds all arguments to a map or object.

**As Map:**
```java
@QueryMapping
public List<User> searchUsers(@Arguments Map<String, Object> args) {
    String name = (String) args.get("name");
    Integer minAge = (Integer) args.get("minAge");
    
    // Build query dynamically
    return userRepository.search(name, minAge);
}
```

---

**As Object:**
```java
public class UserFilter {
    private String name;
    private Integer minAge;
    private Integer maxAge;
    // getters/setters
}

@QueryMapping
public List<User> searchUsers(@Arguments UserFilter filter) {
    return userRepository.search(filter);
}
```

---

## Context Annotations

### @ContextValue

Extracts a value from the GraphQL context.

**Setup Context:**
```java
@Component
public class GraphQLContextBuilder implements GraphQlContextFactory {
    
    @Override
    public GraphQLContext build(HttpServletRequest request) {
        String token = request.getHeader("Authorization");
        User currentUser = authService.validateToken(token);
        
        return GraphQLContext.newContext()
            .value("currentUser", currentUser)
            .build();
    }
}
```

---

**Use in Resolver:**
```java
@QueryMapping
public List<Post> myPosts(@ContextValue User currentUser) {
    return postRepository.findByAuthorId(currentUser.getId());
}
```

---

**With Authentication:**
```java
@MutationMapping
public Post createPost(
        @Argument CreatePostInput input,
        @ContextValue(required = true) User currentUser) {
    
    if (currentUser == null) {
        throw new UnauthorizedException("Not authenticated");
    }
    
    Post post = Post.builder()
        .title(input.getTitle())
        .content(input.getContent())
        .author(currentUser)
        .build();
    
    return postRepository.save(post);
}
```

---

## Batch Mapping Annotations

### @BatchMapping

Batches multiple data fetches into a single operation (solves N+1 problem).

**Basic Batch Mapping:**
```java
@BatchMapping
public Map<User, List<Post>> posts(List<User> users) {
    List<Long> userIds = users.stream()
        .map(User::getId)
        .collect(Collectors.toList());
    
    List<Post> allPosts = postRepository.findByAuthorIdIn(userIds);
    
    return allPosts.stream()
        .collect(Collectors.groupingBy(Post::getAuthor));
}
```

**How it works:**
```graphql
query {
  users {           # Fetches 100 users
    name
    posts {         # @BatchMapping batches 100 queries into 1
      title
    }
  }
}
```

---

**With Type Name:**
```java
@BatchMapping(typeName = "User", field = "posts")
public Map<User, List<Post>> getUserPosts(List<User> users) {
    // Batch load posts for all users
}
```

---

**Return List Instead of Map:**
```java
@BatchMapping
public List<List<Post>> posts(List<User> users) {
    List<Long> userIds = users.stream()
        .map(User::getId)
        .collect(Collectors.toList());
    
    Map<Long, List<Post>> postsByUserId = 
        postRepository.findByAuthorIdIn(userIds)
            .stream()
            .collect(Collectors.groupingBy(
                post -> post.getAuthor().getId()
            ));
    
    // Return in same order as input users
    return users.stream()
        .map(user -> postsByUserId.getOrDefault(
            user.getId(), 
            Collections.emptyList()
        ))
        .collect(Collectors.toList());
}
```

---

## Configuration Annotations

### @Controller

Marks a class as a GraphQL controller.

```java
@Controller
public class UserController {
    
    @QueryMapping
    public List<User> users() {
        return userRepository.findAll();
    }
}
```

---

### @Component

Can also be used for GraphQL controllers.

```java
@Component
public class QueryResolver {
    
    @QueryMapping
    public User user(@Argument Long id) {
        return userRepository.findById(id).orElse(null);
    }
}
```

---

### @Configuration

For GraphQL configuration beans.

```java
@Configuration
public class GraphQLConfig {
    
    @Bean
    public RuntimeWiringConfigurer runtimeWiringConfigurer() {
        return wiringBuilder -> wiringBuilder
            .scalar(ExtendedScalars.DateTime)
            .scalar(ExtendedScalars.Date);
    }
}
```

---

## Complete Example

### Schema Definition

```graphql
type Query {
  users(limit: Int, offset: Int): [User!]!
  user(id: ID!): User
  searchUsers(filter: UserFilter!): [User!]!
}

type Mutation {
  createUser(input: CreateUserInput!): User!
  updateUser(id: ID!, input: UpdateUserInput!): User!
  deleteUser(id: ID!): Boolean!
}

type Subscription {
  userCreated: User!
}

type User {
  id: ID!
  name: String!
  email: String!
  posts: [Post!]!
  comments: [Comment!]!
}

type Post {
  id: ID!
  title: String!
  content: String!
  author: User!
  comments: [Comment!]!
}

input UserFilter {
  name: String
  minAge: Int
  maxAge: Int
}

input CreateUserInput {
  name: String!
  email: String!
  age: Int
}

input UpdateUserInput {
  name: String
  email: String
  age: Int
}
```

---

### Controller Implementation

```java
@Controller
@RequiredArgsConstructor
public class UserController {
    
    private final UserRepository userRepository;
    private final PostRepository postRepository;
    
    // QUERIES
    
    @QueryMapping
    public List<User> users(
            @Argument Integer limit,
            @Argument Integer offset) {
        
        if (limit == null) limit = 10;
        if (offset == null) offset = 0;
        
        return userRepository.findAll(
            PageRequest.of(offset, limit)
        ).getContent();
    }
    
    @QueryMapping
    public User user(@Argument Long id) {
        return userRepository.findById(id)
            .orElseThrow(() -> new RuntimeException("User not found"));
    }
    
    @QueryMapping
    public List<User> searchUsers(@Argument UserFilter filter) {
        return userRepository.search(filter);
    }
    
    // MUTATIONS
    
    @MutationMapping
    public User createUser(@Argument CreateUserInput input) {
        User user = User.builder()
            .name(input.getName())
            .email(input.getEmail())
            .age(input.getAge())
            .build();
        
        return userRepository.save(user);
    }
    
    @MutationMapping
    public User updateUser(
            @Argument Long id,
            @Argument UpdateUserInput input) {
        
        User user = userRepository.findById(id)
            .orElseThrow(() -> new RuntimeException("User not found"));
        
        if (input.getName() != null) {
            user.setName(input.getName());
        }
        if (input.getEmail() != null) {
            user.setEmail(input.getEmail());
        }
        if (input.getAge() != null) {
            user.setAge(input.getAge());
        }
        
        return userRepository.save(user);
    }
    
    @MutationMapping
    public Boolean deleteUser(@Argument Long id) {
        if (!userRepository.existsById(id)) {
            return false;
        }
        userRepository.deleteById(id);
        return true;
    }
    
    // SUBSCRIPTIONS
    
    private final Sinks.Many<User> userSink = 
        Sinks.many().multicast().onBackpressureBuffer();
    
    @SubscriptionMapping
    public Flux<User> userCreated() {
        return userSink.asFlux();
    }
    
    // FIELD RESOLVERS
    
    @BatchMapping
    public Map<User, List<Post>> posts(List<User> users) {
        List<Long> userIds = users.stream()
            .map(User::getId)
            .collect(Collectors.toList());
        
        List<Post> allPosts = postRepository.findByAuthorIdIn(userIds);
        
        return allPosts.stream()
            .collect(Collectors.groupingBy(Post::getAuthor));
    }
}
```

---

## Annotation Summary Table

| Annotation | Purpose | Example |
|------------|---------|---------|
| `@QueryMapping` | Map query field | `@QueryMapping public List<User> users()` |
| `@MutationMapping` | Map mutation field | `@MutationMapping public User createUser(...)` |
| `@SubscriptionMapping` | Map subscription field | `@SubscriptionMapping public Flux<Post> postCreated()` |
| `@SchemaMapping` | Map type field resolver | `@SchemaMapping public List<Post> posts(User user)` |
| `@BatchMapping` | Batch load data | `@BatchMapping public Map<User, List<Post>> posts(...)` |
| `@Argument` | Extract query argument | `@Argument Long id` |
| `@Arguments` | Extract all arguments | `@Arguments Map<String, Object> args` |
| `@ContextValue` | Extract context value | `@ContextValue User currentUser` |
| `@Controller` | Mark GraphQL controller | `@Controller public class UserController` |

---

**Created by:** Mani Kumar Kathi  
**Repository:** https://github.com/manikumar-kathi-ca/graphql  
**Date:** February 2026
