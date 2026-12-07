Python version: 3.14.4

## Part 0: Tokens and Scanning

### 1. Hand-Tokenization

For the source statement:

```text
x = 12 + foo(3)
```

The token stream is:

| Token Type | Value |
|---|---|
| IDENT | `x` |
| EQ | `=` |
| INT | `12` |
| PLUS | `+` |
| IDENT | `foo` |
| LPAREN | `(` |
| INT | `3` |
| RPAREN | `)` |

### 2. Ambiguous Cases

**The input `12foo`:**

I would tokenize this as two tokens: `INT("12")` followed by `IDENT("foo")`. The integer pattern matches the digits, and the identifier pattern matches the letters that follow.

**The inputs `= =` and `==`:**

- `= =` produces two separate `EQ` tokens because there is whitespace between the symbols.
- `==` produces one `EQEQ` token because the two-character equality operator is recognized as a single token.

### 3. Regular Expressions

Three example token patterns are:

| Token Class | Regular Expression |
|---|---|
| INT | `[0-9]+` |
| EQ | `=` |
| EQEQ | `==` |

### 4. Overlapping Patterns and Rule Priority

The `EQ` and `EQEQ` patterns overlap because both can match the beginning of the input `==`. The `EQEQ` rule should take priority because it recognizes the longer, two-character operator.

In my lexer, rules are checked in order, so the longer operator must appear before the shorter operator. Otherwise, the lexer could recognize `==` as two separate `EQ` tokens instead of one `EQEQ` token.

## Lexer Interface Documentation

### Purpose and Overview

The Lexer converts source code into a sequence of tokens that can be consumed by a parser. It is implemented in `lexer.py` and is designed to be imported and reused without requiring changes to its internal implementation.

Each token is represented by the `Token` dataclass, which stores its `type`, original `value`, line number, column number, and optional decoded string value.

The lexer provides two ways to consume tokens:

- `tokenize(source)`: A generator that produces tokens one at a time and ends with an EOF token.
- `Lexer(source, config_path=None, error_mode="fail_fast")`: A class that provides a consistent interface for a parser.

### Lexer Interface

The `Lexer` class provides three main methods:

- `peek()` returns the next token without consuming it. Repeated calls return the same token until it is consumed.
- `advance()` returns the next token and consumes it. At the end of the input, it returns EOF.
- `expect(token_type)` checks whether the next token has the expected type. If it matches, the token is consumed and returned. If it does not match, a `LexError` is raised with information about the expected token, actual token, and position.

A parser can use the interface like this:

```python
from lexer import Lexer

lexer = Lexer("let x = 42;")

lexer.expect("LET")
identifier = lexer.expect("IDENT")
lexer.expect("EQ")
number = lexer.expect("INT")
lexer.expect("SEMICOLON")
```

The parser does not need to know how the regular expressions work or how tokens are generated. It only needs to use the Lexer interface.

### TOKEN_SPEC Ordering Rationale

`TOKEN_SPEC` contains the ordered regular-expression rules used to recognize tokens. The lexer checks the rules in order and selects the first rule that matches at the current position. Therefore, rule ordering is important.

Keywords appear before `IDENT`, and keyword patterns use word-boundary checks so that words such as `iffy`, `whiles`, and `notable` are recognized as identifiers rather than being split into keywords and identifiers.

Multi-character operators must appear before their shorter prefixes. For example, `<=` must be checked before `<`, `==` before `=`, `!=` before `!`, and `->` before `-`. This prevents longer operators from being incorrectly split into multiple tokens.

Whitespace and comments are also included in the specification, but they are skipped rather than returned as tokens. The same rule ordering is preserved when the token specification is loaded from JSON.

### Token Specification Configuration

The default token rules are stored in `token_spec.json`. The `load_spec()` function reads the JSON file and compiles its regular expressions. The `Lexer` constructor accepts an optional `config_path` argument to load a different specification.

The alternate specification, `token_spec_alt.json`, demonstrates that the lexer can support a different language dialect. It uses `//` for comments and `:=` for assignment.

