Welcome to the KETEPFlow wiki!

# Requirements
1. It should be possible to populate the _meta-model_ items both automatically (via corresponding scripts) or manually. This comes from the fact that some OpenFOAM entities could be difficult to formalize. Therefore, a way to incorporate _manual_ description should be supported.
1. It should be possible to define some _meta-model_ items outside of the public repository. This comes from the fact that some OpenFOAM items could be proprietary. Such proprietary descriptions need not come to the public repo and _meta-model_ should provide a way to extend it from outside (something like a plugin system).  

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