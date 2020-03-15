# This is the development of the backend, the database which will hold the users details.

## Version 1

The first draft of the database contains two tables the USER table and the LOAN table, the user table stores all the details about the user like name, email and password and the loan table stores the details of the loan the user has took out including its name and author and the dates of the loan.

` CREATE TABLE User (
	user_ID INT NOT NULL,
	first_name VARCHAR(30),
	last_name VARCHAR(30),
	email VARCHAR(50),
	password VARCHAR(50) NOT NULL,
	PRIMARY KEY(user_ID)

) `

`CREATE TABLE Loan(
	loan_ID INT NOT NULL,
	book_name VARCHAR(50),
	author VARCHAR(50),
	date_loaned DATE,
	date_due DATE,
	user_ID INT NOT NULL,
	PRIMARY KEY(loan_ID)
	FOREIGN KEY(user_ID) REFERENCES User(user_ID)
)`