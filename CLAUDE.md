# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Static contact form (primer nombre, segundo nombre, teléfono). No build step, package manager, linter or tests: open `index.html` directly in a browser. There is no backend; the submit handler only echoes the entered data into `#resultado`.

## Structure

- `index.html` — markup plus an inline `<script>` with the submit handler. Links `styles.css`.
- `styles.css` — all styling. Placeholder colors are set per field by id (`#telefono` is darker than `#primerNombre`/`#segundoNombre` on purpose).

## Conventions

- UI text is in Spanish; keep new labels/messages in Spanish.
- Validation is native HTML only: `required` on primer nombre and teléfono, and `pattern="[0-9]{7,10}"` on teléfono. Segundo nombre is optional. The JS assumes validation already passed (it runs after the browser's check) and uses `.textContent`, not `.innerHTML`, to render user input.
- Files are formatted Prettier-style (2-space indent, double quotes in JS); the user edits them in VS Code.
