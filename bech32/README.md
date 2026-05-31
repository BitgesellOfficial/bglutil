bech32
==========

[![Build Status](https://github.com/BitgesellOfficial/bglutil/actions/workflows/go.yml/badge.svg)](https://github.com/BitgesellOfficial/bglutil/actions)
[![ISC License](http://img.shields.io/badge/license-ISC-blue.svg)](http://copyfree.org)
[![Go Reference](https://pkg.go.dev/badge/github.com/bitgesellofficial/bglutil/bech32.svg)](https://pkg.go.dev/github.com/bitgesellofficial/bglutil/bech32)

Package bech32 provides a Go implementation of the bech32 format specified in
[BIP 173](https://github.com/bitcoin/bips/blob/master/bip-0173.mediawiki).

Test vectors from BIP 173 are added to ensure compatibility with the BIP.

## Installation and Updating

```bash
$ go get -u github.com/bitgesellofficial/bglutil/bech32
```

## Examples

* [Bech32 decode Example](https://pkg.go.dev/github.com/bitgesellofficial/bglutil/bech32#example-Bech32Decode)
  Demonstrates how to decode a bech32 encoded string.
* [Bech32 encode Example](https://pkg.go.dev/github.com/bitgesellofficial/bglutil/bech32#example-BechEncode)
  Demonstrates how to encode data into a bech32 string.

## License

Package bech32 is licensed under the [copyfree](http://copyfree.org) ISC
License.
