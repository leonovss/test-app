# Quiz CLI

An interactive command-line quiz game for learning JavaScript, Node.js, and general programming concepts.

## Project overview

Quiz CLI is a Node.js terminal application that lets users:

- Choose a quiz category
- Select how many questions to answer
- Answer multiple-choice questions interactively
- See explanations for each answer
- Review a final score summary
- Play again without restarting the app

The codebase uses ES modules, async/await, file system access, and a small input-handling layer to provide a smooth CLI experience.

## Features

- Interactive terminal prompts
- Category-based quizzes
- Configurable question count
- Immediate answer feedback with explanations
- Final score/results display
- Repeat-play support
- Clean separation of quiz data and CLI logic

## Requirements

- Node.js 18 or newer
- npm (included with Node.js)

## Setup instructions

1. Clone the repository.
2. Install dependencies:

   ```bash
   npm install
   ```

3. Start the application:

   ```bash
   npm start
   ```

   or run directly:

   ```bash
   node index.js
   ```

## Usage examples

When the app starts, you will be prompted to:

1. Choose a category such as:
   - JavaScript Basics
   - Node.js Fundamentals
   - General Programming

2. Choose how many questions to answer:
   - All questions
   - 3 questions
   - 5 questions

3. Answer each question by entering the number of the option.

Example flow:

```text
Choose a category: JavaScript Basics
How many questions? 5 questions

Question 1: What keyword is used to declare a constant in JavaScript?
1) var
2) let
3) const
4) define

Enter your answer: 3
```

At the end, the app shows your results and asks whether you want to play again.

## File structure

Based on the files currently present in the repository:

```text
README.md
index.js
input.js
package.json
questions.json
```

### File purpose summary

- `index.js` - CLI entry point and main application flow
- `input.js` - input/prompt helpers used by the CLI
- `questions.json` - quiz data source containing categories and questions
- `package.json` - project metadata and npm scripts
- `README.md` - project documentation

> Note: the current repository snapshot suggests a mismatch between some file names and their contents. The README above reflects the visible behavior and structure of the codebase as provided.

## Application behavior

The CLI implementation is designed to:

- Load question data from a JSON file
- Read the available categories dynamically
- Slice the selected category down to the requested number of questions
- Track progress through a `Quiz` class
- Display success/error messages with colored terminal output

## Quiz data format

The question bank is organized by category. Each category contains:

- `name` - display name of the category
- `questions` - array of question objects

Each question object contains:

- `question` - the prompt shown to the user
- `options` - array of multiple-choice answers
- `answer` - zero-based index of the correct option
- `explanation` - short explanation displayed after answering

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
          "explanation": "The const keyword declares a block-scoped constant that cannot be reassigned."
        }
      ]
    }
  }
}
```

## Technologies used

- Node.js
- ES Modules (`import` / `export`)
- File system promises API
- Command-line input handling
- Object-oriented programming concepts
- Array methods and template literals

## Available scripts

If the project manifest is configured as expected, the following npm scripts are available:

- `npm start` - runs the quiz CLI
- `npm test` - runs Node's built-in test runner

## Extending the app

Common ways to extend the quiz include:

- Adding new categories
- Adding more questions per category
- Introducing scoring difficulty levels
- Randomizing question order
- Tracking high scores across sessions
- Saving user progress or quiz history

## Troubleshooting

If the app fails to start:

- Verify you are using Node.js 18+
- Confirm the question file path matches the path used in the loader
- Make sure the input helper modules are available if the app references a `src/` directory
- Check the terminal for the full error stack trace

## License

MIT