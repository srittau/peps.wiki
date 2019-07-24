This page collects ideas for the content of the Type Stubs PEP. Please add to and adjust ideas freely.

# Abstract

* [X] What are type stubs
    * Reference to PEP 484
    * Useful for modules without inline type hints
        * Because they are not desired
        * Because the module supports old versions of Python
        * Because they have not been implemented
        * Extension modules
* [X] What this PEP can do for type checker authors
    * Compliant type checkers are free to support additional constructs but should accept all the ones documented here. Accepting a construct means successfully parsing it; supporting the feature is not mandated.
    * It would be nice if deviations would be documented
* [X] What this PEP can do for stub authors
    * Tool that checks stub files for conformity: either an extension to a linter such as flake8-pyi (https://github.com/ambv/flake8-pyi) or something standalone

# Syntax

* [X] Suffix .pyi
* [X] Syntax
    * Regular Python files
    * Python version?  ([#8](../issues/8))
    * Reference to PEP 526

# What constructs are typically supported by type checkers

* [X] Which import formats
    * `from x import *` re-imports all names from a file
    * `import x as x` or `from x import y as y` re-exports a name
    * Imported sub-modules are re-exported
    * Otherwise follows standard import semantics
* [X] Module-level fields
* [X] Function definitions
    * Function bodies? ([#7](../issues/7))
* [X] Class definitions
    * Nested classes
* [X] Aliasing
* [X] Platform and Python version checks
    * Supported boolean and comparison operators
    * Parentheses and binding
* [ ] Special features
    * [ ] Enums
    * [X] `classmethod`, `staticmethod`, `abstractmethod`, `property` (including `.setter`), `overload`, `coroutine`
    * [ ] NamedTuple
    * [ ] TypeVar
    * [ ] NewType
* [ ] `__getattr__`, `__setattr__`
* [ ] Module-level `__getattr__()`
* [X] How do type checkers handle unknown constructs?
* [ ] Is `__all__` meaningful in a stub? What does it do?
* [ ] Forward references don't need quotes or a `__future__` import
* [X] How to treat definitions with a leading underscore?
* [X] Callback protocols
* [ ] Module-level asserts
* [ ] @dataclass

# What goes into a stub file

* [X] When to include private attributes
* [X] When to annotate `self` and `cls`
* [X] Whether to follow documented types or types accepted in reality. (Documentation may say a function takes "a list", but really it accepts any sequence or even iterable. What should the stub do?)
* [X] `__getattr__`, `__setattr__`: Don't include if they only allow limited fields
* [X] `__getattr__`: Include more specific methods and attributes as well
* [X] Use underscores and/or @typing.type_check_only for stub-only aliases
* [X] # undocumented
* [X] `__getattr__()` with and without `# incomplete`
* [ ] Protocols

# Style Guide

* [X] Use latest language features, even for older Python versions (e.g. variable annotations for Py 2 code)
* [X] Generally follow PEP 8, but with a few changes to make stubs more compact
* [X] Line length 130 characters
* [X] Function bodies should be just `...` (per above) and one the same line as the colon
* [X] Don't use empty lines between functions, names, fields on a method or class level
* [X] Use one empty line for grouping and between classes (except for body-less classes)
* [X] No docstrings
* [X] Omit unnecessary details, such as actual default values for function parameters
* [X] Use explicit `Optional[]`, instead of a `None` default
* [X] Use `float` instead of `Union[int, float]`
* [X] Prefer protocols and abstract types (`Mapping`, `Sequence`, `Iterable` etc.) in arguments and concrete types (`List`, `Dict` etc.) in return values
* [X] Avoid Union return types
* [X] Py 2: `unicode` vs `Text`
* [X] Py 3 only stubs: Don't use `Text`
* [X] Don't use quotes around forward references
* [X] Don't include `__all__`
* [X] Instances of a private class returned from a function: The stub should contain a public, stub-only class
* [X] Use `foo: int` without assignment for module-level attribute
* [ ] Use class-based syntax for NamedTuple and TypedDict

# Distributing

* [X] reference to PEP 561
* [X] Mention typeshed

# Existing Tooling

## Type Checkers

* [X] [mypy](http://www.mypy-lang.org/)
* [X] [pytype](https://github.com/google/pytype)
* [X] [pyre](https://pyre-check.org/)
* [X] [PyCharm](https://www.jetbrains.com/pycharm/)

## Other Tools

* [X] Linting: https://github.com/ambv/flake8-pyi
* [X] Formatting: https://github.com/ambv/black
