# Library SQL Task (MySQL)


Part 1: Table Setup

Create a database library_db and the following tables with appropriate relationships:

authors (id, name, country)

books (id, title, published_year, author_id, price)

members (id, full_name, join_date)

borrowings (id, book_id, member_id, borrow_date, return_date)

The goal is to store information about authors, books, members, and borrowing activity.


========================================================================


Part 2: SQL Challenges

Answer the following practical questions using SQL:

- List all books along with the author’s name.

- Find all books published after 2015 and order them by year.

- Show the first 5 members who joined the library.

- List all borrowings including: member name, book title, and borrow date.

- List books that have never been borrowed.

- For each author, count how many books they have written.

- Calculate the average price of books per author.

- Find the year with the most published books.

- Find the top 3 members who borrowed the most books.

- Retrieve books along with the names of all members who borrowed them, if any.

- Return the 6th to 10th books ordered by title, along with the author name.

- Find members who have borrowed books from more than 2 different authors.

- Find books borrowed but not yet returned, along with member name and borrow date.


========================================================================

Mock Data


Authors
| ID | Name               | Country |
| -- | ------------------ | ------- |
| 1  | J.K. Rowling       | UK      |
| 2  | George R.R. Martin | USA     |
| 3  | Haruki Murakami    | Japan   |
| 4  | Agatha Christie    | UK      |


Books
| ID | Title                                    | Year | Author ID | Price |
| -- | ---------------------------------------- | ---- | --------- | ----- |
| 1  | Harry Potter and the Philosopher's Stone | 1997 | 1         | 20.0  |
| 2  | Harry Potter and the Chamber of Secrets  | 1998 | 1         | 22.5  |
| 3  | A Game of Thrones                        | 1996 | 2         | 25.0  |
| 4  | A Clash of Kings                         | 1998 | 2         | 27.5  |
| 5  | Kafka on the Shore                       | 2002 | 3         | 18.0  |
| 6  | Norwegian Wood                           | 1987 | 3         | 15.0  |
| 7  | Murder on the Orient Express             | 1934 | 4         | 12.0  |
| 8  | And Then There Were None                 | 1939 | 4         | 14.0  |



Members
| ID | Full Name     | Join Date  |
| -- | ------------- | ---------- |
| 1  | Alice Johnson | 2023-01-10 |
| 2  | Bob Smith     | 2023-02-15 |
| 3  | Charlie Brown | 2023-03-20 |
| 4  | Diana Prince  | 2023-04-05 |
| 5  | Ethan Hunt    | 2023-05-12 |


Borrowings

| ID | Book ID | Member ID | Borrow Date | Return Date |
| -- | ------- | --------- | ----------- | ----------- |
| 1  | 1       | 1         | 2023-06-01  | 2023-06-15  |
| 2  | 2       | 1         | 2023-06-20  | NULL        |
| 3  | 3       | 2         | 2023-06-05  | 2023-06-25  |
| 4  | 4       | 3         | 2023-06-10  | NULL        |
| 5  | 5       | 3         | 2023-06-15  | 2023-06-30  |
| 6  | 7       | 4         | 2023-07-01  | NULL        |


