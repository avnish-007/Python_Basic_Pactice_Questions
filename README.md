# 🐍 Python Practice Questions & Problem Solving

[![Python Version](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Status](https://img.shields.io/badge/Status-Active%20Learning-success?style=for-the-badge)]()
[![Contributions Welcome](https://img.shields.io/badge/Contributions-Welcome-brightgreen?style=for-the-badge)](#contributing)

A curated collection of Python practice problems, beginner-friendly exercises, algorithm challenges, and interview preparation questions implemented in interactive Jupyter Notebooks (`.ipynb`).

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Repository Structure](#-repository-structure)
- [Notebook Breakdown & Topics Covered](#-notebook-breakdown--topics-covered)
  - [1. Beginner Practice Questions (`questions.ipynb`)](#1-beginner-practice-questions-questionsipynb)
  - [2. Intermediate & Interview Questions (`python.ipynb`)](#2-intermediate--interview-questions-pythonipynb)
- [Key Concepts & Summary](#-key-concepts--summary)
- [Getting Started & Usage](#-getting-started--usage)
- [Prerequisites](#-prerequisites)
- [Contributing](#-contributing)
- [License](#-license)

---

## 📖 Overview

This repository is designed to help beginners build strong foundations in Python programming and progress toward solving popular coding interview questions. The repository contains hands-on solutions categorized by difficulty and concept:

- **Fundamentals**: Arithmetic, variables, type conversions, and number systems.
- **Control Flow**: Conditionals (`if`, `elif`, `else`, nested conditions) and decision logic.
- **Loops & Iteration**: Sequence traversal, ranges, and patterns.
- **Strings & Slicing**: Advanced string transformations, reversal techniques, and compression.
- **Data Structures**: Dictionaries, frequency maps, lists, and character sorting.
- **Functions & Math**: Custom functions, parameter handling, GCD, and factorials.
- **OOP (Object-Oriented Programming)**: Structuring code with classes and methods.

---

## 📁 Repository Structure

```text
.
├── questions.ipynb   # 40 Beginner-to-Intermediate practice questions with step-by-step logic
├── python.ipynb      # Intermediate & Important Interview coding problems (Strings, Functions, OOP)
└── README.md         # Comprehensive documentation of the repository
```

---

## 📚 Notebook Breakdown & Topics Covered

### 1. Beginner Practice Questions (`questions.ipynb`)

Contains **40 structured practice questions** covering foundational Python concepts:

| # | Category | Problem Statement / Topic |
|---|---|---|
| **Q1** | Basic I/O | Print formatted output statements |
| **Q2** | Arithmetic | Add two user-input numbers |
| **Q3** | Arithmetic | Calculate square of a number ($x^2$) |
| **Q4** | Math Operations | Compute square root of a number ($\sqrt{x}$) |
| **Q5** | Arithmetic | Calculate cube of a number ($x^3$) |
| **Q6** | Geometry | Compute area of a triangle ($\frac{1}{2} \times \text{base} \times \text{height}$) |
| **Q7** | Financial Math | Calculate Simple Interest ($\text{SI} = \frac{P \times R \times T}{100}$) |
| **Q8** | Unit Conversion | Convert Celsius temperature to Fahrenheit |
| **Q9** | Variables | Swap values of two variables without a temporary variable |
| **Q10** | Variables | Swap values of two variables using a temporary variable |
| **Q11** | Number Systems | Convert decimal integer to binary using `bin()` |
| **Q12** | Number Systems | Convert decimal integer to octal using `oct()` |
| **Q13** | Number Systems | Convert decimal integer to hexadecimal using `hex()` |
| **Q14** | Conditionals | Check if number is even; if even, calculate its square |
| **Q15** | Conditionals | Check if number is odd; if odd, calculate its cube |
| **Q16** | Character Logic | Check if character is an alphabet letter |
| **Q17** | Character Logic | Check if character is uppercase and print it |
| **Q18** | Logical Operators | Check divisibility by both 3 and 7 |
| **Q19** | Conditionals | Determine if a number is Even or Odd |
| **Q20** | Conditionals | Square number if even, cube number if odd |
| **Q21** | String/Char | Check if a character is a vowel (case-insensitive) |
| **Q22** | String/Char | Check if a character is a consonant |
| **Q23** | Comparison | Find the largest of two numbers |
| **Q24** | Comparison | Find the smallest of two numbers |
| **Q25** | Number Logic | Check if a number is a 3-digit number (100–999 / -999–-100) |
| **Q26** | Conditionals | Classify number as Positive, Negative, or Zero |
| **Q27** | Comparison | Find the largest among three numbers |
| **Q28** | Comparison | Find the smallest among three numbers |
| **Q29** | Date/Calendar Logic | Determine if a given year is a Leap Year |
| **Q30** | Practical App | Build a four-function arithmetic calculator (`+`, `-`, `*`, `/`) |
| **Q31** | Decision Logic | Calculate student grade based on percentage brackets |
| **Q32** | Decision Logic | Categorize person by age group (Child, Teen, Adult, Senior) |
| **Q33** | Lookup Logic | Convert day number (1–7) to day of the week |
| **Q34** | Tax Calculation | Compute income tax brackets based on salary tiers |
| **Q35** | Validation | Classify character as vowel, consonant, or non-alphabet |
| **Q36** | Nested Conditions | Evaluate loan eligibility based on age and income threshold |
| **Q37** | Nested Conditions | Determine employee bonus eligibility based on experience & salary |
| **Q38** | Nested Conditions | Multi-tier student pass/fail and grade determination |
| **Q39** | Loops (`for`) | Print a string $N$ times using `range()` |
| **Q40** | Loops (`for`) | Display numbers sequentially from 1 to 7 |

---

### 2. Intermediate & Interview Questions (`python.ipynb`)

Focuses on **interview-oriented coding challenges**, algorithm logic, string manipulations, and reusable modular functions:

#### 🔹 Mathematics & Algorithms
- **Greatest Common Divisor (GCD / HCF)**: Determine highest common factor of two numbers using iterative logic.
- **Factorial Calculation**: Compute $n!$ using custom functions.

#### 🔹 String Transformations & Slicing Patterns
- **Sentence Word Reversal**: Reverse the sequence of words in a sentence.
  - *Example*: `"we are learning Python"` ➔ `"Python learning are we"`
- **Selective Word Reversal**: Reverse only odd-indexed words in a sentence.
  - *Example*: `"we love to code in Python"` ➔ `"we evol to edoc in nohtyP"`
- **Full String Inversion**: Reverse entire string character by character.
- **Run-Length String Expansion**:
  - *Format 1*: Convert encoded pattern `a4b3c3` ➔ `aaaabbbccc`
  - *Format 2*: Convert mixed pattern `b3c3a4` ➔ sorted expanded string `aaaabbbccc`
- **Character Shift via ASCII Codecs**: Shift character forward by $N$ using `ord()` and `chr()` (e.g. `a4b6c4` ➔ `aebhcg`).
- **Index-based Slicing & Extraction**:
  - Remove characters at even indices with edge-case handling for single/empty strings.
  - Extract first 3 and last 3 characters of a string ($len \ge 6$).
  - Separate even-index and odd-index characters.

#### 🔹 Dictionary & Frequency Maps
- **Character Frequency Counter**: Count occurrences of each character using `dict.get()`.
- **Occurrence Formatter**: Display character frequency count in readable sentences.
- **String Compression**: Convert repeated characters to run-length count format (e.g. `ababca` ➔ `3a2b1c`).
- **Alphanumeric Character Segregation**: Group alphabets and numbers separately and sort each group (e.g., `D5A2B1` ➔ `ABD125`).
- **Vowel Frequency Counter**: Count total vowels present in an arbitrary string.

#### 🔹 Functions & Object-Oriented Programming (OOP)
- Functions without arguments & interactive user inputs.
- Parameterized functions with return values.
- Introduction to OOP principles and class structures in Python.

---

## 🛠️ Key Concepts & Summary

```mermaid
mindmap
  root((Python Practice))
    Basics
      Input/Output
      Type Casting
      Arithmetic & Math
      Number Systems
    Conditionals
      if-elif-else
      Nested if
      Logical Operators
    Data Structures & Strings
      String Slicing
      ASCII ord/chr
      Dictionaries & Counts
      Sorting & Joining
    Functions & Logic
      Modular Functions
      Factorials & GCD
      OOP Foundations
```

---

## 🚀 Getting Started & Usage

### Prerequisites
Make sure you have **Python 3.8+** and **Jupyter Notebook / JupyterLab** installed on your system.

```bash
# Verify Python installation
python --version

# Install Jupyter Notebook / JupyterLab (if not installed)
pip install notebook jupyterlab
```

### Running the Notebooks

1. **Clone the repository:**
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```

2. **Launch Jupyter Notebook:**
   ```bash
   jupyter notebook
   ```
   *or using JupyterLab:*
   ```bash
   jupyter lab
   ```

3. **Open and Run:**
   - Open [`questions.ipynb`](file:///questions.ipynb) to practice beginner questions.
   - Open [`python.ipynb`](file:///python.ipynb) to explore interview questions and string algorithms.
   - Run cells individually with `Shift + Enter`.

---

## 💡 Recommended Learning Path

```text
[Step 1: questions.ipynb (Q1 - Q13)]  --> Basics, I/O, Arithmetic & Base Conversions
             ↓
[Step 2: questions.ipynb (Q14 - Q38)] --> Decision Making, Conditionals, Nested Logic
             ↓
[Step 3: questions.ipynb (Q39 - Q40)] --> Iterations & Loops
             ↓
[Step 4: python.ipynb]                --> Complex Strings, Dictionaries, Algorithms & Functions
```

---

## 🤝 Contributing

Contributions, enhancements, and additional practice questions are welcome!
1. Fork the Project.
2. Create your Feature Branch (`git checkout -b feature/NewPracticeQuestions`).
3. Commit your Changes (`git commit -m 'Add new practice questions'`).
4. Push to the Branch (`git push origin feature/NewPracticeQuestions`).
5. Open a Pull Request.

---

## 📄 License

Distributed under the [MIT License](LICENSE). Feel free to use these exercises for study and practice!

---

<div align="center">
  <sub>Happy Coding! ⭐ Star this repository if you find it helpful!</sub>
</div>
