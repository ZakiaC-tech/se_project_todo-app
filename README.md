# Simple Todo App

The Simple Todo App is a web application that allows users to create, manage, and track their daily tasks. Users can add new to-do items, mark them as completed, and delete them as needed, all through a clean and intuitive interface.

**Live demo:** https://zakiac-tech.github.io/se_project_todo-app/

## Functionality

The application renders an initial list of to-do items using JavaScript. Users can:

- Open and close a modal form to add new to-do items
- Create a new to-do by submitting the form or pressing Enter
- Assign an optional due date to each to-do
- Mark to-do items as completed or uncompleted
- Delete existing to-do items
- See unique checkbox/label associations generated for each item

Form validation ensures that required fields are filled out correctly before submission, improving usability and preventing errors.

## Technology

This project was built using:

- **HTML5** for semantic structure
- **CSS (BEM methodology)** for styling and layout
- **JavaScript (ES6)** with classes and modules
- **Object-Oriented Programming (OOP)** principles
- **UUIDs via the browser's built-in `crypto.randomUUID()`** for generating unique IDs for to-do items
- **Git & GitHub** for version control
- **GitHub Pages** for deployment

The project follows best practices for code organization, accessibility, and maintainability.

## How it is built

Built with reusable JavaScript classes and modules. DOM events handle modal open/close, form submission (including the Enter key), completion toggles, and deletion, with generated IDs keeping each checkbox correctly associated with its label. A `Section` class renders the list, a `PopupWithForm` class manages the add-task modal, and a `FormValidator` class handles validation with inline error messages.

## Lessons learned

Practiced structuring a small app with classes instead of loose functions, validating form input before submission, and keeping accessibility in mind through unique checkbox/label associations.

Troubleshooting example: the deployed demo once showed an empty list, a counter stuck on "Showing X out of Y completed," and an Add Todo button that did nothing, even though the app worked locally. The cause was an import casing mismatch — the file is `components/section.js` (lowercase) but it was imported as `Section.js`, which fails on case-sensitive GitHub Pages and stops the whole module from running. A second fragility was importing `uuid` from a CDN; if that outside import fails, the page script fails with it. The fix corrected the import casing and replaced the CDN import with the browser's built-in `crypto.randomUUID()`. The demo was then verified live: all initial todos render, the counter updates, and the modal opens.

## Deployment

This project is deployed on GitHub Pages:

https://zakiac-tech.github.io/se_project_todo-app/
