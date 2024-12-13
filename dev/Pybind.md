---
title: Pybind
---
## Workflow

1. Implement functionalities in C++
2. Wrap the modules in a new wrapper file (`ExampleClass.cpp` → `py11_example_class.cpp`)
   * Module naming scheme: `ExampleClass.cpp` → `_example_class`
   * See [pybind11 documentation](https://pybind11.readthedocs.io/en/stable/)
3. Add module to the Python build in `CMakeLists.txt`
4. Add module to Python directory (`example_class.py`)
   * Contains one line: `from _example_class import *`
5. Add module to ext_modules list in `setup.py`