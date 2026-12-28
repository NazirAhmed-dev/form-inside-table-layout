# Form Controls Practice

A responsive HTML and CSS project for practising common web form controls, labels, grouping, and browser-native validation.

## Project overview

This page brings frequently used form elements into one interface. It is intended for learning how HTML controls are structured and how CSS Grid can organise them across desktop and mobile screen sizes.

## Features

- First name, last name, email, and password fields
- Radio buttons grouped in a fieldset
- Language checkboxes
- Website URL input
- Country dropdown
- Date/time, colour, and file inputs
- Required-field and minimum-password-length validation
- Responsive two-column layout that becomes one column on smaller screens
- Submit and reset buttons

## Technologies

- HTML5
- CSS3

## Run locally

1. Clone or download this repository.
2. Keep `form.html` and `styles.css` together in the same directory.
3. Open `form.html` in a modern browser.

No external libraries or build tools are required.

## Project structure

```text
form-inside-table-layout/
├── form.html    # Form structure and controls
├── styles.css   # Responsive layout and form styling
├── form-demo.js # Displays a no-data-submitted demo message
├── README.md
└── LICENSE
```

## Learning concepts

- **Labels:** connect descriptive text with form controls.
- **Input types:** let the browser display appropriate controls and apply basic input validation.
- **Fieldsets and legends:** group related radio buttons and checkboxes.
- **CSS Grid:** creates a structured form layout.
- **Media queries:** adapt the layout to narrower screens.
- **Focus styles:** make the currently focused input easier to identify.
- **Demo JavaScript:** prevents form submission and announces that no data was sent or saved.

## Limitations and privacy

This is a front-end practice interface only. There is no backend, database, account system, or server-side validation. It does not save or process submissions. Do not enter real passwords or sensitive personal information.

## Future improvements

- Add accessible inline validation feedback with JavaScript.
- Add a clear success state for a local demonstration without claiming data was stored.
- Add keyboard and screen-reader checks.
- Connect a backend only as a separate, securely implemented feature.

---

Created by **Nazir Ahmed** while practising HTML and CSS.
