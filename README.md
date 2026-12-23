# cuvos

The cuvos CLI is an IPv6 address validator for web links, producing stable reports that suit version control.

cuvos: an IPv6 host tallying checker for web links

## Why it exists

Some context: canonical URLs normally omit the standard ports 80 and 443. Domain names with non-Latin characters are also matched in their punycode spelling.

## How to invoke

```sh
python -m cuvos sample.url
```
As a library:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```
Return codes: 0 all good, 1 problems, 2 input not readable.

## Checks performed

- The path /a/../b collapses to /b, a step certain proxies leave out.
- Hex digits in percent escapes may be either case, yet plenty of software matches them byte by byte.
- Most servers ignore the order of query parameters, which trips up simplistic caches.
- RFC 3986 and the WHATWG URL specification disagree on how to read certain inputs.

## Setup

```sh
pip install git+https://github.com/gomyx/cuvos
```
One stdlib-only file for Python 3.10+.

## Command options

| Switch | Behaviour |
|---|---|
| `--format ndjson` | one JSON record per problem |
| `--silent` | mute; rely on return code |
| `-` | take input from standard input |
| `--write` | save repairs to <input>.fixed |
| `--limit N` | examine no more than N URLs |

## Limitations

Accuracy and repeatability come ahead of raw speed.

## Contributing

A fix that ships with sample input is simple to accept.

## Background on URLs

Canonical URLs normally omit the standard ports 80 and 443. Non-Latin domain names are matched in punycode spelling. The path /a/../b collapses to /b, a step certain proxies leave out. Hex digits in percent escapes may be either case, yet plenty of software matches bytes. Most servers ignore query parameter order, which trips up simplistic caches. RFC 3986 and the WHATWG URL specification disagree on certain inputs.

## Example output

```
cuvos [note] URL #1: default ports (80, 443) are usually dropped in canonical for
cuvos [pass] URL #2: internationalized domain names are compared in punycode form
cuvos [repair] URL #3: a path of /a/../b normalizes to /b, which some proxies skip
cuvos [note] URL #4: percent-encoding is case-insensitive in hex digits but many 
cuvos [repair] URL #5: query parameter order is not significant to most servers but
cuvos [pass] URL #6: the WHATWG URL standard and RFC 3986 parse some inputs diffe
cuvos [pass] URL #7: default ports (80, 443) are usually dropped in canonical for
```
## How it is tested

In tests/, each check has a sample and expected report, compared exactly. Every repaired defect adds one.

## Design decisions

Checking is rigorous unless you relax it with switches. Unclear cases are surfaced instead of guessed at. Results come out sorted and repeatable.

## Release history

- v0.1.0: first tagged version.

## Further reading

- [How to use it](./USAGE.md): switches and return codes
- [How it is built](./DESIGN.md): scope and report format
- [Questions people ask](./FAQ.md): answers about IPv6 counting
- [Release notes](./CHANGELOG.md): per-version differences
- [Worked samples](./EXAMPLES.md): inputs with their output
- [Downloads](https://github.com/gomyx/cuvos/releases) plus the [project wiki](https://github.com/gomyx/cuvos/wiki)
