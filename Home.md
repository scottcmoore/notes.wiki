Welcome to the notes wiki!

just a place to keep notes to myself

## stupid bash tricks

rename files starting with a space:
`for file in \ *; do mv "$file" "${file#\ }" ; done`

prepend all filenames with an underscore:
`for file in *; do mv "$file" "_${file}"; done`