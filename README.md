# Markdown Renderer

This project renders a markdown file (input.md) to HTML using marked.js and highlights code blocks with highlight.js.

## Requirements

*   Loads input.md and renders it inside the #markdown-output div.
*   Uses marked.js for markdown parsing.
*   Uses highlight.js for code block highlighting.
*   Uses Bootstrap for basic styling and layout.

## How to Run

1.  Save the provided `index.html` file.
2.  Create a file named `input.md` in the same directory.
3.  Open `index.html` in your web browser.

## Dependencies

*   marked.js (CDN)
*   highlight.js (CDN)
*   Bootstrap 5 (CDN)

## Notes

*   The `input.md` file should contain the markdown content.
*   Error handling is included to display an error message if the markdown file cannot be loaded or rendered.
*   Code blocks are automatically highlighted after rendering.
