Welcome to Elpy, the Emacs Lisp Python Environment. This user manual
assumes that you have elpy installed and running. If you don’t, look
at the [[Installation]] instructions! Also, this manual assumes some
Emacs knowledge. Do the tutorial if you get confused.

# First Steps

Elpy is only active in Python buffers. To test Elpy, create a new
directory first for your project, and then open an empty Python file
inside that directory.

You need that directory because some of Elpy’s features require
project-specific configuration. I will talk about projects and project
roots again in a bit, for now if Elpy asks for a project root, just
pick the directory you just created.

## Complete As You Type

Inside the Python source file, you can now just start typing Python
source. Elpy will offer possible completions as you type, which you
can activate using `TAB`. If you wait for a moment, you’ll get a
drop-down menu with completions and their associated docstrings if
available.

Also note that Elpy will try and give you a hint about the arguments
the current function call wants in the minibuffer.

When you save your file (or wait quite a while), Elpy will also
highlight lines with errors for you.

# Editing Helpers

When editing code, most of the normal editing commands of Emacs keep
working. In addition, `TAB` and `backspace` at the beginning of a like
are indentation-aware and indent and dedent the line. You can also
shift the region left or right using the `C-c <` and `C-c >` keys.

`M-q` will fill both comments and code, though the results for code
are not always as readable as splitting them up one per line could be.
Use your own judgement there.

Finally, Elpy provides two very powerful editing packages.

## Snippet Expansion

`C-c C-i` expands a so-called “snippet” at point. Snippets are
interactive templates of recurring code. Try it: Type `class` and then
`C-c C-i`. Be sure to add some arguments to the constructor to see the
full power of this little helper.

## Simultaneous Editing

`M-,` on any symbol will start `iedit-mode`. This mode will select all
occurrences of this string in the current buffer. Then, editing any of
those occurrences will edit all others as well. This is a handy tool
for refactoring. `M-,` again leaves the mode.

You can select any string you like if you have a region active when
entering `iedit-mode`. You can combine it with narrowing (`C-x n n`
and `C-x n w`) to edit only specific parts of a file. Particularly
useful, `C-x n d` will narrow to the current function.

# Navigation

Just as with editing, the normal Emacs navigation commands work in
Python as well. So `C-M-u` will jump to the closest opening
parenthesis, `C-s` will start an interactive search, etc. Elpy adds a
number of features over those basic commands.

`M-n` and `M-p` (as well as `<C-down>` and `<C-up>`) will jump to the
next and previous definition (class or function), making for a quick
walk through the file. Even quicker, you can use `C-c C-j` to get a
search-as-you-type completed prompt of all definitions in the current
file, so you can jump directly there.

`C-c C-o` will open a new buffer with the outline of all definitions
in the current buffer, allowing you to skim over it and jump directly
to the definition you are interested in.

If you have flymake configured and your buffer contains errors, you
can navigate between them using `C-c C-n` and `C-c C-p`, which will
not only jump to the next or previous flymake error, but also display
the reason for the error in the minibuffer.

And if you have run a check on your current buffer using `C-c C-v`,
ran a test suige using `C-c C-t`, or have run a compilation-type
command using `compile` and `recompile`, you can use `M-g M-n` and
`M-g M-p` to navigate between errors displayed by that command.

And if you are confused as to where you are, you can use `C-c C-q` to
get the current class and method shown in the mode line.

Finally, a cross-file feature, you can use `M-.` to jump to the
definition of the symbol at point, if that can be found.

# Projects

Let’s go back to the projects I mentioned earlier. A number of Elpy’s
features assume your files exist in a “project”, which is basically a
directory tree under a “project root”. This is incredibly useful for
most projects, it just happens that the requirement can be annoying
for a quick edit in a temporary file.

When you open a new Python file, elpy will try to guess the
appropriate project root. If it can’t figure it out on its own, it
will ask you. If you abort that query with a `C-g`, it will simply not
have a project root, which will disable a few features.

You can see the project root using `C-h v elpy-project-root`. If you
dislike Elpy’s choice, you can change it at any time using
`M-x elpy-set-project-root‘.

## Project Navigation

Whenever you are in a Python buffer, you can use `C-c C-f` to get a
search-as-you-type query for a file within your project directory to
open. This is a very fast way to navigate your project tree.

If you like a browseable directory listing, you can use Emacs’ `M-x
speedbar` to achieve that.

Finally, you can use `C-c C-s` to search for the symbol at point in
your whole directory. It will open a new window from which you can
quickly jump to the matches. If you pass a prefix argument using `C-u
C-c C-s`, the new window will only display definitions, not all
occurrences.

# Interactive Shell

When writing Python, it can be extremely useful to quickly test some
code in a Python shell. `C-c C-z` will switch to an existing Python
process, or start one if none is around.

From a Python buffer, you can use `C-c C-c` to send the current buffer
(or region, if active) to the subprocess. Alternatively, `C-M-x` will
send the current defun only.

If you want to use ipython as your subprocess, you can do so with `M-x
elpy-use-ipython` before starting the subprocess. The slightly
misnamed `M-x elpy-use-cpython` reverses this.

# Documentation

Elpy gives three basic ways of accessing Python documentation.

`C-c C-d` will show documentation on the symbol at point, if any. With
a prefix argument, `C-u C-c C-d`, the same function will run Pydoc on
the symbol at point. Finally `C-c C-w` will do a websearch on the
`doc.python.org` website for a symbol.

# Code Quality: Checks and Tests

Elpy integrates with nosetests. `C-c C-t` will run nose on your
project, giving you a buffer with the output. If you are in your test
file, `C-u C-c C-t` will run nosetest only on the current test, while
`C-u C-u C-c C-t` will run nose on the current file.

`C-c C-v` will run a code checker on the current buffer. If you use
the `python-check.sh` program that comes with Elpy (as per
installation instructions), that will run both `pep8` and `pyflakes`
for you. You can then jump to errors using `M-g n` and `M-g p`. These
should be the same as flymake highlights in your buffer, though.

# Refactoring

When Rope is installed, Elpy can provide some refactoring options. Use
`C-c C-r` to bring up a dialog that lets you select a refactoring
action. This is context sensitive. You get different options depending
on whether you are on a symbol or not, on an import statement or not,
and on whether you have an active region.

# Virtualenv

Elpy integrates with virtualenv. `M-x virtualenv-workon` will ask for
a virtualenv to use. Elpy will restart the interactive interpreter to
use that virtualenv, and also ask if the backend should be restarted
to use it. This is important to allow elpy find possible completions
for libraries in the virtualenv. Beware that you need the elpy module
and the backend installed in your virtualenv to make that work. `M-x
virtualenv-deactivate` deactivates the current virtualenv again.

# Configuration Options

While running Elpy, you can change the backend (rope, jedi, native)
using `M-x elpy-set-backend`. You can also change the project root at
any time using `M-x elpy-set-project-root`. And if you want, you can
also restart Elpy using `M-x elpy-rpc-restart`.

And if your modeline is too cluttered because of all the modes, `M-x
elpy-clean-modeline` will clean it up for you.

# Credits

For simplicity, I attributed all features above to Elpy. That is
pretty rude of me, as many things are thanks to almost a dozen third
party packages for Emacs that Elpy uses to provide the features.
Thanks to the authors of those packages for the awesome work!
