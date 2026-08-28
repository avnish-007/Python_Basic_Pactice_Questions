# 🐍 Python Practice Questions & Problem Solving

[![Python Version](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Active%20Learning-success?style=for-the-badge)]()
[![Contributions Welcome](https://img.shields.io/badge/Contributions-Welcome-brightgreen?style=for-the-badge)](#-contributing)

A structured collection of **60 Python practice questions**, categorized across two interactive Jupyter Notebooks (`.ipynb`) covering beginner fundamentals, algorithms, string manipulation patterns, functions, and object-oriented programming (OOP).

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Repository Structure](#-repository-structure)
- [Notebooks Breakdown](#-notebooks-breakdown)
  - [1. Beginner Practice Questions (`questions.ipynb` - 40 Questions)](#1-beginner-practice-questions-questionsipynb---40-questions)
  - [2. Intermediate & Interview Questions (`python.ipynb` - 20 Questions)](#2-intermediate--interview-questions-pythonipynb---20-questions)
- [Key Concepts Covered](#-key-concepts-covered)
- [Getting Started & Usage](#-getting-started--usage)
- [Recommended Learning Roadmap](#-recommended-learning-roadmap)
- [Contributing](#-contributing)
- [License](#-license)

---

## 📖 Overview

This repository is organized as a step-by-step learning resource for Python programmers:
- **`questions.ipynb` (Q1 – Q40)**: Core beginner exercises including input/output, arithmetic operations, number system conversions, basic & nested conditionals, real-world decision logic, and loops.
- **`python.ipynb` (Q1 – Q20)**: Intermediate and interview-oriented coding problems focusing on mathematical algorithms, complex string transformations, dictionary frequency mapping, custom functions, and OOP basics.

---

## 📁 Repository Structure

```text
.
├── .gitignore          # Ignores cache (__pycache__), virtual environments, and checkpoints
├── LICENSE             # MIT License
├── README.md           # Repository documentation and problem index
├── python.ipynb        # 20 Intermediate & Interview coding questions (Strings, Functions, OOP)
├── questions.ipynb     # 40 Beginner practice questions (I/O, Math, Conditionals, Loops)
└── requirements.txt    # Project dependencies for running Jupyter Notebooks
```

---

## 📚 Notebooks Breakdown

### 1. Beginner Practice Questions (`questions.ipynb` - 40 Questions)

| # | Category | Problem Statement / Topic |
|---|---|---|
| **Q1** | Basic I/O | Print formatted output statements in Python |
| **Q2** | Arithmetic | Add two user-input numbers |
| **Q3** | Arithmetic | Calculate square of a number ($x^2$) |
| **Q4** | Math Operations | Compute square root of a number ($\sqrt{x}$) |
| **Q5** | Arithmetic | Calculate cube of a number ($x^3$) |
| **Q6** | Geometry | Compute area of a triangle ($\frac{1}{2} \times \text{base} \times \text{height}$) |
| **Q7** | Financial Math | Calculate Simple Interest ($\text{SI} = \frac{P \times R \times T}{100}$) |
| **Q8** | Unit Conversion | Convert Celsius temperature into Fahrenheit |
| **Q9** | Variables | Swap values of two variables without a third variable |
| **Q10** | Variables | Swap values of two variables using a third temporary variable |
| **Q11** | Number Systems | Convert decimal integer to binary using `bin()` |
| **Q12** | Number Systems | Convert decimal integer to octal using `oct()` |
| **Q13** | Number Systems | Convert decimal integer to hexadecimal using `hex()` |
| **Q14** | Conditionals | Check if number is even; if even, calculate its square |
| **Q15** | Conditionals | Check if number is odd; if odd, calculate its cube |
| **Q16** | Character Logic | Check whether a given character is an alphabet letter |
| **Q17** | Character Logic | Check whether a character is uppercase and print it |
| **Q18** | Logical Operators | Check whether a number is divisible by both 3 and 7 |
| **Q19** | Conditionals | Check whether a number is Even or Odd |
| **Q20** | Conditionals | Square number if even, cube number if odd |
| **Q21** | String/Char | Check whether a character is a vowel (case-insensitive) |
| **Q22** | String/Char | Check whether a character is a consonant |
| **Q23** | Comparison | Find the largest among two numbers |
| **Q24** | Comparison | Find the smallest among two numbers |
| **Q25** | Number Logic | Check whether a given number is a 3-digit number (100–999) |
| **Q26** | Conditionals | Classify number as Positive, Negative, or Zero |
| **Q27** | Comparison | Find the largest among three numbers |
| **Q28** | Comparison | Find the smallest among three numbers |
| **Q29** | Calendar Logic | Check whether a given year is a Leap Year |
| **Q30** | Practical App | Build a four-operation calculator (`+`, `-`, `*`, `/`) |
| **Q31** | Decision Logic | Determine student grade based on percentage brackets |
| **Q32** | Decision Logic | Categorize person by age group (Child, Teenage, Adult, Senior) |
| **Q33** | Lookup Logic | Display corresponding day of the week from day number (1–7) |
| **Q34** | Tax Calculation | Calculate income tax percentages based on salary slabs |
| **Q35** | Validation | Classify a character as vowel, consonant, or non-alphabet |
| **Q36** | Nested Conditions | Evaluate bank loan eligibility based on age and income |
| **Q37** | Nested Conditions | Calculate employee bonus based on experience and salary |
| **Q38** | Nested Conditions | Multi-tier student pass/fail and grade evaluation |
| **Q39** | Loops (`for`) | Print a given name 5 times using `range()` |
| **Q40** | Loops (`for`) | Display numbers sequentially from 1 to 7 |

---

### 2. Intermediate & Interview Questions (`python.ipynb` - 20 Questions)

| # | Section | Problem Statement & Description | Sample Input ➔ Output |
|---|---|---|---|
| **Q1** | Math & Algorithms | Find Greatest Common Divisor (GCD / HCF) of two numbers | `12, 16` ➔ `4` |
| **Q2** | Strings | Reverse the order of words in a sentence | `"learning Python easy"` ➔ `"easy Python learning"` |
| **Q3** | Strings | Reverse words in a sentence using a one-liner approach | `"code to love we"` ➔ `"we love to code"` |
| **Q4** | Strings | Reverse every second (odd-indexed) word in a sentence | `"we love to code"` ➔ `"we evol to edoc"` |
| **Q5** | Strings | Reverse an entire string character-by-character | `"Python"` ➔ `"nohtyP"` |
| **Q6** | String Expansion | Expand encoded string pattern | `a4b3c3` ➔ `aaaabbbccc` |
| **Q7** | String Expansion | Expand mixed encoded pattern and sort alphabetically | `b3c3a4` ➔ `aaaabbbccc` |
| **Q8** | Frequency Map | Count character occurrences using a dictionary | `ababca` ➔ `{'a': 3, 'b': 2, 'c': 1}` |
| **Q9** | Frequency Map | Display character frequencies in descriptive sentences | `ababca` ➔ `a occured 3 times...` |
| **Q10** | Compression | Compress string by prefixing character counts | `aaaabbbc` ➔ `4a3b1c` |
| **Q11** | Sorting | Segregate and sort letters first, followed by digits | `D5A2B1` ➔ `ABD125` |
| **Q12** | ASCII Mapping | Shift character forward by subsequent integer using `ord()` & `chr()` | `a4b6c4` ➔ `aebhcg` |
| **Q13** | Slicing | Remove characters located at even index positions | `"Orange"` ➔ `"rne"` |
| **Q14** | Slicing | Extract first 3 and last 3 characters (min length 6) | `"Students"` ➔ `"Stunts"` |
| **Q15** | Slicing | Separate and display even and odd index characters | `"Holiday"` ➔ Even: `Hldy`, Odd: `oia` |
| **Q16** | Strings | Count total vowel occurrences in a string | `"Python"` ➔ `1` |
| **Q17** | Functions | Basic function to add two numbers with user input | `add()` |
| **Q18** | Functions | Parameterized function to add two numbers | `add(5, 7)` ➔ `12` |
| **Q19** | Functions | Calculate factorial of a number using a function | `fact(5)` ➔ `120` |
| **Q20** | OOP | Class and object creation with constructor `__init__` and methods | `Student("Avnish", 101)` |

---

## 🛠️ Key Concepts Covered

```mermaid
mindmap
  root((60 Python Questions))
    Basics & Math
      I/O and Types
      Arithmetic Formulas
      Number Bases bin/oct/hex
      GCD and Factorial
    Control Flow
      if / elif / else
      Nested Conditions
      Loops and range
    Strings & Data Structures
      Slicing Patterns
      ASCII Shift ord/chr
      Dictionary Frequency Maps
      String Compression
    Functions & OOP
      Custom Functions
      Parameterized Calls
      Class and Object
```

---

## 🚀 Getting Started & Usage

### Prerequisites
Make sure you have **Python 3.8+** installed.

```bash
# Verify Python version
python --version
```

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/avnish-007/Python_Basic_Pactice_Questions.git
   cd Python_Basic_Pactice_Questions
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Launch Jupyter Notebook or JupyterLab:**
   ```bash
   jupyter notebook
   ```
   *or*
   ```bash
   jupyter lab
   ```

4. Open either [`questions.ipynb`](file:///questions.ipynb) or [`python.ipynb`](file:///python.ipynb) and run cells with `Shift + Enter`.

---

## 💡 Recommended Learning Roadmap

```text
[Phase 1] questions.ipynb (Q1 - Q13)  --> I/O, Arithmetic & Number Systems (bin/oct/hex)
               ↓
[Phase 2] questions.ipynb (Q14 - Q38) --> Decision Logic, Multi-way Conditionals & Nested if
               ↓
[Phase 3] questions.ipynb (Q39 - Q40) --> Iterations & Loops
               ↓
[Phase 4] python.ipynb (Q1 - Q16)     --> String Manipulation, Dictionaries & Frequency Mapping
               ↓
[Phase 5] python.ipynb (Q17 - Q20)    --> Modular Functions & OOP Foundations
```

---

## 🤝 Contributing

Contributions, improvements, and new problem solutions are welcome!
1. **Fork** the repository.
2. Create your feature branch (`git checkout -b feature/NewProblems`).
3. Commit your changes (`git commit -m 'Add new practice questions'`).
4. Push to the branch (`git push origin feature/NewProblems`).
5. Open a **Pull Request**.

---

## 📄 License

Distributed under the [MIT License](LICENSE). You are free to use, modify, and share these practice exercises for learning and study.

---

<div align="center">
  <sub>⭐ If you find these practice questions helpful, consider giving this repository a star!</sub>
</div>
