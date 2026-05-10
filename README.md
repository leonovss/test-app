# Quiz CLI

Interactive command-line quiz game for learning JavaScript, Node.js, and general programming concepts.

## Project Overview

This repository contains a terminal-based quiz application that lets users:

- choose a quiz category
- choose how many questions to answer
- answer multiple-choice questions in the terminal
- see explanations after each question
- review final results and optionally play again

The codebase is built with modern Node.js and ES modules, and it focuses on demonstrating:

- `async/await` and Promises
- file system operations
- terminal user interaction
- classes and OOP concepts
- array methods such as `map`, `filter`, and `slice`
- error handling and modular code organization

## Features

- Category-based quizzes
- Multiple-choice questions
- Answer explanations
- Score/results summary
- Replay flow after finishing a quiz
- Colorized terminal output

## Setup Instructions

### Requirements

- Node.js **18+**
- npm (bundled with Node.js)

### Installation

1. Clone the repository:

```bash
git clone <repository-url>
cd test-app
```

2. Install dependencies:

```bash
npm install
```

> Note: the visible repository snapshot does not show a `node_modules` folder or a full `src/` tree, but the application code imports modules from `./src/`.

### Run the app

```bash
npm start
```

Or run directly:

```bash
node index.js
```

## Usage Examples

After starting the app, you will typically:

1. Choose a category, such as:
   - JavaScript Basics
   - Node.js Fundamentals
   - General Programming

2. Choose how many questions to answer:
   - All questions
   - 3 questions
   - 5 questions

3. Enter the option number for each question.

4. Read the explanation after each answer.

5. View your final results and choose whether to play again.

### Example terminal flow

```text
📚 QUIZ CLI
Test your programming knowledge!

Choose a category:
1) JavaScript Basics
2) Node.js Fundamentals
3) General Programming

How many questions?
1) All questions
2) 3 questions
3) 5 questions
```

## File Structure

Based on the repository contents that are visible in this snapshot:

```text
README.md
index.js
input.js
package.json
questions.json
```

### Important codebase note

The repository snapshot appears to contain a file naming/content mismatch:

- `package.json` contains application source code (the CLI entrypoint), not package metadata.
- `questions.json` contains package metadata-like content (`name`, `version`, `scripts`, etc.), not quiz questions.
- `index.js` could not be fully read in this environment because of an encoding issue.

Because of that, this README documents the behavior inferred from the available files rather than a perfectly validated folder layout.

## Data Model / Quiz Content

The visible question data includes these categories:

- **JavaScript Basics**
- **Node.js Fundamentals**
- **General Programming**

Each question includes:

- `question`: the question text
- `options`: an array of answer choices
- `answer`: the correct option index
- `explanation`: a short explanation of the correct answer

## Application Flow

The quiz app follows this flow:

1. Clear the terminal and show a welcome banner
2. Load question data from JSON
3. Ask the user to choose a category
4. Ask how many questions to play
5. Ask each question in sequence
6. Show results at the end
7. Ask whether to play again

## Technical Notes

From the visible code, the project uses:

- **ES modules** (`import` syntax)
- `node:fs/promises` for file reading
- `node:path` and `node:url` for resolving paths
- terminal helpers imported from `./src/input.js`
- quiz logic imported from `./src/quiz.js`
- color helpers imported from `./src/colors.js`

## Scripts

The visible metadata indicates these scripts:

- `npm start` — runs the quiz app
- `npm test` — runs Node.js tests via `node --test`

## Known Issues / Snapshot Mismatches

This repository snapshot seems incomplete or inconsistent:

- `index.js` references files under `src/` and `data/` that are not present in the visible file list.
- `package.json` and `questions.json` appear to be swapped or misnamed based on their contents.
- `index.js` could not be read cleanly due to a UTF-8 decoding problem.

If you want the README to be fully precise, the repository should be normalized so that:

- package metadata lives in `package.json`
- quiz data lives in `data/questions.json`
- source modules live under `src/`

## License

The visible metadata mentions the **MIT** license.

## Contributing

If you extend this project, consider adding:

- more quiz categories
- difficulty levels
- score persistence
- question shuffling
- a richer results screen
- automated tests for quiz logic and input handling