# 🐍 Python Basics: Foundational Concepts & Script Reference

Welcome to the Python Basics notes! This guide provides a comprehensive overview of fundamental Python concepts, mapping them directly to the scripts in the `Basic/` directory (`hello.py`, `turtle_test.py`, `chatbot.py`).

---

## 📚 Table of Contents
1. [Syntax & Variables](#1-syntax--variables)
2. [Data Types & Operators](#2-data-types--operators)
3. [Control Flow (Conditionals & Loops)](#3-control-flow)
4. [Functions & Scope](#4-functions--scope)
5. [Modules & Imports](#5-modules--imports)
6. [Basic GUI & Graphics](#6-basic-gui--graphics)
7. [Streamlit & Speech Integration](#7-streamlit--speech-integration)

---

## 1. Syntax & Variables
Python is a dynamically typed, interpreted language with a focus on readability and clean indentation.

*   **Dynamic Typing:** You do not need to declare variable types. The Python interpreter infers the type at runtime.
    ```python
    x = 10         # Integer
    name = "Dora"  # String
    ```
*   **Indentation:** Python uses indentation (typically 4 spaces) instead of curly braces `{}` to define blocks of code (loops, functions, classes).

---

## 2. Data Types & Operators
Python has several built-in basic types:

*   **Numbers:** Integers (`int`) and Floats (`float`).
*   **Strings (`str`):** Text surrounded by single or double quotes. Supports methods like `.lower()`, `.strip()`, and formatting (f-strings).
    ```python
    user_input = "  HELLo  "
    clean_input = user_input.lower().strip() # "hello"
    ```
*   **Booleans (`bool`):** `True` or `False`. Used in conditions.
*   **Lists (`list`):** Ordered, mutable collections of items.
    ```python
    jokes = ["Joke 1", "Joke 2", "Joke 3"]
    ```
*   **Dictionaries (`dict`):** Unordered key-value pairs. Key lookup is highly optimized ($O(1)$ complexity).
    ```python
    voices = {"en-IN": "Samantha", "hi-IN": "Lekha"}
    ```

---

## 3. Control Flow
Control flow structures direct the execution path of a program.

*   **Conditionals (`if`, `elif`, `else`):**
    ```python
    if "sad" in text:
        reply = "Don't be sad!"
    elif "happy" in text:
        reply = "Awesome!"
    else:
        reply = "Interesting."
    ```
*   **Logical Operators:** `and`, `or`, `not`, and membership operators (`in`, `not in`).

---

## 4. Functions & Scope
Functions are reusable blocks of code defined using the `def` keyword.

*   **Defining and Calling Functions:**
    ```python
    def tell_joke():
        return "Why did the computer go to the doctor? It had a virus!"
    ```
*   **Variable Scope:** Variables defined inside a function are local to it. To modify a global variable inside a function, use the `global` keyword.
    ```python
    _last_joke = None
    
    def set_joke(j):
        global _last_joke
        _last_joke = j
    ```

---

## 5. Modules & Imports
Python files can import functions/classes from other files or external libraries.

*   **Standard Imports:**
    ```python
    import random
    import datetime
    ```
*   **Third-Party Libraries:** Using tools like `pip` to install packages (e.g., `numpy`, `torch`, `tensorflow`, `streamlit`). Refer to [hello.py](./hello.py) for library version check examples.

---

## 6. Basic GUI & Graphics
Python comes with a built-in module called `turtle` for introductory graphics.
*   **Turtle Graphics:** Control a drawing pen on a canvas.
*   Refer to [turtle_test.py](./turtle_test.py):
    ```python
    import turtle
    t = turtle.Turtle()
    t.forward(100)
    t.left(90)
    t.forward(100)
    turtle.done()
    ```

---

## 7. Streamlit & Speech Integration
For interactive, web-based interfaces, **Streamlit** is a popular framework.
*   **Streamlit UI Components:** `st.button()`, `st.text_input()`, `st.markdown()`.
*   **Speech Recognition:** Using the `speech_recognition` library to capture microphone input and convert it to text.
*   **Subprocess Execution:** Using `subprocess.Popen` to run system commands (like macOS `say`) asynchronously.
*   Refer to [chatbot.py](./chatbot.py) to see these components running together.
