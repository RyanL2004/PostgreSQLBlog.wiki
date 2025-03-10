# Cheat Sheet for Query & Mutation Options

This cheat sheet provides an overview of the parameters you can use along the methods for querying and mutating data.

---

## Query Options (for reading data)

- **where**  
  Filters records based on conditions.  
  **Example:**
  ```js
  where: { email: 'test@example.com' }
  ```

- **orderBy**  
  Specifies the sort order for the results.  
  **Example:**
  ```js
  orderBy: { createdAt: 'desc' }
  ```

- **select**  
  Selects a subset of fields to return from a query.  
  **Example:**
  ```js
  select: { name: true, email: true }
  ```

- **include**  
  Includes related/nested records (relations) in the result.  
  **Example:**
  ```js
  include: { posts: true }
  ```

- **skip**  
  Skips a specified number of records (useful for pagination).  
  **Example:**
  ```js
  skip: 10
  ```

- **take**  
  Limits the number of records returned (similar to SQL LIMIT).  
  **Example:**
  ```js
  take: 5
  ```

- **cursor**  
  Sets a starting point for pagination based on a specific record.  
  **Example:**
  ```js
  cursor: { id: 'some-uuid' }
  ```

- **distinct**  
  Returns unique records based on one or more fields.  
  **Example:**
  ```js
  distinct: ['email']
  ```

- **_count, _avg, _sum, _min, _max**  
  Aggregation options used with `.aggregate()` or `groupBy` to calculate summaries.  
  **Example:**
  ```js
  _sum: { age: true }
  ```

---

## Mutation Options (for creating/updating data)

- **data**  
  Holds the data you want to insert or update.  
  **Example for create:**
  ```js
  data: { name: "Alice", email: "alice@example.com" }
  ```

- **update**  
  Specifies which fields to update and their new values in an update operation.  
  **Example:**
  ```js
  update: { name: "Alice Updated" }
  ```

- **create (in nested mutations)**  
  Used for nested creates (like creating related records as part of a mutation).  
  **Example:**
  ```js
  data: {
    name: "Bob",
    userPreference: { create: { emailUpdates: true } }
  }
  ```

- **upsert**  
  Combines update and create; if the record exists, update it; otherwise, create it.  
  **Example:**
  ```js
  upsert: {
    where: { email: "bob@example.com" },
    update: { name: "Bob Updated" },
    create: { name: "Bob", email: "bob@example.com" }
  }
  ```

---

## Other Useful Options

- **include (nested)**  
  You can nest select/include options in related fields to fetch deep relations.  
  **Example:**
  ```js
  include: {
    posts: {
      select: { title: true, createdAt: true }
    }
  }
  ```

- **having (used with groupBy)**  
  Filters grouped results based on aggregate values.  
  **Example:**
  ```js
  having: { _count: { posts: { gt: 5 } } }
  ```

- **groupBy**  
  Groups records by one or more fields and applies aggregate functions.  
  **Example:**
  ```js
  groupBy: {
    by: ['role'],
    _count: { role: true }
  }
  ```
