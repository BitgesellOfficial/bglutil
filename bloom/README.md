bloom
=====

[![Build Status](https://github.com/BitgesellOfficial/bglutil/actions/workflows/go.yml/badge.svg)](https://github.com/BitgesellOfficial/bglutil/actions)
[![ISC License](http://img.shields.io/badge/license-ISC-blue.svg)](http://copyfree.org)
[![Go Reference](https://pkg.go.dev/badge/github.com/bitgesellofficial/bglutil/bloom.svg)](https://pkg.go.dev/github.com/bitgesellofficial/bglutil/bloom)

Package bloom provides an API for dealing with bitcoin-specific bloom filters.

A comprehensive suite of tests is provided to ensure proper functionality.  See
`test_coverage.txt` for the gocov coverage report.  Alternatively, if you are
running a POSIX OS, you can run the `cov_report.sh` script for a real-time
report.

## Installation and Updating

```bash
$ go get -u github.com/bitgesellofficial/bglutil/bloom
```

## Examples

* [NewFilter Example](https://pkg.go.dev/github.com/bitgesellofficial/bglutil/bloom#example-NewFilter)
  Demonstrates how to create a new bloom filter, add a transaction hash to it,
  and check if the filter matches the transaction.

## License

Package bloom is licensed under the [copyfree](http://copyfree.org) ISC
License.
