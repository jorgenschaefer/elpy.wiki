# FAQ

## Q: I get a Python error when using Elpy, what can I do?

**A:** This means the Elpy backend got an error. You can get the full
traceback using `M-: (elpy-rpc "get_traceback")` and see if that
provides further information.

If you are using Rope, make sure you have version 0.9.4 installed.

## Q: Should I use Rope or Jedi?

**A:** This is mostly a matter of personal taste. I found Rope to give
slightly more complete completion results, while Jedi was faster,
especially for larger projects. Your personal experience can vary.
There is no reason not to try both and see which works better for you.
