Instead of images, you can use font icons.  
The advantage is that you can change the icon color in `company-box`.  
Also, there are many icons available with `icons-in-terminal`

Please visit [icons-in-terminal page](https://github.com/sebastiencs/icons-in-terminal) and follow the instruction to install it.  
If you are on windows or another system where the installation script failed, you just need to install `build/icons-in-terminal.ttf` and add `build/icons-in-terminal.el` in your `load-path`

Then you can set the following variables:
```el

(setq company-box-icons-unknown 'fa_question_circle)

(setq company-box-icons-elisp
   '((fa_tag :face font-lock-function-name-face) ;; Function
     (fa_cog :face font-lock-variable-name-face) ;; Variable
     (fa_cube :face font-lock-constant-face) ;; Feature
     (md_color_lens :face font-lock-doc-face))) ;; Face

(setq company-box-icons-yasnippet 'fa_bookmark)

(setq company-box-icons-lsp
      '((1 . fa_text_height) ;; Text
        (2 . (fa_tags :face font-lock-function-name-face)) ;; Method
        (3 . (fa_tag :face font-lock-function-name-face)) ;; Function
        (4 . (fa_tag :face font-lock-function-name-face)) ;; Constructor
        (5 . (fa_cog :foreground "#FF9800")) ;; Field
        (6 . (fa_cog :foreground "#FF9800")) ;; Variable
        (7 . (fa_cube :foreground "#7C4DFF")) ;; Class
        (8 . (fa_cube :foreground "#7C4DFF")) ;; Interface
        (9 . (fa_cube :foreground "#7C4DFF")) ;; Module
        (10 . (fa_cog :foreground "#FF9800")) ;; Property
        (11 . md_settings_system_daydream) ;; Unit
        (12 . (fa_cog :foreground "#FF9800")) ;; Value
        (13 . (md_storage :face font-lock-type-face)) ;; Enum
        (14 . (md_closed_caption :foreground "#009688")) ;; Keyword
        (15 . md_closed_caption) ;; Snippet
        (16 . (md_color_lens :face font-lock-doc-face)) ;; Color
        (17 . fa_file_text_o) ;; File
        (18 . md_refresh) ;; Reference
        (19 . fa_folder_open) ;; Folder
        (20 . (md_closed_caption :foreground "#009688")) ;; EnumMember
        (21 . (fa_square :face font-lock-constant-face)) ;; Constant
        (22 . (fa_cube :face font-lock-type-face)) ;; Struct
        (23 . fa_calendar) ;; Event
        (24 . fa_square_o) ;; Operator
        (25 . fa_arrows)) ;; TypeParameter
      )

```

To change icons from default ones set `company-box-icons-alist` either to `company-box-icons-icons-in-terminal` for icons-in-terminal or to `company-box-icons-all-the-icons` for all-the-icons.

There is a possibility to modify icon configs in detail(by overriding configs from `company-box-icons.el`), example below is a modified config for all-the-icons:

```el

(setq company-box-icons-all-the-icons
      `((Unknown . ,(all-the-icons-faicon "cog" :height 0.85 :v-adjust -0.02))
        (Text . ,(all-the-icons-octicon "file-text" :height 0.85))
        (Method . ,(all-the-icons-faicon "cube" :height 0.85 :v-adjust -0.02))
        (Function . ,(all-the-icons-faicon "cube" :height 0.85 :v-adjust -0.02))
        (Constructor . ,(all-the-icons-faicon "cube" :height 0.85 :v-adjust -0.02))
        (Field . ,(all-the-icons-material "loyalty" :height 0.85 :v-adjust -0.2))
        (Variable . ,(all-the-icons-material "loyalty" :height 0.85 :v-adjust -0.2))
        (Class . ,(all-the-icons-faicon "cogs" :height 0.85 :v-adjust -0.02))
        (Interface . ,(all-the-icons-material "control_point_duplicate" :height 0.85 :v-adjust -0.02))
        (Module . ,(all-the-icons-alltheicon "less" :height 0.85 :v-adjust -0.05))
        (Property . ,(all-the-icons-faicon "wrench" :height 0.85))
        (Unit . ,(all-the-icons-material "streetview" :height 0.85))
        (Value . ,(all-the-icons-faicon "tag" :height 0.85 :v-adjust -0.2))
        (Enum . ,(all-the-icons-material "library_books" :height 0.85))
        (Keyword . ,(all-the-icons-material "functions" :height 0.85))
        (Snippet . ,(all-the-icons-material "content_paste" :height 0.85))
        (Color . ,(all-the-icons-material "palette" :height 0.85))
        (File . ,(all-the-icons-faicon "file" :height 0.85))
        (Reference . ,(all-the-icons-faicon "cog" :height 0.85 :v-adjust -0.02))
        (Folder . ,(all-the-icons-faicon "folder" :height 0.85))
        (EnumMember . ,(all-the-icons-material "collections_bookmark" :height 0.85))
        (Constant . ,(all-the-icons-material "class" :height 0.85))
        (Struct . ,(all-the-icons-faicon "cogs" :height 0.85 :v-adjust -0.02))
        (Event . ,(all-the-icons-faicon "bolt" :height 0.85))
        (Operator . ,(all-the-icons-material "streetview" :height 0.85))
        (TypeParameter . ,(all-the-icons-faicon "cogs" :height 0.85 :v-adjust -0.02))
        (Template . ,(all-the-icons-material "settings_ethernet" :height 0.9)))
      company-box-icons-alist 'company-box-icons-all-the-icons)

```