### Error Handling

The lexer supports two error modes:

- **Fail-fast:** The default mode. When an unrecognized character or unterminated string is encountered, the lexer immediately raises a `LexError`. The error includes the line, column, and offending text.
- **Collect-all:** With `error_mode="collect_all"`, the lexer records unrecognized-character errors and continues scanning. Valid tokens are still produced. After scanning reaches the end, it raises a `LexErrorList` containing all collected errors.

The `LexErrorList` class stores individual errors in its `errors` attribute. This allows a programmer to review multiple lexical errors from one scan rather than correcting them one at a time.

### Design for the Parser

The Lexer is responsible for recognizing valid tokens, not determining whether those tokens form a valid program. For example, `let 42 = x;` can be tokenized because each individual part is recognizable. The parser is responsible for checking whether the token sequence follows the language grammar and rejecting invalid syntax.

The `expect()` method supports this division of responsibility by allowing the parser to request a specific token type and receive a clear error if the next token is not what the grammar requires.

## Lexing Theory

### 1. Maximal Munch and Rule Priority

Maximal munch means choosing the longest token that can be recognized at the current position. When multiple rules can recognize the same longest input, rule priority determines which rule wins.

My lexer uses ordered rules and selects the first rule that matches. Therefore, rule order is especially important because the implementation does not independently compare every possible match by length. For example, `<==` is recognized as `LE` followed by `EQ` because the `LE` rule recognizes `<=` before the shorter `LT` rule can match.

The two principles can disagree if a shorter rule appears earlier than a longer rule. For example, if the `EQ` rule for `=` appeared before the `EQEQ` rule for `==`, the first-match implementation could recognize `==` as two `EQ` tokens. A longest-match implementation would instead recognize one `EQEQ` token.

### 2. Keyword Recognition

There are two ways to distinguish keywords from identifiers. One approach is to place keyword rules before the identifier rule and use boundary-aware patterns. This prevents a word such as `iffy` from being split into `IF` and `IDENT("fy")`. The disadvantage is that every keyword must be maintained in the correct rule order with an appropriate boundary check.

Another approach is to recognize every word as an identifier first and then check its value against a keyword table. This makes keyword management more centralized, but it requires an additional classification step after the identifier is recognized.

### 3. Division of Labor Between the Lexer and Parser

The lexer accepts `let 42 = x;` because each individual part can be recognized as a valid token. The parser rejects it because the sequence does not follow the grammar's rules for a declaration. This demonstrates that a token stream guarantees that individual elements have been recognized, but it does not guarantee that the complete program is syntactically valid.

## Reflection

### 1. Scanning Rules

I did not encounter a specific bug caused by maximal munch or rule priority once I implemented the correct token rule ordering. I tested overlapping cases such as `<=`, `==`, `->`, and `!=`, along with keyword-like identifiers such as `iffy`, `whiles`, and `notable`. These tests confirmed that the lexer recognized the intended tokens without incorrectly splitting them.

## Reflection

### 1. Which scanning rule (maximal munch or priority) caused you a real bug, and how did your tests catch it?

I did not encounter a specific bug caused by maximal munch or rule priority once I implemented the correct token rule ordering. I tested overlapping cases such as `<=`, `==`, `!=`, and keyword-like identifiers such as `iffy` and `whiles`. These tests confirmed that the lexer recognized the intended tokens without incorrectly splitting them. The tests helped verify that longer operators appeared before their shorter prefixes and that keywords were recognized correctly without affecting longer identifiers.

### 2. Which direction did you choose, and what did that choice make easier or harder than you expected?

I chose the hand-rolled Python approach because it allowed me to build the lexer incrementally and understand how each component worked. This made it easier to test individual functions and methods as I developed the lexer. I was able to work directly with regular expressions, generators, and Python classes. However, managing the ordering of token rules, handling string escape sequences, tracking line and column positions, and implementing error recovery required careful attention. Overall, building the lexer myself helped me better understand how a scanner recognizes tokens and how its components work together.

### 3. What about your lexer would you change if your language used significant indentation like Python?

