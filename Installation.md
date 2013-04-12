# Installation

## Emacs Side

Elpy requires Emacs 24.

The easiest way to get Elpy is to install it from the Marmalade
package archive. Simply add the following to your `.emacs` file, or
just evaluate it in your `*scratch*` buffer for one-time use:

```Lisp
(add-to-list 'package-archives
             '("marmalade" . "http://marmalade-repo.org/packages/"))
```

Then run `M-x package-refresh-contents` to load the contents of the
new repository. Once this is done, you should be able to run `M-x
package-install RET elpy RET`.

To use elpy, just add the following to your `.emacs`:

```Lisp
(package-initialize)
(elpy-enable)
```

If you want to use IPython (make sure it's installed), add:

```
(elpy-use-ipython)
```

If you find the (Python Elpy yas AC ElDoc Fill) mode line
annoying, also add:

```
(elpy-clean-modeline)
```


## Python side

First, you need the `elpy` package itself:

```
pip install elpy
```

Then you need to decide on whether you want to use rope or jedi, and
install either one:

```
pip install rope
pip install jedi
```

To use the syntax highlighting capabilities, install two more
packages:

```
pip install pyflakes pep8
```
