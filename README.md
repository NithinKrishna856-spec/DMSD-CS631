# City Library Management System

A web app for running a city library: catalog, branch copies, readers, borrowing, reservations and fines. Built with PHP and MySQL as a team project for CS631 (Data Management Systems Design) at NJIT, Spring 2024.

## Features

**Admin**
- Log in with hashed passwords and PHP sessions
- Add, search and list documents
- Add, search, edit and delete document copies, by branch, with shelf position and status
- Add, search, edit and delete readers
- Library insights: top borrowers and most borrowed books (by branch or library-wide), most popular books by year, and average fines per branch

**Reader**
- Search documents by ID or title
- View borrowed documents, fines and reservations by reader ID

## Database design

The schema in `db/library.sql` has 13 tables:

| Area | Tables |
|---|---|
| Catalog | `Document`, `Publisher`, `Person`, `Author`, `Editor`, `JournalVolume`, `JournalIssue` |
| Branches | `Branch`, `Copy` |
| Circulation | `Reader`, `Reservation`, `Borrowing`, `Fine` |

There is also an `admin` table for staff logins. Foreign keys link the tables, and some library rules are enforced in the database itself. For example, reservation times must be before 6 pm, and a return date can't be earlier than the borrow date.

## Run it locally

1. Install [XAMPP](https://www.apachefriends.org/) and start Apache and MySQL.
2. Clone this repo into XAMPP's `htdocs` folder:
   ```
   git clone https://github.com/NithinKrishna856-spec/DMSD-CS631.git
   ```
3. In phpMyAdmin, import `db/library.sql`. It creates the `LibraryManagement` database.
4. Add sample data from `db/insertdata.sql` (see the first limitation below).
5. Open `http://localhost/DMSD-CS631/`.

The connection settings are in `Dbconnection.php` and use XAMPP's defaults.

## My contribution

This was a three-person project. My commits cover reader management (add, search, edit and delete) and book search. The full team is listed in the project report, the `.docx` file in this repo.

## Known limitations

This is coursework, not production software.

- `db/insertdata.sql` needs small corrections before it imports cleanly: a comma is missing between admin rows, some reader IDs don't match a fresh database, and some fines are empty where the schema requires a value.
- Several pages build SQL from form input. They should use prepared statements, as the login page already does.
- A failed login redirects to `admin_login.php`, but the file is named `adminlogin.php`.
