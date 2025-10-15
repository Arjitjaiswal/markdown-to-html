# Markdown to HTML Renderer Project

This project provides a simple, single-page web application to render Markdown content (from `input.md`) into formatted HTML using Tailwind CSS for styling and the `marked.js` library for Markdown parsing.

## Features

-   **Markdown Conversion**: Automatically fetches `input.md` and converts its content to HTML.
-   **Responsive Design**: Utilizes Tailwind CSS for a clean, responsive layout that adapts to various screen sizes.
-   **Single-File Application**: All necessary HTML, CSS (via CDN), and JavaScript (via CDN) are contained within `index.html`.
-   **Client-Side Processing**: Markdown parsing is done entirely in the browser, requiring no backend server other than to serve static files.

## Setup and Usage

1.  **Save Files**: Ensure `index.html` and `input.md` are saved in the same directory.
2.  **Open `index.html`**: Simply open `index.html` in your web browser.
3.  **View Content**: The browser will fetch `input.md`, parse its content using `marked.js`, and display the rendered HTML within the page.

## Technologies Used

-   **HTML5**: Structure of the web page.
-   **Tailwind CSS**: Utility-first CSS framework for styling.
-   **Marked.js**: A full-featured Markdown parser and compiler for JavaScript.

## File Structure

```
.|
├── index.html
└── input.md
└── README.md
└── LICENSE
```

## License

This project is open-sourced under the MIT License. See the `LICENSE` file for more details.