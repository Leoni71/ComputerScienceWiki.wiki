# Summary of  Regular Expression

### `[]` Disjunction (square brackets)
`[Hh]ello` matches "hello", "Hello"

`[0123456789]` or `[0-9]` matches any digits

`[A-Z]` matches an upper case letter

`[a-z]` matches an lower case letter

`[A-Za-z]` matches all of the alphabetial characters

`[ !]` matches a space or an exclamation

### `^` Negations & Startwith
**carat means negation only when it's the first in []**

`[^A-Z]` matches not an upper case letter

`[^Ss]` matches neither 'S' nor 's'
 
`[^e^]` matches neither 'e' nor '^'

**carat means start of a string**

^[A-Z] matches "Palo", "Apple"...(where the first character is an upper case letter)

### `$` End with
`\.$` matches end up with a "."

`.$` matches end up with anything.

### `|` Disjunction also
`a|b|c` = `[abc]`

### `?` Previous char **optional**
`colou?r` matches "color", "colour"

### `*` **0 or more** of previous char
`oo*h!` matches "oh!", "ooh!" 

### `+` **1 or more** of previous char
`o+h!` matches "oh!", "ooh!", "oooh!"...

### `.` Anything
`beg.n` matches "begin", "begun", "beg3n"...


