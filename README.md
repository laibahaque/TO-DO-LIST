# To-Do List

A lightweight browser-based to-do list for creating tasks with a title, description, priority, and category. Tasks are saved in the browser and can be viewed by filtering them by priority.

## Features

- Add a task with a required title and optional description and category.
- Assign each task a low, medium, or high priority (low is selected by default).
- Filter saved tasks by priority, or show all tasks, in a modal.
- Keep tasks between visits using the browser's `localStorage`.

## Technologies

- HTML
- CSS
- JavaScript (ES6 classes and browser DOM APIs)
- Browser `localStorage` for persistence

## Getting started

### Requirements

A modern web browser with JavaScript and `localStorage` enabled. No package manager, dependencies, build step, or backend is required.

### Run locally

1. Clone the repository:

   ```bash
   git clone https://github.com/laibahaque/TO-DO-LIST.git
   ```

2. Open the project folder and launch `index.html` in your browser. You can open the file directly; the project does not require a development server.

## Usage

1. Enter a task title. A title is required.
2. Optionally add a description and category, and select a priority.
3. Select **Add Task**. The app saves the task and confirms that it was added.
4. Choose **All**, **Low**, **Medium**, or **High** under **Filter Tasks** to view matching tasks in the modal.
5. Close the modal with the **×** control.

Tasks are stored only in the current browser's local storage. They are not synchronized between browsers or devices. The current interface supports adding and filtering tasks; it does not provide controls to edit or delete them.

## Project structure

```text
TO-DO-LIST/
├── index.html       # Page markup, task form, priority filters, and modal
├── Css/
│   └── styles.css   # Layout, form, filter, and modal styling
├── Js/
│   └── app.js       # Task model, local storage, add-task and filtering behavior
└── README.md        # Project documentation
```

## Dependencies

There are no third-party runtime dependencies. The page loads `Css/styles.css` and `Js/app.js` directly from `index.html`.

## Deployment

The repository contains a static HTML, CSS, and JavaScript app with no build or server configuration. It can be served as static files by a static hosting provider; no deployment configuration is included in this repository.
