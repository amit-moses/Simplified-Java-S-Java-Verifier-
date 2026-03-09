# Simplified Java Verifier (S-Java)

## Project Overview

This project is a **static analysis tool implemented in Java**, designed to validate source code written in **s-Java** — a simplified subset of Java.

The verifier checks whether a given source file follows the language rules, including:

- Syntax correctness
- Variable scope rules
- Type safety
- Function declarations and calls

The program runs as a **command-line tool** and prints a single digit result:

| Output | Meaning           |
| ------ | ----------------- |
| `0`    | Legal code        |
| `1`    | Illegal code      |
| `2`    | IO / system error |

---

# Architecture & Design

The project follows **Object-Oriented Design principles**, separating the verification logic into multiple modular components.

## Core Components

### `Sjavac`

The **entry point of the program**.

Responsibilities:

- Validate command line arguments
- Initialize the verification process
- Manage the **two-pass execution flow**

---

### `Run`

The **main validation engine**.

Responsibilities:

- Iterate through the file
- Send each line to the appropriate validation modules ("Checkers")

---

### `ParamsScopeMatcher`

Handles **variable scope management**.

Responsibilities:

- Maintain symbol tables
- Track nested scopes
- Ensure variables are accessed only within valid scopes

---

### `FunctionMatcher`

A registry for all declared functions.

Responsibilities:

- Store function names
- Store parameter types
- Validate function calls against their signatures

---

### `Type`

An enumeration representing supported types:

```
int
double
boolean
String
char
```

---

# The Checker Framework

Validation logic is implemented through multiple classes implementing the `Checker` interface.

### `ValidVariables`

Validates variable declarations and assignments.

### `ValidVariablesScope`

Ensures variables are accessed within the correct scope.

### `ValidFunctionDeclaration`

Validates:

- Function declarations
- Parameter definitions
- Return statements

### `ValidKeywords`

Validates control flow structures:

- `if`
- `while`

### `ValidIdentifier`

Ensures variable and function names follow naming rules.

### `ValidEndScope`

Handles closing blocks (`}`) and scope termination.

---

# Technical Implementation

## Two-Pass Validation Process

To support **forward references** (calling a function before it is defined), the program uses **two passes**.

### First Pass

Collects:

- Global variables
- Function declarations

These are stored inside the `FunctionMatcher`.

### Second Pass

Performs full semantic validation:

- Variable initialization
- Type compatibility
- Function calls
- Scope validation

---

# Function Handling

Function declarations are matched using the regex:

```
void\s+([a-zA-Z][a-zA-Z_0-9]*)\s*\((.*)\)\s*\{
```

Groups:

| Group | Meaning        |
| ----- | -------------- |
| 1     | Function name  |
| 2     | Parameter list |

The parameters are then validated and stored.

---

# Variable Validation

Variable names follow this pattern:

```
([a-zA-Z][a-zA-Z_0-9]*)|(_+[a-zA-Z_0-9]+)
```

Rules:

- Cannot start with digits
- Cannot contain illegal characters

---

## Initialization Validation

Initialization is validated in two stages:

### 1. Casting Check

If the value references another variable, type compatibility is verified.

### 2. Literal Matching

If not casting, the value is matched against type patterns.

Examples:

- `INT_PATTERN`
- `STRING_PATTERN`
- `DOUBLE_PATTERN`
- `BOOLEAN_PATTERN`
- `CHAR_PATTERN`

---

# Regular Expressions Summary

| Feature              | Regex                                            |
| -------------------- | ------------------------------------------------ | ------------------- |
| Function declaration | `void\s+([a-zA-Z][a-zA-Z_0-9]*)\s*\((.*)\)\s*\{` |
| Variable name        | `([a-zA-Z][a-zA-Z_0-9]\*)                        | (\_+[a-zA-Z_0-9]+)` |
| If statement         | `if\s*\((.*)\)\s*\{`                             |
| While statement      | `while\s*\((.*)\)\s*\{`                          |

---

# Project Structure

Example project structure:

```
ex5/
 ├── main/
 │   └── Sjavac.java
 │
 ├── run/
 │   └── Run.java
 │
 ├── symbols/
 │   ├── FunctionMatcher.java
 │   └── ParamsScopeMatcher.java
 │
 ├── utils/
 │   └── Type.java
 │
 └── valid/
     ├── Checker.java
     ├── ValidVariables.java
     ├── ValidVariablesScope.java
     ├── ValidFunctionDeclaration.java
     ├── ValidKeywords.java
     ├── ValidIdentifier.java
     └── ValidEndScope.java
```

---

# How to Build and Run

## Compile

```bash
javac ex5/main/*.java
```

## Run

```bash
java ex5.main.Sjavac <source_file.sjava>
```

Example:

```bash
java ex5.main.Sjavac example.sjava
```

---

# Key Concepts Demonstrated

This project demonstrates:

- Object-Oriented Design
- Static code analysis
- Regex-based parsing
- Scope management
- Symbol tables
- Multi-pass compilation techniques

---

# Author

Developed as part of a **Java Object-Oriented Programming project**.
