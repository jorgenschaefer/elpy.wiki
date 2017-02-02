Various small configuration options.

# Basic Options

A basic configuration with all options enabled would look like this:

```Lisp
(when (require 'elpy nil t)
  (elpy-enable))
```

# Elpy Config

Elpy uses Emacs’ built-in customization interface. Just run `M-x elpy-config` to configure it.

# Configuring the backend

When you have both rope and jedi installed you may want to use jedi for auto completion but still leave rope installed for it's refactoring support. However by default elpy will pick rope as backend. You can permanently prefer jedi by setting `elpy-rpc-backend` in your `.emacs`:

```
(setq elpy-rpc-backend "jedi")
```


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
