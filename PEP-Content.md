This page collects ideas for the content of the Type Stubs PEP. Please add to and adjust ideas freely.

# Introduction

* [ ] What are type stubs
    * Reference to PEP 484
* [ ] What this PEP can do for type checker authors
    * But checkers are free to deviate
    * But it would be nice if deviation would be documented
* [ ] What this PEP can do for stub authors
* [ ] Suffix .pyi
* [ ] Syntax
    * Regular Python files
    * Python version?  ([#8](../../issues/8))
    * Reference to PEP 526
* [ ] Distributing (reference to PEP 561)

# What constructs are typically supported by type checkers

* [ ] Stub files can use syntax from newer Python versions
* [ ] Which import formats
    * `from x import *` re-imports all names from a file
    * `import x as x` or `from x import y as y` re-exports a name
    * Otherwise follows standard import semantics
* [ ] Module-level fields
* [ ] Function definitions
    * Function bodies? ([#7](../../issues/7))
* [ ] Class definitions
    * Nested classes
* [ ] Aliasing
* [ ] Platform and Python version checks
    * Supported boolean and comparison operators
    * Parentheses and binding
* [ ] Special features
    * Enums
    * `classmethod`, `staticmethod`, `abstractmethod`, `property` (including `.setter`), `overload`, `coroutine`
    * NamedTuple
    * TypeVar
    * NewType
* [ ] `__getattr__`, `__setattr__`
* [ ] How do type checkers handle unknown constructs?
* [ ] Is `__all__` meaningful in a stub? What does it do?

# What goes into a stub file

* [ ] When to include private attributes
* [ ] When to annotate `self` and `cls`
* [ ] Whether to follow documented types or types accepted in reality. (Documentation may say a function takes "a list", but really it accepts any sequence or even iterable. What should the stub do?)
* [ ] `__getattr__`, `__setattr__`: Don't include if they only allow limited fields

# Style Guide

* [ ] Generally follow PEP 8, but with a few changes to make stubs more compact
* [ ] Use latest language features, even for older Python versions (e.g. variable annotations for Py 2 code)
* [ ] Omit unnecessary details, such as actual default values for function parameters
* [ ] Avoid Union return types

# Existing Tooling

* [ ] Linting: https://github.com/ambv/flake8-pyi
* [ ] Formatting: https://github.com/ambv/black
