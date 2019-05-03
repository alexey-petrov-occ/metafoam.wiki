Welcome to the ketepflow wiki!

# Development tips

1. _Flat is better than nested_ according to the [Zen of Python](https://www.python.org/dev/peps/pep-0020/). Let's keep the _meta-model_ **flat** as long as possible. Later on, it will be much easier to build different business logic on top of the same _meta-model_.
1. Keep _meta-model_ extraction techniques programming language agnostic. Don't use file extensions for executable script to indicate which language is used for its implementation. Use modern IDEs, like [VS Code](https://code.visualstudio.com/), for syntax highlighting.