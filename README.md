# wordCount

A small JavaScript exercise that prints a string one character at a time and shows how often a target word appears in an array.

## Table of Contents

- [About](#about)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Security](#security)
- [How to Contribute?](#how-to-contribute)
- [What's Next?](#whats-next)
- [License](#license)
- [Acknowledgements](#acknowledgements)
- [Author](#author)

## About

The examples show how a `for...of` loop behaves with two kinds of input. A string yields one character at a time. An array of words yields one whole word at a time.

## Features

- Print each character on its own line.
- Count exact, case-sensitive matches.
- See the running count after every comparison, including words that don't match.

## Tech Stack

Plain JavaScript running on [Node.js](https://nodejs.org/). No packages or build step are required.

## Architecture

Both functions live in [script.js](script.js). The examples run as soon as the script starts.

| Function | Behavior |
| --- | --- |
| `printCharacters(str)` | Prints each character of the supplied string. |
| `getMatchedWordCount(sentence, match)` | Compares each array element with `match` using `===`, logs the comparison, and returns the final count. |

## Project Structure

- [script.js](script.js) contains the functions and sample inputs.
- [README.md](README.md) explains how to run and modify the examples.

## Getting Started

With Git and Node.js installed, run the following commands in a terminal.

```sh
git clone https://github.com/JackSawyerWATX/wordCount.git
cd wordCount
node script.js
```

The script prints the letters of `hello` on separate lines, then logs two searches. The first returns `3` for `really`. The second returns `1` for `dandy`.

## Configuration

Edit the sample calls in `script.js` to try different inputs. For example, add this line and run `node script.js` again.

```js
console.log(getMatchedWordCount(["Code", "code", "code!", "code"], "code"));
```

The result is `2` because capitalization and punctuation matter. Pass an array of words for a word search. A sentence supplied as a single string will be checked character by character.

## Security

The script prints every input word and the search term to the console. Use sample text if you plan to share the output.

## How to Contribute?

Fork the repository, make your changes on a branch, and run `node script.js`. Include a sample input and its expected output in your pull request.

## What's Next?

Possible improvements include automated tests for empty arrays and missing words, plus a helper that splits a sentence into words before counting.

## License

The repository does not currently specify a license.

## Acknowledgements

For more on the loop used in both examples, see [MDN's guide to `for...of`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for...of).

## Author

[Jack Sawyer](https://github.com/JackSawyerWATX)
