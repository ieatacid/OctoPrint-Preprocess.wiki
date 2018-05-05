Welcome to the OctoPrint-Preprocess wiki!

[Python RegExp reference](https://docs.python.org/2/howto/regex.html#introduction)

Regexp: `(M104 S\d{3}\r\n)|(M109 S\d{3}\r\n)|(M190 S\d{2}\r\n)`
Replacement String: `; DELETED TEMP: $1`

`; DELETED TEMP: M190 S60`

`; DELETED TEMP: M104 S200`

`; DELETED TEMP: M109 S200`