If my language used significant indentation like Python, I would change the lexer so that it tracks indentation levels instead of simply skipping all whitespace. I would maintain a stack of indentation levels and compare the indentation of each new line with the previous level. When indentation increases, the lexer would generate an `INDENT` token. When indentation decreases, it would generate one or more `DEDENT` tokens. I would also need to handle blank lines and comments without incorrectly changing indentation levels. These changes would allow the parser to recognize code blocks based on indentation rather than braces.

### 4. Why does the parser need `expect` rather than just calling `advance` and checking the type afterward?

The parser needs `expect` because it checks that the next token is the specific type required by the grammar before consuming it. If the token does not match, `expect` raises a `LexError` that identifies the expected token, the actual token, and its position. This prevents the parser from accidentally consuming an unexpected token and losing the information it needs to report or recover from a syntax error. It also makes parser code easier to read because the token requirement and validation happen in one method.

## ReadMe Questions

### 1. Describe what you did, how you did it, what challenges you encountered, and how you solved them.

I built a reusable lexer in Python using regular expressions, a token specification, a tokenization generator, and a `Lexer` class. I implemented the `peek`, `advance`, and `expect` methods, added string escape decoding, and made the token specification configurable through JSON files.

I also implemented lexical error reporting with line and column positions and added fail-fast and collect-all error modes. I created a test suite to verify token recognition, maximal-munch behavior, string escapes, configuration options, and error handling.

Some of the challenges included getting the token rule ordering correct, handling Python string escaping, maintaining accurate line and column positions, and fixing errors in the implementation and test suite. I addressed these challenges by working through the assignment in smaller steps, testing each feature, and correcting problems before moving forward.

### 2. Please answer any questions found throughout the narrative of this assignment.

The questions from Part 0, Step 1d, and the reflection prompts are answered in the corresponding sections of this README.

### 3. Did you work with a buddy? If not, do you certify that this submission represents your own original work?

I completed this assignment independently and did not work with a buddy. I certify that this submission represents my own work, with the use of outside assistance disclosed below.

### 4. Identify any portions of your submission that were not originally written by you.

I used ChatGPT for step-by-step explanations, help breaking down the assignment, troubleshooting errors, and guidance while implementing and testing the lexer. I reviewed the suggestions, worked through the implementation, made changes, and ran the tests myself. I have disclosed this assistance rather than representing AI-generated suggestions as entirely my own work.

### 5. Approximately how many hours did it take you to finish this assignment?

It took me approximately 6-8 hours to complete.

### 6. What was your overall impression of the assignment?

I think the assignment was a good experience for understanding the components on a Lexer and how they work. I liked the assignment.

### 7. Using the grading specifications, what grade would you give yourself and why?

**Part 0: Before You Start – Tokens and Scanning (10%)**

I would give myself a proficient rating because I documented the tokenization of the example statement, addressed the ambiguous inputs, provided regular expressions for token classes, and explained why rule ordering matters.

**Token Specification (27%)**

I would give myself a proficient rating because I implemented the token specification, placed keywords before identifiers, placed multi-character operators before their shorter prefixes, and supported configurable JSON token specifications.

**Lexer Implementation (36%)**

I would give myself a proficient rating because I implemented the `Lexer` class with `peek`, `advance`, and `expect`. I tested repeated calls to `peek`, token consumption, and EOF handling to verify that the interface behaved as expected.

**Error Handling, Positions, and Test Suite (27%)**

I would give myself a [select rating after verifying all required test cases] because I implemented positioned lexical errors, fail-fast and collect-all modes, string escape handling, and a test suite. My test suite currently passes 18 tests.

### 8. Any other concerns?

I do not have any concerns at this moment.

### 9. Describe any use of outside resources, including generative AI.

I used ChatGPT as an instructional resource throughout the assignment. It helped me understand the assignment requirements, break the implementation into manageable steps, explain Python concepts, troubleshoot errors, and develop and review test cases. I worked through the implementation and testing process myself and verified the results by running the code in my Linux terminal. I also used the assignment instructions and course materials as references.