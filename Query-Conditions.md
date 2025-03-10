# Prisma Query Conditions

This cheat sheet provides an overview of the various conditions and parameters you can use in Prisma Client methods for querying, including `where`, `include`, and more.

---

## Where Conditions

The `where` clause supports a variety of operators to filter your records. Here are the common ones:

- **equals**  
  Matches records with an exact value.  
  ```js
  { field: { equals: value } }
  ```

- **not**  
  Matches records that do not have the specified value or meet a nested condition.
  
  ```js
  { field: { not: value } }
  // or
  { field: { not: { equals: value } } }
  ```

- **in**  
  Matches records where the field's value is in the provided array.
  
  ```js
  { field: { in: [value1, value2] } }
  ```

- **notIn**  
  Matches records where the field's value is not in the provided array.
  
  ```js
  { field: { notIn: [value1, value2] } }
  ```

- **lt**  
  Less than.
  
  ```js
  { field: { lt: value } }
  ```

- **lte**  
  Less than or equal to.
  
  ```js
  { field: { lte: value } }
  ```

- **gt**  
  Greater than.
  
  ```js
  { field: { gt: value } }
  ```

- **gte**  
  Greater than or equal to.
  
  ```js
  { field: { gte: value } }
  ```

- **contains**  
  For strings: checks if the field contains a substring. Also works on arrays.
  
  ```js
  { field: { contains: 'substring' } }
  ```

- **startsWith**  
  For strings: checks if the field starts with the given substring.
  
  ```js
  { field: { startsWith: 'prefix' } }
  ```

- **endsWith**  
  For strings: checks if the field ends with the given substring.
  
  ```js
  { field: { endsWith: 'suffix' } }
  ```

- **mode**  
  Used with string filters for case-insensitive matching.
  
  ```js
  { field: { contains: 'text', mode: 'insensitive' } }
  ```

- **AND**  
  Combines multiple conditions; all must be true.
  
  ```js
  { AND: [{ field1: value1 }, { field2: value2 }] }
  ```

- **OR**  
  Combines multiple conditions; at least one must be true.
  
  ```js
  { OR: [{ field1: value1 }, { field2: value2 }] }
  ```

- **NOT**  
  Negates a condition or an array of conditions.
  
  ```js
  { NOT: [{ field: value }] }
  ```
