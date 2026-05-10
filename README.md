# Quiz CLI

An interactive command-line quiz game for learning JavaScript, Node.js, and general programming concepts.

## Project Overview

This repository contains a Node.js CLI application that:

- Loads quiz questions from a JSON data file
- Lets the user choose a category
- Lets the user choose how many questions to answer
- Prompts the user for answers in the terminal
- Shows a final score and feedback at the end

The codebase uses modern JavaScript features such as ES modules, async/await, classes, template literals, and Node.js file system APIs.

## Features

- Interactive terminal-based quiz experience
- Multiple categories:
  - JavaScript Basics
  - Node.js Fundamentals
  - General Programming
- Flexible quiz length:
  - All questions
  - 3 questions
  - 5 questions
- Explanation shown for each question
- Results summary at the end of the quiz
- Option to play again

## Requirements

- Node.js 18 or newer
- npm (or another Node.js package manager)

## Setup Instructions

1. Clone the repository:

   ```bash
   git clone <repository-url>
   cd test-app
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

   > This project currently appears to rely only on built-in Node.js modules, but running `npm install` keeps the environment ready for future dependencies.

3. Start the application:

   ```bash
   npm start
   ```

   or run directly:

   ```bash
   node index.js
   ```

## Usage Example

When you start the app, you will be prompted to:

1. Choose a category
2. Choose how many questions to answer
3. Select an answer for each question by entering the option number
4. Review your score and explanations
5. Decide whether to play again

Example session flow:

```text
Choose a category:
- JavaScript Basics
- Node.js Fundamentals
- General Programming

How many questions?
- All questions
- 3 questions
- 5 questions

Starting quiz...
Select your answer by entering the number.
```

## File Structure

Based on the files currently present in the repository, the main files are:

```text
README.md         Project documentation
index.js          Application entry point (listed in package.json)
input.js          Quiz input/data file containing categories and questions
package.json      Project metadata, scripts, and application logic reference
questions.json    Quiz question bank used by the application
```

### Referenced Runtime Structure

The application code also imports the following paths:

```text
src/input.js
src/quiz.js
src/colors.js
data/questions.json
```

If these files are part of the full project, they provide:

- Terminal input helpers
- Quiz class and scoring logic
- Colorized console output helpers
- Quiz question data

## Data Format

The quiz data is organized by category. Each question uses the following fields:

- `question`: The question text
- `options`: Array of answer choices
- `answer`: Zero-based index of the correct option
- `explanation`: Explanation shown after answering

Example structure:

```json
{
  "categories": {
    "javascript": {
      "name": "JavaScript Basics",
      "questions": [
        {
          "question": "What keyword is used to declare a constant in JavaScript?",
          "options": ["var", "let", "const", "define"],
          "answer": 2,
          "explanation": "The 'const' keyword declares a block-scoped constant that cannot be reassigned."
        }
      ]
    }
  }
}
```

## Scripts

From the project metadata:

- `npm start` - Runs the quiz application
- `npm test` - Runs Node.js tests using the built-in test runner

## Implementation Notes

- The application is configured as an ES module project (`"type": "module"`).
- `index.js` uses Node.js built-in modules such as `node:fs/promises`, `node:url`, and `node:path`.
- The quiz flow uses async terminal prompts and a loop that continues until the quiz is complete.
- Questions are sliced from the selected category based on the chosen quiz length.
- The score/results are shown only after all selected questions are answered.

## Troubleshooting

- Make sure you are using Node.js 18 or newer.
- If the application cannot find the quiz data, verify that the expected data file exists at the path used by the app.
- If imports fail, check that the `src/` directory and its modules exist in your working copy.

## License

The project metadata lists the license as MIT.