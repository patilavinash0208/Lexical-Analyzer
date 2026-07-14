# 🔍 Lexical Analyzer

> A compiler design project written in **C** that performs lexical analysis on C source code — scanning, tokenizing, and validating lexemes with detailed error detection.

![Language](https://img.shields.io/badge/Language-C-blue.svg)
![Platform](https://img.shields.io/badge/Platform-Cross--platform-lightgrey.svg)
![Build](https://img.shields.io/badge/Build-Makefile-orange.svg)
![Status](https://img.shields.io/badge/Status-Active-brightgreen.svg)

---

## 📖 Overview

**Lexical Analyzer** is a compiler design project developed in C that performs lexical analysis on C source code. The application scans a C source file, extracts lexemes, classifies them into different token categories, and performs basic lexical error detection.

It recognizes:
- 🔑 Keywords
- 🏷️ Identifiers
- ➕ Operators
- 🔣 Special characters
- 🔢 Numeric constants
- 🔡 String literals
- 🔤 Character constants
- 🧮 Hexadecimal, octal, and binary numbers

It also detects unmatched braces and reports lexical errors along the way.

---

## ✨ Features

| Feature | Description |
|---|---|
| 🔑 Keyword Recognition | Detects all standard C keywords |
| 🏷️ Identifier Detection | Recognizes valid variable/function names |
| ➕ Operator Recognition | Identifies arithmetic, relational, and logical operators |
| 🔣 Special Character Detection | Flags punctuation and delimiters |
| 🔢 Decimal Number Recognition | Parses integer and decimal constants |
| 🧮 Hexadecimal Constant Validation | Validates `0x`/`0X` prefixed numbers |
| 🎯 Octal Constant Validation | Validates legacy `0`-prefixed octal numbers |
| 🧩 Binary Constant Validation | Validates `0b`/`0B` prefixed numbers |
| 🔤 Character Constant Recognition | Handles character literals & escape sequences |
| 🔡 String Literal Recognition | Parses double-quoted string literals |
| 🧹 Whitespace Handling | Skips spaces, tabs, and newlines cleanly |
| 🚫 Preprocessor Directive Skipping | Ignores lines like `#include`, `#define` |
| ⚠️ Lexical Error Detection | Flags invalid or malformed tokens |
| 🧱 Unmatched Brace Detection | Reports mismatched `{ }` pairs |

---

## 🗂️ Token Categories

The analyzer classifies input into the following categories:

- 🔑 Keywords
- 🏷️ Identifiers
- ➕ Operators
- 🔣 Special Characters
- 🔢 Numeric Constants
- 🔤 Character Constants
- 🔡 String Literals
- 🧮 Hexadecimal Constants
- 🎯 Octal Constants
- 🧩 Binary Constants

---

## 🛠️ Technologies Used

- ⚙️ Advanced C
- 📂 File Handling
- 🧵 String Manipulation
- 🔍 Lexical Analysis
- 📘 Compiler Fundamentals
- 💻 Command Line Arguments
- 🧰 Makefiles

---

## 📁 Project Structure

```text
.
├── main.c        # Entry point — handles CLI args and driver logic
├── lexer.c        # Core lexical analysis implementation
├── lexer.h        # Header file with declarations & definitions
└── README.md       # Project documentation
```

---

## ⚙️ Working Principle

1. 📂 Open the input C source file
2. 🧹 Skip whitespace and preprocessor directives
3. 🔎 Read the source code character by character
4. ✂️ Extract lexemes
5. 🏷️ Categorize each token
6. 🖥️ Display token type and lexeme
7. ⚠️ Detect invalid tokens
8. 🧱 Validate matching braces
9. 📝 Report lexical errors

---

## 🔤 Supported Tokens

### 🔑 Keywords
```c
int
char
float
while
return
```

### 🏷️ Identifiers
```c
count
sum
student_name
```

### 🔢 Numeric Constants
```c
123
3.14
0x1AF
075
0b1010
```

### 🔤 Character Constants
```c
'A'
'\n'
```

### 🔡 String Literals
```c
"Hello World"
```

### ➕ Operators
```c
+
-
*
/
==
!=
&&
||
```

---

## 🧱 Compilation

```bash
gcc main.c lexer.c -o lexer
```

---

## 🚀 Execution

```bash
./lexer sample.c
```

---

## 🖨️ Sample Output

```text
KEYWORD                  : int
IDENTIFIER               : main
SPECIAL_CHARACTER        : (
SPECIAL_CHARACTER        : )
SPECIAL_CHARACTER        : {
KEYWORD                  : return
NUMERIC_CONSTANT         : 0
SPECIAL_CHARACTER        : ;
SPECIAL_CHARACTER        : }
```

---

## 🎓 Learning Outcomes

Through this project, I gained practical, hands-on experience in:

- 📘 Compiler Fundamentals
- 🔍 Lexical Analysis
- ✂️ Tokenization
- 🧵 String Processing
- 📂 File Handling
- 🌳 Parsing Techniques
- ⚠️ Error Detection
- 🧩 Modular Programming
- 🐞 Debugging C Applications

---

## 🔮 Future Enhancements

- 💬 Comment recognition
- 🔢 Floating-point validation
- 📋 Complete lexical error reporting
- 📊 Symbol table generation
- 🌳 Syntax analysis
- 🔗 Integration with a parser

---

## 👤 Author

**Avinash Patil**

[![GitHub](https://img.shields.io/badge/GitHub-patilavinash0208-181717?style=flat&logo=github)](https://github.com/patilavinash0208)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Avinash%20Patil-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/avinash-patil-873b9b227)

---

<p align="center">⭐ If you found this project useful, consider giving it a star!</p>
