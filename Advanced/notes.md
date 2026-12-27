# 🚀 Advanced Python: Master Reference Guide

Welcome to the **Advanced Python Learning Reference**. This master note serves as a high-level cheatsheet and index for all 10 advanced topics covered in the [Advanced/](.) curriculum.

---

## 📌 Curriculum Map & Core Concepts

### [01. Advanced OOP](./01_advanced_oop/notes.md)
*   **C3 Linearization & MRO:** How Python resolves method calls in multiple inheritance. Subclasses are checked before superclasses, preserving local precedence and monotonicity.
*   **Metaclasses:** Classes that define how classes are built (inheriting from `type` and overriding `__new__` or `__init__`).
*   **Descriptor Protocol:** Objects defining attribute access behavior via `__get__`, `__set__`, and `__delete__`.
*   **Abstract Base Classes (ABCs):** Formalizing interfaces via the `abc` module and `@abstractmethod`.

### [02. Decorators & Generators](./02_decorators_and_generators/notes.md)
*   **Closures:** Inner functions retaining access to variables in their outer scope.
*   **Decorators:** Functions modifying the behavior of other functions or classes (parameterized decorators require three nested functions).
*   **Iterators & Generators:** Custom iterators using `__iter__` and `__next__`. Generators use `yield` to return data lazily, preserving state and optimizing memory.

### [03. Memory Management](./03_memory_management/notes.md)
*   **Reference Counting:** Python's primary memory reclamation scheme.
*   **Cyclic Garbage Collection:** The auxiliary cycle-detecting GC to clean up reference cycles.
*   **Optimizing with `__slots__`:** Bypassing the instance `__dict__` to save memory on objects.
*   **Weak References (`weakref`):** Referencing objects without increasing their ref count, allowing GC to reclaim them.

### [04. Concurrency & Asyncio](./04_concurrency_and_asyncio/notes.md)
*   **Global Interpreter Lock (GIL):** A mutex preventing multiple threads from executing Python bytecodes at once.
*   **Multi-Threading vs. Multiprocessing:** Threading is ideal for I/O-bound tasks; Multiprocessing bypasses the GIL for CPU-bound tasks by spawning separate processes.
*   **Asyncio:** Single-threaded cooperative multitasking using an event loop, `async def` (coroutines), and `await`.

### [05. Metaprogramming & Introspection](./05_metaprogramming/notes.md)
*   **Introspection:** Inspecting object signatures, frames, and docstrings dynamically using the `inspect` module.
*   **Dynamic Code Execution:** Using `eval()` and `exec()` to compile and run code strings dynamically.
*   **Protocols (`typing.Protocol`):** Structural subtyping (duck typing) enforced statically by static type-checkers like MyPy.

### [06. Design Patterns](./06_design_patterns/notes.md)
*   **Singleton Metaclass:** Restricting class instantiation to a single object.
*   **Factory Pattern:** Delegating object creation instantiation logic to a dedicated factory.
*   **Observer Pattern:** Subscription model notifying dependent objects of any state changes.

### [07. Testing & Logging](./07_testing_and_logging/notes.md)
*   **Structured Logging:** Creating standardized console and file loggers.
*   **Custom Exceptions & Chaining:** Raising new exceptions while preserving traceback details using `raise CustomException from err`.
*   **Mocking & Unit Testing:** Writing clean test assertions using `unittest` and isolating dependencies with `unittest.mock.patch` / `MagicMock`.

### [08. Advanced Data Structures](./08_advanced_data_structures/notes.md)
*   **Collections Module:** `defaultdict`, `Counter`, `deque` (double-ended queue), and `NamedTuple`.
*   **Heap Queue (`heapq`):** Min-heaps for priority queue implementations ($O(\log N)$ push/pop).
*   **Bisect Module:** Maintaining sorted list order during insertions without re-sorting ($O(\log N)$ search).

### [09. Database Integration & ORMs](./09_database_integration/notes.md)
*   **DB-API Standard:** The unified database access specification.
*   **Parameterized Queries:** Eliminating SQL Injection vulnerabilities by separating query structure from user input.
*   **Transaction Rollback Context Manager:** Custom context managers handling automatic `commit` on success and `rollback` on errors.

### [10. System & Networking](./10_system_and_networking/notes.md)
*   **OS Operations:** Executing shell utilities programmatically using `os`, `sys`, and `shutil`.
*   **Subprocess Pipetools:** Executing commands, capturing output, and piping streams via `subprocess.Popen` / `subprocess.run`.
*   **Socket Programming:** Creating reliable low-level TCP/IP stream sockets for network client-server communication.
