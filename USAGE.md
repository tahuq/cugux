# cugux usage

A tiny Python checker: claim audit for JSON Web Tokens, readable in one sitting.

```sh
python -m cugux sample.jwt
```

From code:

```python
from main import run

code = run(["--apply", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N tokens |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
