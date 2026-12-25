# Hi, I'm Ayaan Gupta

I build Python tools for reviewing Jupyter notebooks. My starting point is a question from my own coursework. What can I catch before someone else tries to run my notebook?

## [Notebook Check](https://github.com/ag-1808/notebook-check)

Check a saved notebook in your browser without uploading it or running its cells. The Python CLI also scans folders, checks imports against your environment and generates HTML or JSON reports.

I tried it on five notebooks from [Coding Café](https://github.com/ag-1808/coding-cafe), my FM102 coursework. In [Lab 6](https://github.com/ag-1808/coding-cafe/blob/main/lab6.ipynb), the saved execution count drops from 17 to 3 at cell 42. That gives me a specific place to check whether restarting the kernel changed the notebook's state.

[Try it in your browser](https://ag-1808.github.io/notebook-check/) · [Install the CLI](https://github.com/ag-1808/notebook-check/releases/latest) · [See the tests](https://github.com/ag-1808/notebook-check/actions) · [Report a problem](https://github.com/ag-1808/notebook-check/issues/new)

## Accepted contributions to Pygments

I contributed two syntax highlighting fixes and regression tests. A Pygments maintainer committed both fixes to the upstream repository.

- [VB.NET decimal literals](https://github.com/pygments/pygments/commit/cc23cc7d4c6755d7ef9b1e4f6173daa9ed908a6b) — Keep numbers with digit separators such as `1_234.56` together as one token. [PR #3653](https://github.com/pygments/pygments/pull/3653)
- [Gherkin step arguments](https://github.com/pygments/pygments/commit/a9181665d369bb52a5e1bee5cf33eb863369fd89) — Highlight unquoted numbers in steps as numbers while keeping quoted values as strings. [PR #3652](https://github.com/pygments/pygments/pull/3652)

## Selected upstream pull requests

I use small examples and regression tests to show where a conversion changes a notebook's contents. Each link shows the current review status.

- [Jupyter nbformat #494](https://github.com/jupyter/nbformat/pull/494) — Proposed a fix for PDF output lost when converting notebooks between formats v3 and v4.
- [Jupyter nbconvert #2384](https://github.com/jupyter/nbconvert/pull/2384) — Reproduced broken file links in Lab and Classic HTML exports and proposed a fix for attribute spacing and case.
- [Traitlets #1020](https://github.com/ipython/traitlets/pull/1020) — Documented how mutable defaults behave in custom trait types.

[All my public pull requests](https://github.com/pulls?q=is%3Apr+author%3Aag-1808+is%3Apublic)
