Welcome to the nim-mode wiki!

## Note (9/5/2016)
company-mode's configuration (adding company-backends) is no longer
required for auto-completion. capf (completion-at-point-function),
which is Emacs's default feature was added and company-mode also
support this feature as backend for auto-completion.

So, you can remove below configuration if you have:

```elisp
(add-to-list 'company-backends
               '(company-nim :with company-nim-builtin))
```

Also `nimsuggest-mode` was newly added. So if you were already using
nim-mode, please take a look nimsuggest's installing section to
activate `nimsuggest-mode`.