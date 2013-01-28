## Indentation and Filling

```
TAB          Indent line or region, or complete
RET          Newline without indentation
C-j          Newline with indentation
C-c <        Shift indentation of line or region left
C-c >        Shift indentation of line or region right
C-M-q        Re-indent the current expression
M-q          Fill the current comment or string
```

## Python Shell Interaction

Emacs can run a Python interpreter in a separate buffer for
interactive work.

```
C-c C-z      Switch to a Python interpreter

C-M-x        Send the current class or function to the interpreter
C-c C-c      Send the current region (if active) or buffer to the interpreter
```

## Template Support

Complete Yasnippet templates.

```
C-c C-i      Expand Yasnippet template
```

## Virtual Environment Support

Easily switch between virtual environments. You will need to restart
any inferior Python shell or Pymacs interaction after switching a
virtual environment.

```
C-c C-e      Create, activate or switch to a virtual environment
C-u C-c C-e  Deactivate the current virtual environment
```

## Code Navigation

Navigate quickly through your source file and project.

```
C-c C-j      Jump to a definition in the current buffer
C-c C-o      Show an outline of definitions in the current buffer
C-c C-f      Find a file in the current project
C-c C-g C-d  Go to the definition of the function at point
C-c C-g C-c  Find callers of the function at point
C-c C-g C-i  Find implementations of the function at point
C-c C-g C-g  Jump to the global variable used at point

C-M-up       Move to the last opening paren
M-a          Move one statement backwards
M-e          Move one statement forwards
```

## Documentation

Browse documentation quickly, either from Python directly or from the
web.

```
C-c C-v      Run a python checking program (e.g. pyflakes)

C-c C-d      Show documentation of the object at point
C-c C-w C-s  Search the Python web documentation
C-c C-w C-w  Browse the Python web documentation
```

## Test running

Run tests using nosetests with a quick keyboard command.

```
C-c C-s      Run all tests
C-c C-t m    Test the current module
C-c C-t o    Test the current unit
```

## Other Tweaks

The following would overwrite keys that can get in the way when using
auto-complete-mode. I found it's better to just get used to having
a-c-mode around, but if it really annoys you, use these.

```Lisp
(define-key ac-completing-map (kbd "<up>") nil)
(define-key ac-completing-map (kbd "<down>") nil)
(define-key ac-completing-map (kbd "RET") nil)
(define-key ac-completing-map (kbd "<return>") nil)
```
