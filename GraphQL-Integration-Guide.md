<div align="center">

![StudentAppBackend Banner](https://raw.githubusercontent.com/rajeshm20/StudentAppBackend/main/docs/images/vapor-swift-banner.png)

# GraphQL Integration & Developer Guide

</div>

---

## 1. Overview

StudentAppBackend provides a typed, schema-driven GraphQL API exposed at `POST /graphql`, built using **Graphiti** and the Swift **GraphQL** reference implementation.

### Design Principles
1. **Zero Authorization Drift**: GraphQL resolvers execute the exact same `AuthorizationService` rules as REST endpoints. No operation in GraphQL bypasses RBAC or authentication barriers.
2. **Type Safety**: Swift structs represent input arguments, return objects, and error types without dynamic dictionary parsing.
3. **Interactive Developer Playground**: An embedded GraphiQL UI is available during development at `GET /graphiql`.

---

## 2. Step-by-Step Schema Implementation

### 1. Schema Registration (`GraphQLAPI.swift`)

The schema defines all types, queries, and mutations using Graphiti's declarative Swift DSL:

```swift
final class StudentGraphQLAPI: SchemaBuilder<GraphQLResolver, Request> {
    init() throws {
        super.init()
        
        // Register Types
        try self.register(type: Student.Public.self)
        try self.register(type: AuthPayload.self)
        
        // Register Queries
        try self.query {
            Field("students", at: GraphQLResolver.students)
            Field("student", at: GraphQLResolver.student) {
                Argument("id", at: \.id)
            }
        }
        
        // Register Mutations
        try self.mutation {
            Field("signupStudent", at: GraphQLResolver.signupStudent) {
                Argument("input", at: \.input)
            }
            Field("signup", at: GraphQLResolver.signup) {
                Argument("input", at: \.input)
            }
            Field("login", at: GraphQLResolver.login) {
                Argument("input", at: \.input)
            }
            Field("updateStudent", at: GraphQLResolver.updateStudent) {
                Argument("input", at: \.input)
            }
        }
    }
}
```

---

## 3. Query Reference

### `students: [Student]`

Retrieves student records scoped by the caller's role.
- **Authentication**: Requires `Authorization: Bearer <JWT>` header.
- **Scoping Behavior**:
  - `admin` / `principal` / `teacher`: Returns all student records.
  - `student`: Returns an array containing **only** their own profile record.

#### Example Query
```graphql
query GetAllAccessibleStudents {
  students {
    id
    name
    email
    role
    status
    phoneNumber
    dob
  }
}
```

#### cURL Request
```bash
curl -X POST http://localhost:8080/graphql \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <YOUR_JWT_TOKEN>" \
  -d '{
    "query": "{ students { id name email role } }"
  }'
```

---

### `student(id: UUID!): Student`

Retrieves a single student profile by ID with strict IDOR prevention.
- **Authentication**: Requires `Authorization: Bearer <JWT>` header.
- **Authorization**: Returns `403 Forbidden` if a student attempts to query a foreign ID.

#### Example Query
```graphql
query GetStudentById($id: UUID!) {
  student(id: $id) {
    id
    name
    email
    role
    status
  }
}
```

---

## 4. Mutation Reference

### `signupStudent(input: StudentGraphQLSignupInput!): Student`

Registers a new student account using the new canonical fields.
- Role is forced to `student` server-side.
- Normalizes country code and contact number.

#### Example Mutation
```graphql
mutation RegisterStudent($input: StudentGraphQLSignupInput!) {
  signupStudent(input: $input) {
    id
    name
    email
    role
    status
  }
}
```

#### Variables Payload
```json
{
  "input": {
    "firstName": "Jane",
    "lastName": "Doe",
    "email": "jane.doe@example.com",
    "password": "Password123!",
    "confirmPassword": "Password123!",
    "countryCode": "+1",
    "contactNumber": "5559876543"
  }
}
```

---

### `login(input: StudentGraphQLLoginInput!): AuthPayload`

Authenticates credentials and returns a signed JWT alongside public user details.

#### Example Mutation
```graphql
mutation AuthenticateUser($input: StudentGraphQLLoginInput!) {
  login(input: $input) {
    token
    user {
      id
      name
      email
      role
    }
  }
}
```

---

## 5. GraphiQL Playground

During local development and testing, an embedded GraphiQL interface is served at:
`http://localhost:8080/graphiql`

### Production Security Safeguard
In accordance with production hardening standards, `GET /graphiql` is **automatically disabled** when `app.environment == .production` or when `ENABLE_GRAPHIQL=false` is configured in `.env`.
