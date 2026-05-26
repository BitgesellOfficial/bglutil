bglutil
=======

[![Build Status](https://github.com/BitgesellOfficial/bglutil/actions/workflows/go.yml/badge.svg)](https://github.com/BitgesellOfficial/bglutil/actions/workflows/go.yml)
[![ISC License](https://img.shields.io/badge/license-ISC-blue.svg)](http://copyfree.org)
[![Go Reference](https://pkg.go.dev/badge/github.com/bitgesellofficial/bglutil.svg)](https://pkg.go.dev/github.com/bitgesellofficial/bglutil)

Package bglutil provides Bitgesell-specific convenience functions and types.
A comprehensive suite of tests is provided to ensure proper functionality.  See
`test_coverage.txt` for the gocov coverage report.  Alternatively, if you are
running a POSIX OS, you can run the `cov_report.sh` script for a real-time
report.

This package is maintained for Bitgesell projects and can also be used as a
standalone package for projects needing the utility functionality provided.

## Installation and Updating

```bash
$ go get -u github.com/bitgesellofficial/bglutil
```

## Development

Run the package test suite with:

```bash
$ go test ./...
```

## License

Package bglutil is licensed under the [copyfree](http://copyfree.org) ISC
License.
