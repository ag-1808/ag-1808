# Hi, I'm Ayaan Gupta

I build Python tools for reviewing Jupyter notebooks. My starting point is a question from my own coursework. What can I catch before someone else tries to run my notebook?

## [Notebook Check](https://github.com/ag-1808/notebook-check)

A command-line tool that reads saved notebooks without running their cells. It flags issues such as out-of-order execution counts, oversized outputs and imports that may be missing from the current environment.

I tried it on five notebooks from [Coding Café](https://github.com/ag-1808/coding-cafe), my FM102 coursework. In [Lab 6](https://github.com/ag-1808/coding-cafe/blob/main/lab6.ipynb), the saved execution count drops from 17 to 3 at cell 42. That gives me a specific place to check whether restarting the kernel changed the notebook's state.

[Try the examples](https://github.com/ag-1808/notebook-check#try-it) · [See the tests](https://github.com/ag-1808/notebook-check/actions) · [Report a problem](https://github.com/ag-1808/notebook-check/issues/new)

## Selected upstream pull requests

I use small examples and regression tests to show where a conversion changes a notebook's contents. Each link shows the current review status.

- [Jupyter nbformat #494](https://github.com/jupyter/nbformat/pull/494) — Proposed a fix for PDF output lost when converting notebooks between formats v3 and v4.
- [Jupyter nbconvert #2384](https://github.com/jupyter/nbconvert/pull/2384) — Reproduced broken file links in Lab and Classic HTML exports and proposed a fix for attribute spacing and case.
- [Traitlets #1020](https://github.com/ipython/traitlets/pull/1020) — Documented how mutable defaults behave in custom trait types.

[All my public pull requests](https://github.com/pulls?q=is%3Apr+author%3Aag-1808+is%3Apublic)
