# Filtering on Related Records: "every", "some", and "none"

When filtering on related records in Prisma, you can use the following keywords:

- **every**  
  *Meaning:* All related records must match the specified condition.  
  **Example:**
  ```js
  where: {
    posts: {
      every: {
        published: true
      }
    }
  }
  ```
  This returns records where every related post is published.

- **some**  
  *Meaning:* At least one related record must match the specified condition.  
  **Example:**
  ```js
  where: {
    posts: {
      some: {
        published: true
      }
    }
  }
  ```
  This returns records where there is at least one published related post.

- **none**  
  *Meaning:* No related records should match the specified condition.  
  **Example:**
  ```js
  where: {
    posts: {
      none: {
        published: true
      }
    }
  }
  ```
  This returns records where none of the related posts is published.



- **is** & **isNot**

  *Meaning:* The `is` operator is used in relation filters to check for a specific condition on a related record, or to verify whether a related record 
  exists (or is null).
  **Examples:**

1. **Filter for a related record with a condition:**
   ```js
   where: {
     userPreference: {
       is: { emailUpdates: true }
     }
   }
   ```
   This returns users who have a related UserPreference record where `emailUpdates` is `true`.

2. **Filter for absence of a related record:**
   ```js
   where: {
     userPreference: {
       is: null
     }
   }
   ```
   This returns users who do not have an associated UserPreference record.

