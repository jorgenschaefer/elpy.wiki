Various small configuration options.

# Basic Options

A basic configuration with all options enabled would look like this:

```Lisp
(when (require 'elpy nil t)
  (setq python-check-command "python-check.sh")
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
