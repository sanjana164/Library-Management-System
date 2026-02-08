# library-management-system

This is a Library Management API backend for the management of users and books.

---

## Routes and Endpoints

---

## /users

- **GET** → Get the list of all users in the system  
- **POST** → Create / Register a new user

---

## /users/{id}

- **GET** → Get a user by their ID  
- **PUT** → Update a user by their ID  
- **DELETE** → Delete a user by their ID  
  - Check if the user still has an issued book  
  - Check if there is any fine / penalty to be collected

---

## /users/subscription-details/{id}

- **GET** → Get a user’s subscription details by their ID  
  - Date of subscription  
  - Valid till  
  - Fine (if any)

---

## /books

- **GET** → Get all the books in the system  
- **POST** → Add a new book to the system

---

## /books/{id}

- **GET** → Get a book by its ID  
- **PUT** → Update a book by its ID

---

## /books/issued

- **GET** → Get all the issued books

---

## /books/issued/withFine

- **GET** → Get all issued books along with their fine amount

---

## Subscription Types

- **Basic** (3 months)  
- **Standard** (6 months)  
- **Premium** (12 months)

---

## Fine Rules

- If a user misses the renewal date → **$100 fine**
- If a user misses the subscription → **$100 fine**
- If a user misses both renewal and subscription → **$200 fine**
