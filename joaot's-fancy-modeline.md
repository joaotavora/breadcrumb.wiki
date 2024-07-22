I don't use `breadcrumb-mode`, instead I use this.  I use `f9` when I want to see the old "boring" modeline, because I'm missing some information in it. 

Not perfect, but I'm fairly happy with it.  The "right align" business could be done better in recent Emacsen (or maybe not, because of some silly bug).  

```elisp
(add-to-list 'load-path "~/Source/Emacs/breadcrumb") ; My git checkout of breadcrumb
(require 'breadcrumb)

(setq breadcrumb-project-max-length 0.3)
(setq breadcrumb-imenu-max-length 0.3)
(setq breadcrumb-imenu-crumb-separator ">")

(defvar joaot/boring-mode-line mode-line-format)
(put 'joaot/boring-mode-line 'risky-local-variable t)

(defvar joaot/fancy-mode-line
      `(" "
        (:eval (breadcrumb-project-crumbs))
        " "
        (:eval (breadcrumb-imenu-crumbs))
        (:eval (joaot/right-align
                mode-line-modes
                mode-line-misc-info
                '(:propertize "%p%%" 'face 'shadow)
                '(:propertize "  ")
                '(:propertize "L%l" 'face 'shadow)))))

(defun joaot/right-align (&rest stuff)
  (let ((rest (format-mode-line stuff)))
    `(,(propertize " "
                'display `(space :align-to (- right ,(+ 5 (length rest)))))
      ,rest)))

(put 'joaot/fancy-mode-line 'risky-local-variable t)

(defvar flymake-mode-line-counter-format
  `(,(propertize "[" 'face 'shadow)
    flymake-mode-line-error-counter
    flymake-mode-line-warning-counter
    flymake-mode-line-note-counter
    ,(propertize "]" 'face 'shadow)))

(defun joaot/toggle-fancy-modeline ()
  (interactive)
  (if (or (eq mode-line-format 'joaot/fancy-mode-line)
          (ignore-errors
            (memq 'joaot/fancy-mode-line mode-line-format)))
      (setq mode-line-format 'joaot/boring-mode-line)
    (setq mode-line-format 'joaot/fancy-mode-line)))

(setq-default mode-line-format 'joaot/fancy-mode-line)

(global-set-key (kbd "<f9>")  'joaot/toggle-fancy-modeline)
(global-set-key (kbd "C-x i")  'breadcrumb-jump)


;; Local Variables:
;; elisp-flymake-byte-compile-load-path: ("~/Source/Emacs/breadcrumb")
;; End:
```