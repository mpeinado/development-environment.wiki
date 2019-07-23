EditorConfig helps maintain consistent coding styles for multiple developers working on the same project across various editors and IDEs.

https://editorconfig.org/


## .editorconfig

`# top-most EditorConfig file`
`root = true`

`# Every file`
`[*]`
`indent_style = tab`
`tab_width = 4`
`charset = utf-8`
`trim_trailing_whitespace = true`
`insert_final_newline = true`

`# controls how line breaks are represented`
`end_of_line = lf`

`# editorconfig-tools is unable to ignore longs strings or urls`
`max_line_length = 9999`
