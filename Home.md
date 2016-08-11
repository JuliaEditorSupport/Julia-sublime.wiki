_Notes on maintaining the repo_

**Table of contents**

- [Tests](#tests)
- [List of infix operators](#infix)

<a name="tests"/>
# Tests

Run the `build` command on the `syntax_test_julia.jl` file.


<a name="infix"/>
# List of infix operators

The symbols parsed as infix operators can be found in [julia-parser.scm](https://github.com/JuliaLang/julia/blob/master/src/julia-parser.scm).

Get infix operators from the Julia parser by running the following code in `julia --lisp`

```lisp
(for-each
  (lambda (name)
    (for-each
      (lambda (symb) (print (string symb)))
      (eval name)
    ))
  prec-names)
```

and massage it with python

```python
import re

def lisp_output_to_regex(symb_string):
    symb_string = symb_string[1:-3]
    symbols = symb_string.split('""')
    for symbol in symbols: print(symbol)
    # Escape special regex symbols
    symbols = map(lambda s: re.sub(r'(\.|\\|\+|\*|\?|\[|\^|\]|\$|\(|\)|\{|\}|\=|\!|\<|\>|\||\:|\-)', r'\\\1', s), symbols)
    # Escape XML symbols
    symbols = map(lambda s: s.replace('&', '\\&amp;').replace('<', '&lt;').replace('>', '&gt;'), symbols)
    # `symbols` now contains a list of the fully escaped symbols
    print('(?:', '|'.join(symbols), ')', sep='')

lisp_output_to_regex('"=""+="......"::""."#t') # Feed lisp output into this
```
