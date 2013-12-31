Various small configuration options.

# Basic Options

A basic configuration with all options enabled would look like this:

```Lisp
(when (require 'elpy nil t)
  (elpy-enable)
  (elpy-clean-modeline))
```

# Auto-Complete

The following would overwrite keys that can get in the way when using
auto-complete-mode. I found it's better to just get used to having
a-c-mode around, but if it really annoys you, use these.

```Lisp
(define-key ac-completing-map (kbd "<up>") nil)
(define-key ac-completing-map (kbd "<down>") nil)
(define-key ac-completing-map (kbd "RET") nil)
(define-key ac-completing-map (kbd "<return>") nil)
```


# Configuring the backend

When you have both rope and jedi installed you may want to use jedi
for auto-completion but still leave rope installed for it's
refactoring support.  However by default elpy will pick rope as
backend requiring you to type `M-x elpy-set-backend jedi` every time.
You can permanently prefer jedi by setting `elpy-rpc-backend` in your `.emacs`:

```
(setq elpy-rpc-backend "jedi")
```


# Configuring the syntax checker (flake8)

elpy uses flake8 for syntax checking.  This is a wrapper around pep8, PyFlake and Ned Batchelder’s McCabe script.  You can change the flake8 settings globally by editing its config file.  For windows the filename is `~/.flake8` and all other operating systems it is `~/.config/flake8`.  The flake8 config options are located in the flake8 docs [here](http://flake8.readthedocs.org/en/latest/config.html#global).  As an example, you can change the max default line length from 79 to 99 on linux by `C-x C-f`  `~/.config/flake8` then edit the config file to be:

```
[flake8]
max-line-length = 99
```

