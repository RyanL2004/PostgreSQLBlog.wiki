# All Prisma Methods

## Create Operations

- **.create**  
  Inserts a single record into the database.

- **.createMany**  
  Inserts multiple records in one go (note: not all databases support returning created records).

---

## Read Operations

- **.findUnique**  
  Retrieves one record based on a unique field (e.g., id or a unique email).

- **.findFirst**  
  Returns the first record that matches a given filter.

- **.findMany**  
  Retrieves all records that match the provided filters.

---

## Update Operations

- **.update**  
  Updates a single record identified by unique criteria.

- **.updateMany**  
  Updates multiple records that meet specified conditions.

---

## Delete Operations

- **.delete**  
  Deletes a single record identified by unique criteria.

- **.deleteMany**  
  Deletes multiple records based on a filter.

---

## Advanced/Combined Operations

- **.upsert**  
  “Update or insert” – updates a record if it exists; otherwise, creates a new one.

- **.count**  
  Returns the number of records that match a given filter.

- **.aggregate**  
  Performs aggregation operations (e.g., sum, average, min, max) on records.

- **.groupBy**  
  Groups records by one or more fields and applies aggregate functions on each group.

---

## Raw & Transaction Operations

- **.executeRaw**  
  Executes raw SQL commands (useful for operations not supported directly by Prisma).

- **.queryRaw**  
  Executes raw SQL queries and returns the result set.

- **.$transaction**  
  Runs multiple operations within a single transaction to ensure atomicity.
