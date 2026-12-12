# Phase 1: Python Fluency and Tooling

**Phase 1 Mastery Gate:** Build a command-line application with modular code, persistence to JSON or CSV, validation, exceptions, and tests. *Do not move on if basic Python syntax still requires constant copying.*

---

## Section 4: Python Programming

### 4.1 Core Syntax and Data Types *(Target depth: Master)*
* Variables and assignment; integers, floats, booleans, and strings; `None`; type conversion; arithmetic, comparison, and logical operators; operator precedence; conditional statements; `for` and `while` loops; `break`, `continue`, and `pass`; truthy and falsy values; input and output; f-strings; indexing and slicing; mutable vs. immutable objects; identity vs. equality; basic memory-reference behaviour.
* **Must predict and explain:** Why modifying one list reference can affect another; the difference between `==` and `is`; why strings and tuples are immutable; how truthiness affects conditionals.

### 4.2 Built-in Collections *(Target depth: Master)*
* Lists; tuples; dictionaries; sets and frozen sets; list, dictionary, and set comprehensions; nested collections; unpacking; starred expressions; sorting using `key`; common collection methods; membership testing; copying collections; shallow vs. deep copy; choosing the correct collection based on access and update patterns.
* **Practical time complexities:** List access, append, insertion, and deletion; dictionary lookup and insertion; set lookup and insertion; sorting; membership checks.

### 4.3 Functions *(Target depth: Master)*
* Function definition and invocation; parameters and return values; positional and keyword arguments; default parameters; variable arguments using `*args` and `**kwargs`; positional-only and keyword-only concepts; scope (local, global, nonlocal); pure vs. stateful functions; lambda expressions; first-class functions; higher-order functions; closures; recursion; decorators; docstrings; function annotations.
* **Write decorators for:** Timing; logging; authentication or permission checks; retry behaviour at a simple level.

### 4.4 Object-Oriented Python *(Target depth: Strong)*
* Classes and objects; instance and class attributes; instance, class, and static methods; constructors; encapsulation by convention; inheritance; composition; polymorphism; method overriding; abstract base classes; properties and setters; dunder methods (`__init__`, `__repr__`, `__str__`, `__eq__`, `__hash__`); `dataclasses`; method resolution order (MRO); interfaces through `Protocol` at an introductory level; dependency injection through composition.
* **Prioritise:** Composition over unnecessary inheritance; small classes with clear responsibility; domain models separated from API schemas and database models.

### 4.5 Exceptions and Resource Management *(Target depth: Strong)*
* Exception hierarchy; `try`, `except`, `else`, and `finally`; raising exceptions; custom exception classes; exception chaining; distinguishing operational errors from programming errors; context managers; the `with` statement; creating a simple custom context manager; safe file and database resource handling.

### 4.6 Files, Paths and Data Formats *(Target depth: Strong)*
* Text and binary files; encodings (especially UTF-8); `pathlib`; JSON reading and writing; CSV handling; environment and configuration files; serialisation limitations; handling uploaded files; temporary files; safe filename handling; basic PDF text-extraction concepts for the RAG project.

### 4.7 Iterators and Generators *(Target depth: Strong)*
* Iterable vs. iterator; `iter()` and `next()`; generator functions; `yield`; generator expressions; lazy evaluation; streaming large datasets; why generators reduce memory use; streaming API responses at a basic level.

### 4.8 Modules, Packages and Imports *(Target depth: Strong)*
* Modules and packages; absolute and relative imports; `__init__.py`; import resolution; circular import problems; `if __name__ == "__main__"`; organising an application into packages; public vs. internal package interfaces; dependency boundaries.

### 4.9 Type Hints *(Target depth: Strong)*
* Parameter and return annotations; `list`, `dict`, `tuple`, `set`; `Optional` concepts and union types; `Literal`; `TypedDict`; `Protocol` at introductory depth; generic collection annotations; type aliases; `Callable`; nullable values; static type-checking concepts; differences between runtime validation and static typing. *(Deep type-system theory is unnecessary.)*

### 4.10 Python Standard Library *(Target depth: Working to strong)*
* `collections` (`Counter`, `defaultdict`, `deque`); `itertools`; `functools`; `datetime` and time zones; `decimal` for money; `enum`; `uuid`; `secrets`; `hashlib`; `logging`; `re`; `json`; `csv`; `pathlib`; `os`; `sys`; `subprocess` (basic); `argparse` (basic); `asyncio`; `concurrent.futures` (awareness).

### 4.11 Concurrency and Asynchronous Python *(Target depth: Working to strong)*
* Process vs. thread; concurrency vs. parallelism; blocking vs. non-blocking work; CPU-bound vs. I/O-bound tasks; Global Interpreter Lock (GIL) at conceptual depth; `async` and `await`; coroutines; event loop; tasks; gathering concurrent operations; timeouts; cancellation; race-condition concepts; when not to use `async`; why blocking code inside an `async` endpoint is harmful; moving slow work to a background worker.

---

## Section 15: Git and GitHub *(Target depth: Strong)*
* Repository creation; `clone`, `status`, `add`, `commit`, `log`, `diff`; branches, switching branches, merging, merge conflicts, rebasing (working depth); remotes, `push` and `pull`; `.gitignore`; restoring files; reverting commits; `reset` concepts and risks; tags/releases (basic); pull-request workflow; issue tracking; meaningful commits; README writing; `.env.example`; licences (awareness).
* **Repositories must NEVER contain:** API keys; passwords; local databases; virtual environments; generated caches; unnecessary datasets; unexplained large binaries.

---

## Section 16: Linux and Command-Line Skills *(Target depth: Working)*
* Navigating directories; creating, copying, moving, and deleting files; viewing and searching files; pipes and redirection; environment variables; permissions; executable files; processes; ports; signals; logs; package installation concepts; SSH; secure-copy concepts; `curl`; checking network listeners; running Python applications; background processes; service-management concepts; disk and memory inspection; basic shell scripting.

---

## Section 17: Dependency and Package Management *(Target depth: Strong)*
* Virtual environments; package installation; dependency pinning; reproducible environments; direct vs. transitive dependencies; development dependencies; `requirements`-style files; `pyproject.toml` concepts; packaging a local module; updating dependencies carefully; vulnerability awareness; resolving dependency conflicts.
