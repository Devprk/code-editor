# Running Code Editor

An interactive, browser-based code editor animation. Type or paste code
into the editor and click **RUN CODE** to watch the non-whitespace
characters come to life as animated characters on the screen.

> **Note:** This project currently visualizes the characters in the
> editor. It does not compile or execute C++, JavaScript, or any other
> programming language.

## Features

-   Editable code area powered by
    [CodeJar](https://github.com/antonmedv/codejar).
-   Syntax highlighting powered by [Prism.js](https://prismjs.com/).
-   Full-screen canvas animation for the characters in the editor.
-   **RUN CODE** starts the animation.
-   **Back to Code** returns to the editor.
-   **Spawn Bug** adds an animated bug that chases the moving
    characters.
-   Responsive canvas that adjusts when the browser window is resized.
-   LinkedIn profile link in the footer.

## Technologies Used

-   HTML5
-   CSS3
-   JavaScript (ES modules)
-   HTML Canvas API
-   CodeJar
-   Prism.js

## Getting Started

### Requirements

-   A modern web browser.
-   An internet connection, because CodeJar, Prism.js, and the Google
    Fonts stylesheet are loaded from CDNs.

### Run Locally

1.  Clone or download this repository.
2.  Open the project folder.
3.  Open the HTML file in a modern browser.

If your browser blocks JavaScript modules when opening the file
directly, start a local server from the project folder:

``` bash
python -m http.server 8000
```

Then visit:

``` text
http://localhost:8000
```

## How to Use

1.  Open the page in your browser.
2.  Edit or paste text in the code editor.
3.  Click **RUN CODE**.
4.  Watch the characters animate around the screen.
5.  Click **Spawn Bug** to add a bug to the animation.
6.  Click **Back to Code** to return to the editor and try again.

## Project Structure

``` text
.
├── index.html
└── README.md
```

The main HTML file contains the page markup, styles, editor setup,
canvas animation, and interaction logic.

## Configuration Notes

-   The current Prism highlighter is configured for JavaScript.
-   The sample editor content contains a small C++ example, but the
    application does not run that C++ code.
-   The animation uses the text currently present in the editor; it is a
    visual effect rather than a code execution environment.

## Author

**Prashant Kumar**

-   LinkedIn: [Prashant
    Kumar](https://www.linkedin.com/in/prashant-kumar-97873624a/)
-   GitHub: [Devprk](https://github.com/Devprk)

## License

No license information is specified yet. Add a `LICENSE` file if you
want others to use, modify, or distribute this project under explicit
terms.
