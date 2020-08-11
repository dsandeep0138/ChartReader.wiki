Match this regex to ignore all the noisy text in the image. The texts that's left are the possible legends.

```python
regex = re.compile(r"""

    ^            # Match beginning of the string
    (            # Start capturing group
    
    [(+-]        # Match can have '(' at the beginning (as in (33.7)), or '+' (as in +29.3)
                 # or '-' (as in -12).
                 
    *?           # * denotes that there can be multiple instances of '(', '+', '-' i.e., (+24.9) is a valid match
                 # ? denotes that '(', '+', '-' are optional i.e., a simple 24.9 is also a valid match
    
    (            # Start capturing group
    \d+          # Match [0-9] one or more times i.e., match a numeric value
    )?           # ? here denotes that having a number before decimal point is optional i.e., .7 is a valid match
    
    (?:          # Start non-capturing group to account for decimal value
    \.           # Match decimal
    \d+          # Match [0-9] one or more times
    )*?          # * here denotes that decimal points can be multiple i.e., 35.67.456 is a valid match
                 # ? denotes that decimal is optional i.e., a numeric value 35489 is a valid match
    
    [-%) ]*?     # Float value followed by '-' (to account for axis ticks), '%', ')' or a ' ' are valid
                 # i.e, 78- is a valid match. Also, +94% is a valid match
                 # * denotes that there can be multiple instances of '(', '-', '%' i.e., (907%) is a valid match
                 # ? denotes that '(', '+', '-' are optional i.e., a simple 24.9 is also a valid match
                 
    )*           # * denotes that there are multiple matches of float values i.e., 23.5 67.8 12 is a valid match
    $            # End matching of the string

    """, re.VERBOSE)
```