# Personal Library Manager

**Name:** [Your full name]
**Section:** [Your section]
**Course:** OOP 1 Final Project

## Description

A desktop app built with Java Swing that lets a user manage a personal collection of books and magazines.

## Features

- View all items in a table (ID, type, title, author/issue, year, genre, status)
- Add a Book or Magazine using a form
- Edit and delete the selected row (delete asks for confirmation)
- Search by title, author, or ID, with a Clear button to show all items again
- Borrow and return items (asks for the borrower's name)
- Input validation: title and author can't be empty, and year must be a whole number from 1450 to the current year
- Double-click a row to see the item's details
- [Add your bonus features here if you do them]

## How to Run

1. Install JDK 17 or newer and IntelliJ IDEA.
2. Clone this repository: `git clone https://github.com/mitchikocampugan310/LibraryManager.git`
3. Open the folder in IntelliJ IDEA.
4. Open `src/com/library/Main.java` and click the green Run button (or press Shift+F10).

## Screenshot

![Running app](docs/screenshot.png)

## UML Class Diagram

![UML class diagram](docs/uml.png)

## Reflection

What was hardest? The hardest the table refresh, validation, Borrow/Return, Git, and the packages mix-up I had at the start.

What did you learn? I learned about using intellJ IDEA is the easiest for writing a code and to do a project. And also I learned about the Github, I was enjoying doing my project and its very simple.

Where you used each OOP principle?
The easiest part for me was the OOP principles, since I just matched each one to a class: abstraction in `LibraryItem`, inheritance in `Book` and `Magazine` extending it, encapsulation through private fields with setters that reject bad values, and polymorphism by calling `getDetails()` through a `LibraryItem`. I also used the `Borrowable` interface to show how different items can follow the same borrowing rules.

For me, I wanted to thank you also for my Prof for being considerate and understandable to his students specially to those whose having difficult on Programming.