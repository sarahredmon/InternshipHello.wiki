# Validating an email address with regular expressions
## Example
```
^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$
```
# Explanation
- `^` : Start of line
- `[]`: A single character within square brackets will match
- `+` : one or more of the preceeding must match
- `@` : this is just the @ character, which must match
- `\.` : this is an "escape character" requiring a match of "."
- `{2,}`: what goes inside the curly brackets is a range of the number of times that the previous condition must match.  The form is `{min, max}`.  The maximum is left blank in the example, which means there is no maximum (the comma is required, even if there is no maximum)
- `$` : End of Line

What this expression means is that:
- only a single line of text will pass validation
- a text string must appear, allowing only letters, numbers, and the following characters: `. _ % + -`
- an `@` must appear after the initial text
- a second text string must come next, allowing only letters, numbers and the following characters: `. -`
- Finally, a string of at least two characters must be at the end, containing only letters

This regular expression would allow `test@test.com` but not `apple` or `@@b.info` or `#pokemon` 
## Sources
- [regular-expressions.info's explanation of email address validation](https://www.regular-expressions.info/email.html#:~:text=If%20you%20can%20only%20use,too%20short%20or%20too%20long.) [Slight modifications made to example]