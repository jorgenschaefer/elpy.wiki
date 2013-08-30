## Editing

```
TAB         ac-trigger-key, indentation, etc.
<backspace> python-indent-dedent-line-backspace
<backtab>   python-indent-dedent-line
C-c <       python-indent-shift-left
C-c >       python-indent-shift-right
C-c C-i     yasnippet-expand
C-;         iedit-mode
```

## Navigation

```
M-n, C-down elpy-forward-definition
M-p, C-up   elpy-backward-definition
M-a         elpy-nav-backward-statement
M-e         elpy-nav-forward-statement
M-.         elpy-goto-definition
C-c C-f     find-file-in-project
C-c C-j     idomenu
C-c C-n     elpy-flymake-forward-error
C-c C-p     elpy-flymake-backward-error
C-c C-o     elpy-occur-definitions
C-c C-q     elpy-show-defun
C-c C-s     elpy-rgrep-symbol
```

## Interactive Shell

```
C-c C-z     python-shell-switch-to-shell
C-c C-c     elpy-shell-send-region-or-buffer
C-M-x       python-shell-send-defun
```

## Documentation

```
C-c C-d     elpy-doc
C-c C-w     elpy-doc-websearch
```

## Code Quality

```
C-c C-t     elpy-test
C-c C-v     elpy-check
```

## Virtualenvs

```
M-x virtualenv-workon
```

## Configuration

```
M-x elpy-clean-modeline
M-x elpy-rpc-restart
M-x elpy-set-backend
M-x elpy-set-project-root
M-x elpy-use-cpython (needs better name?)
M-x elpy-use-ipython
```
