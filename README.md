# btc-current

Bitcoin block headers for the current epoch — [NIP-333](https://nip-333.github.io).

## Contents

- `btc.current.bin` — Current epoch headers (up to 2016 headers)
- `btc.current.bin.sha256` — SHA256 checksum

## Format

Raw binary, 80 bytes per header, concatenated in ascending order from epoch start.

## Download

```
https://nip-333.github.io/btc-current/btc.current.bin
```

## Update Frequency

Updated hourly (approximately every block).

## Links

- [NIP-333 Specification](https://nip-333.github.io/spec/)
- [btc-archive](https://github.com/nip-333/btc-archive) — Completed epochs
