# Backends

To get more Python internal information, Elpy uses one of three Python
backends that communicate directly with the interpreter.

- **Rope:** Originally a refactoring library, this provides good
  introspection at the cost of being quite heavyweight.
- **Jedi:** Compared to Rope, Jedi provides slightly fewer features
  and introspection in fewer cases, but is much more lightweight,
  making it useful especially on slower computers.
- **Native:** If neither of those libraries are available, Elpy will
  fall back to some methods implemented in native Python without any
  fancy stuff. This is the fastest backend, but by far also the one
  lacking the most features.
