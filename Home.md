Welcome to the MetaFOAM wiki!

# Rational
OpenFOAM is an open source platform to build finite volume solvers. As a result, the number of solvers it supports is unlimited. As of today, there are no efficient way to build a GUI for all these solvers (including different forks and versions). Absence of freely available GUI makes OpenFOAM adoption difficult. OCC & KETEP are going to come up with a generic approach to build OpenFOAM solver's GUI. The main idea is to "extract" some kind of "meta-model" from OpenFOAM sources that could be used for GUI definition. As a result, GUI for any new solver should be extremely cheap to introduce and maintain. 

# Requirements
1. It should be possible to populate the _meta-model_ items both automatically (via corresponding scripts) and manually. This comes from the fact that some OpenFOAM entities could be difficult to formalize. Therefore, a way to incorporate _manual_ description should be supported.
1. It should be possible to define some _meta-model_ items, outside of the public repository. This comes from the fact that some OpenFOAM items could be proprietary. Such proprietary descriptions need not come to the public repo and _meta-model_ should provide a way to extend it from outside (something like a plugin system).
1. Meta-model should simultaneously support different OpenFOAM forks and versions. As a result, once extracted, corresponding solver's GUI should be "_portable_" across OpenFOAM binaries.

# Extraction OpenFOAM GUI meta-model from its sources
Let's describe as an example solvers that use "_viscosity_" model. Below it is possible to see schematically how "_extraction_" tools are supposed to layout their results to satisfy requirements mentioned above.
![foam2artefacts.plantuml](https://user-images.githubusercontent.com/44889076/59339544-a8a0b200-8d04-11e9-8ec5-8be3ac290108.png)
Corresponding GitHub code can be found [here](https://github.com/alexey-petrov-occ/metafoam/tree/master/artefacts/).

# OpenFOAM meta-model entities
Currently three meta-model entities are identified
1. "_Core_" - represents the underlying OpenFOAM fork/version functionality. For example it describes available transport models and their grouping by categories ("_viscosity_", for example).  
```python
{'transport': {
       'models': [
           {'name': 'A', 'attrs': [
               {'x_attr': {'name': 'x', 'value': 1}},
               {'y_type': {'name': 'y', 'value': '1'}},
           ]},
           {'name': 'B', 'attrs': [
               {'z_attr': {'name': 'z', 'value': False}},
           ]},
           {'name': 'C', 'attrs': []},
       ],
       'categories': [
           {'name': 'K', 'models': ['A']},
           {'name': 'L', 'models': ['A', 'C']},
       ],
   }}
```
2. "_Solver_" - refer to OpenFOAM "core" functionality solver relates on. For example, it could say that it relates on "_viscosity_" transport model.
```python
{'transport': 'L'}
```
3. "_GUI_" - details "_solver_" description against OpenFOAM "_core_" one to satisfy GUI workflow requirements (user should be able to switch between the "models" available for the given "solver" and while corresponding "model" attributes should accept and keep user input)
```python
{'transport': {
       'category': 'L',
       'model': 'C',
       'models': [
           {'name': 'A', 'attrs': [
               {'x_attr': {'name': 'x', 'value': 22}},
               {'y_type': {'name': 'y', 'value': '111'}},
           ]},
           {'name': 'C', 'attrs': [
               {'z_attr': {'name': 'z', 'value': True}},
           ]},
       ],
   }}
```
# Development tips
1. _Flat is better than nested_ according to the [Zen of Python](https://www.python.org/dev/peps/pep-0020/). Let's keep the _meta-model_ **flat** as long as possible. Later on, it will be much easier to build different business logic on top of the same _meta-model_.
1. Keep _meta-model_ extraction techniques programming language agnostic. Don't use file extensions for an executable script to indicate which language is used for its implementation. Use modern IDEs, like [VS Code](https://code.visualstudio.com/), for syntax highlighting.

## Work with git

1. git reset --soft HEAD~STEP - groups STEP commits in one.
2. git commit
3. git push --force

## For Windows users

Use command to fix new line issue:

`git config --global core.autocrlf false`