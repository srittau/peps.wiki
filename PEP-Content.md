This page collects ideas for the content of the Type Stubs PEP. Please add to and adjust ideas freely.

# Introduction

* [ ] What are type stubs
* [ ] What this PEP can do for type checker authors
    * But checkers are free to deviate
    * But it would be nice if deviation would be documented
* [ ] What this PEP can do for stub authors

# What constructs are typically supported by type checkers

* [ ] Stub files can use syntax from newer Python versions
* [ ] Which import formats
    * Re-exporting
* [ ] Module-level fields
* [ ] Function definitions
* [ ] Class definitions
* [ ] Aliasing
* [ ] Platform and Python version checks
    * Supported boolean and comparison operators
    * Parentheses and binding
* [ ] Special features
    * Enums
    * `classmethod`, `staticmethod`, `abstractmethod`, `property`, `overload`
* [ ] How do type checkers handle unknown constructs?

# What goes into a stub file

* [ ] When to include private attributes
* [ ] When to annotate `self` and `cls`

# Style Guide

* [ ] Use latest language features, even for older Python versions (e.g. variable annotations for Py 2 code)
* [ ] Omit unnecessary details, such as actual default values for function parameters

# Existing Tooling

* [ ] Linting: https://github.com/ambv/flake8-pyi
* [ ] Formatting: https://github.com/ambv/black
