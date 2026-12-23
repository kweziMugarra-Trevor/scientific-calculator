# Scientific Calculator

A browser-based scientific calculator implemented as a single self-contained HTML file with embedded CSS and JavaScript. It has no build step or package installation requirement.

## Features

- Basic arithmetic: addition, subtraction, multiplication, division, powers, parentheses, percentages, and unary signs.
- Scientific functions: `sin`, `cos`, `tan`, inverse trigonometric functions, hyperbolic functions, `sqrt`, `cbrt`, base-10 `log`, natural `ln`, `exp`, and `abs`.
- Degree/radian mode for trigonometric functions; inverse trigonometric results follow the selected angle mode.
- Factorials for integers from 0 through 170.
- Constants `pi` and `e`, and `Ans` for the last calculated result.
- Memory controls (`MC`, `MR`, `M+`, `M−`), keyboard input, a live expression preview, and calculation history (up to 20 entries).
- Responsive layout for desktop and smaller screens.

## Run locally

1. Clone the repository:

   ```bash
   git clone https://github.com/kweziMugarra-Trevor/scientific-calculator.git
   cd scientific-calculator
   ```

2. Open `index.html` in a modern browser. No server, dependencies, or build tools are required for calculator use. Because it is a static page, it can also be served from GitHub Pages or another static host.
3. Enter an expression with the on-screen keys or in the expression field. Press **=** or Enter to calculate; use **AC** to clear and **DEL** to delete. Select **DEG/RAD** to change angle mode. Use **Clear** in the history panel to clear its current entries.

## Expression and history notes

- The evaluator parses a restricted calculator expression grammar; it does not run the entered text as JavaScript. Use function calls such as `sin(30)` and parentheses for function arguments.
- Factorials require whole numbers from 0 to 170. Invalid or non-finite results display an error.
- History and memory are held in page memory and are not saved across reloads. History is limited to the most recent 20 calculations.

## Optional analytics and privacy

The page includes an optional Google Analytics consent choice. Analytics does not start unless the visitor accepts; after acceptance, the page loads the Google Analytics script and may send visit, device, browser, and approximate-location information to Google. The analytics code does not send calculator expressions. The choice is stored in browser `localStorage` when available, and the privacy-choice button can reopen the prompt. Declining disables analytics and clears matching Google Analytics cookies for the current site where possible. If you need a fully offline/no-network page, decline analytics and ensure no prior consent is stored; the calculator itself does not need an internet connection.

## Repository contents

- `index.html` — calculator interface, styles, expression parser, calculator logic, history, memory controls, and analytics-consent code.
- `README.md` — project documentation.

## Development notes

The calculator's expression tokenizer/parser and arithmetic logic are in the inline script in `index.html`. The project has no external runtime dependencies or automated test suite in the repository.
