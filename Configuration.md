Various small configuration options.

# Basic Options

A basic configuration with all options enabled would look like this:

```Lisp
(when (require 'elpy nil t)
  (elpy-enable))
```
## Lazy loading

The default configuration asserts that elpy package loads in every emacs begin. This does not represent a problem for emacs-server users. On the other hand, some users prefer to use autoload in order to load packages only when they are needed, so the emacs startup time is not affected always by the elpy loading delay.

`elpy-enable` defines some hooks that need to be run before the `python-mode` is loaded, so the command shouldn't be executed in the `python-mode-hook` because in that moment the other hooks may have already executed.

For those use cases it is recommended the following configuration thanks to @galaunay:

```
(defun enable-elpy-once ()
  (elpy-enable)
  (advice-remove 'python-mode 'enable-elpy-once))
(advice-add 'python-mode :before 'enable-elpy-once)
```

## use-package configuration

[use-package](https://github.com/jwiegley/use-package) is a very popular package that allows to use other peoples' configurations, group al package's configuration in a single place, autoload packages with (hooks, bind-keys, commands). A recommended configuration for elpy with use-packages may be:

```
(use-package elpy 
  :ensure t
  :defer
  :init
  (defun enable-elpy-once ()
    (elpy-enable)
    (advice-remove 'python-mode 'enable-elpy-once))
  (advice-add 'python-mode :before 'enable-elpy-once)
  :config
  (setq python-shell-interpreter "jupyter"
	python-shell-interpreter-args "console --simple-prompt"
	python-shell-prompt-detect-failure-warning nil
	elpy-rpc-python-command "python3"
	python-check-command "pyflakes"
	flycheck-python-flake8-executable "flake8")
  (add-to-list 'python-shell-completion-native-disabled-interpreters "jupyter"))
```

# Elpy Config

Elpy uses Emacs’ built-in customization interface. Just run `M-x elpy-config` to configure it.

# Configuring the syntax checker (flake8)

elpy uses flake8 for syntax checking. This is a wrapper around pep8, PyFlake and Ned Batchelder’s McCabe script.  You can change the flake8 settings globally by editing its config file.  For windows the filename is `~/.flake8` and all other operating systems it is `~/.config/flake8`.  The flake8 config options are located in the flake8 docs [here](http://flake8.readthedocs.org/en/latest/config.html#global).  As an example, you can change the max default line length from 79 to 99 on linux by `C-x C-f`  `~/.config/flake8` then edit the config file to be:

```
[flake8]
max-line-length = 99
```
# Using a virtualenv

There are two options. Suppose that you have a virtualenv folder located at /home/user/myenv. You can either edit the `~/.emacs` file and add the following lines to load it:
```
(elpy-enable)
(pyvenv-activate "/home/user/myenv")
```
Or `M-x` and run elpy-config. Navigate to Pyvenv > Pyvenv Activate and then type `/home/user/myenv` into the field pyvenv-activate. Go back to Elpy Configuration buffer and C-x to save your setting.

The virtual environment myenv will be loaded automatically the next time you start Emacs.
