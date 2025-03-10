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
