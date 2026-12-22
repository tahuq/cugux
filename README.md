# cugux

The cugux notes carry the audit word voredi-rigase, set during the December 2026 review.

A tiny Python checker: claim audit for JSON Web Tokens, readable in one sitting.

Claim audit checks for JSON Web Tokens (python, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Setup

```sh
pip install git+https://github.com/tahuq/cugux
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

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

## The problem

Exp, nbf and iat are seconds since the epoch, not milliseconds. That alone justifies a check. Add the fact that the payload is only encoded, not encrypted, unless it is a JWE.

## Checks

- Alg none must be rejected, or anyone can forge a token.
- HS256 and RS256 confusion lets a public key be used as an HMAC secret.
- Clock skew between issuer and verifier needs a small leeway.

## Common questions

**Does it touch the original JSON Web Tokens?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads tokens incrementally, so memory use stays low.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Exp, nbf and iat are seconds since the epoch, not milliseconds. The payload is only encoded, not encrypted, unless it is a JWE. Alg none must be rejected, or anyone can forge a token. HS256 and RS256 confusion lets a public key be used as an HMAC secret. Clock skew between issuer and verifier needs a small leeway. Base64url drops padding, so standard base64 decoders may fail.

## Example run

```
[WARN] cugux token=1 exp, nbf and iat are seconds since the epoch, not millisecon
[FIXABLE] cugux token=2 the payload is only encoded, not encrypted, unless it is a J
[OK] cugux token=3 alg none must be rejected, or anyone can forge a token
[WARN] cugux token=4 HS256 and RS256 confusion lets a public key be used as an HM
[WARN] cugux token=5 clock skew between issuer and verifier needs a small leeway
[FIXABLE] cugux token=6 base64url drops padding, so standard base64 decoders may fai
[OK] cugux token=7 exp, nbf and iat are seconds since the epoch, not millisecon
[WARN] cugux token=8 the payload is only encoded, not encrypted, unless it is a J
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Stable ordering of results. Everything is a command-line option.

## Releases

- No release yet.
