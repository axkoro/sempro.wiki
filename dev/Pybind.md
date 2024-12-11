---
title: Pybind
---

## Workflow

1. Implement functionalities in C++
2. Wrap the modules in a new wrapper file (`ExampleClass.cpp` → `bind_example_class.cpp`)
   * Module naming scheme: `ExampleClass.cpp` → `_example_class`
3. Add module to the Python build in `CMakeLists.txt`
4. Add module to Python directory (`_example_class.py`)
   * Contains one line: `from _example_class import *` 
5. Add module to ext_modules list in `setup.py` 