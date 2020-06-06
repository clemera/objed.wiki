This page lists example of additional configuration that might be useful to use with objed.

# Workaround for [issue](https://github.com/clemera/objed/issues/74#issue-624189862) with [EXWM](https://github.com/ch11ng/exwm)

```elisp
(add-hook 'exwm-input--event-hook
            (defun +objed-quit ()
              (when objed--buffer
                (objed-quit))))
```
