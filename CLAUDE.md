# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a single-file HTML calculator project. The application is a fully self-contained HTML file (`calculator.html`) that implements a functional calculator UI with basic arithmetic operations (addition, subtraction, multiplication, division), decimal support, sign toggling, and a clear button.

## Architecture & Structure

The project consists of:
- **calculator.html**: A single HTML file containing:
  - **HTML**: Calculator UI markup with a display and 16 buttons (0-9, operators, decimal, equals, clear)
  - **CSS**: Embedded styles for a modern gradient background, card-based calculator design with color-coded buttons (numbers, operators, equals, clear)
  - **JavaScript**: Calculator logic with global state management (`currentInput`, `operator`, `previousValue`, `shouldResetDisplay`) and core functions

## State Management

Calculator state is managed via four global variables (lines 149-153):
- **`currentInput`**: The number currently being typed (stored as string, defaults to `'0'`)
- **`operator`**: The pending arithmetic operator (`null` if none), set by `appendOperator()`
- **`previousValue`**: The left operand of the operation (null until first operator is pressed)
- **`shouldResetDisplay`**: Boolean flag that determines whether the next number input should replace (true) or append to (false) the display

The `shouldResetDisplay` flag is the key to handling the display flow: it's set to `true` after operators and equals, ensuring that typing a new number starts fresh rather than appending to the previous result.

## Current Implementation Status

**Incomplete**: The `appendNumber()` function (lines 158-160) is marked with a TODO and needs implementation.

**Complete**: 
- Operators (`appendOperator`): Stores previous value and operator, sets reset flag
- Decimal (`appendDecimal`): Prevents multiple decimals, handles display reset
- Sign toggle (`toggleSign`): Multiplies current input by -1
- Calculate (`calculate`): Performs arithmetic with floating-point rounding (8 decimal places)
- Clear (`clearDisplay`): Resets all state to initial values

## Commands

This project requires no build tools, linters, or test runners:
- **No build step**: The calculator is pure HTML/CSS/JavaScript that runs directly in the browser
- **No external dependencies**: Everything is self-contained in a single file
- **No transpilation or bundling**: Edit `calculator.html` directly and test immediately by refreshing the browser

## Development

**To test**: Open `calculator.html` in any modern web browser. No build tools or server are required.

**To edit**: Modify the HTML file directly. Changes take effect immediately when you refresh the browser.

**Manual testing checklist**:
- Number input: Click 0-9 buttons, verify they appear in the display
- Operations: 5 + 3 = 8, 10 - 2 = 8, 4 × 3 = 12, 8 ÷ 2 = 4
- Decimals: 3.5 + 2.5 = 6, 0.1 + 0.2 ≈ 0.3 (rounding to 8 decimals)
- Chaining: 5 + 3 + 2 = 10 (pressing operator triggers calculation of previous operation)
- Sign toggle: 5, then ±, should show -5
- Clear: After any operation, AC should reset to 0

**Code conventions**:
- Numbers are stored as strings and converted to floats only during calculations
- Display updates happen immediately after state changes via `display.textContent`
- Floating-point precision is managed by rounding to 8 decimal places in `calculate()`
