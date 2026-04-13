# Short Response: Schema Design and Normalization

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

The table below stores data for a library's checkout system. Identify every normalization rule it violates and describe how you would fix the schema. You do not need to write SQL — describe the tables you would create and why.

| checkout_id | patron_id | patron_name | patron_email     | book_id | book_title                | author_name       | genres                   |
| ----------- | --------- | ----------- | ---------------- | ------- | ------------------------- | ----------------- | ------------------------ |
| 1           | 10        | Maya Patel  | maya@email.com   | 201     | The Left Hand of Darkness | Ursula K. Le Guin | Science Fiction, Fantasy |
| 2           | 11        | Jordan Kim  | jordan@email.com | 202     | Beloved                   | Toni Morrison     | Fiction, Historical      |
| 3           | 10        | Maya Patel  | maya@email.com   | 202     | Beloved                   | Toni Morrison     | Fiction, Historical      |
| 4           | 12        | Sam Torres  | sam@email.com    | 201     | The Left Hand of Darkness | Ursula K. Le Guin | Science Fiction, Fantasy |

**Your answer:**
 This table has a few design issues. The genres column stores multiple values in one cell, which should be separated so each value is stored individually. There is also repeated data like patron info and book info showing up multiple times. To fix this, I would split the data into separate tables like Patrons, Books, Authors, Genres, and a Checkouts table, plus a BookGenres association table.
---

## Question 2

Explain the difference between one-to-many relationships and many-to-many relationships by providing a real world example of each. Then describe how each is represented in a relational database. Use the term "association/bridge" table in your response.

**Your answer:**

---A one-to-many relationship is when one record can connect to many others. For example, one author can write many books, which is handled by putting a foreign key like `author_id` in the books table. A many-to-many relationship is when both sides can have many connections, like books and genres. This is handled using an association/bridge table such as `book_genres` that stores `book_id` and `genre_id`.

## Question 3

What is referential integrity? How does PostgreSQL enforce it, and why does this enforcement determine the order in which you must create — and drop — tables?

**Your answer:**

---Referential integrity means foreign keys must reference a valid row in another table. PostgreSQL enforces this with foreign key constraints, which prevent invalid inserts or deletes. Because of this, parent tables must be created before tables that reference them. When dropping tables, the child tables must be dropped first to avoid breaking those relationships.

## Question 4

Why does an association table need a `UNIQUE (col1, col2)` constraint on its two foreign key columns? What specific problem does this prevent, and why wouldn't making each column individually `UNIQUE` solve it?

**Your answer:**

---An association table needs `UNIQUE` `(col1, col2)` so the same relationship cannot be inserted more than once. For example, it prevents the same `book_id` and `genre_id` pair from appearing multiple times. If each column was individually `UNIQUE`, each value could only appear once in the whole table. That would break the many-to-many relationship because books and genres need to appear multiple times.
