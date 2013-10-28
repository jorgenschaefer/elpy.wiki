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
You can permanently prefer jedi using a hook instead:

```Lisp
(add-hook 'elpy-mode-hook (lambda () (elpy-set-backend "jedi")))
```
