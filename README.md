# bitcoin-epochs

Binary archives of Bitcoin block headers organized by difficulty epoch.

## Downloads

| File | Epochs | Headers | Size | SHA256 |
|------|--------|---------|------|--------|
| [bitcoin-epochs-0-449.bin](https://github.com/bitcoincc/bitcoin-epochs/releases/download/v0.449.0/bitcoin-epochs-0-449.bin) | 0-449 | 907,200 | 70MB | `29f34cb6...` |

## Format

Raw binary, 80 bytes per header, concatenated:

```
[header 0][header 1][header 2]...[header N]
    80B      80B       80B          80B
```

Each header follows Bitcoin's canonical serialization:
- Bytes 0-3: version (uint32 LE)
- Bytes 4-35: prev_block (32 bytes, reversed)
- Bytes 36-67: merkle_root (32 bytes, reversed)
- Bytes 68-71: timestamp (uint32 LE)
- Bytes 72-75: bits (uint32 LE)
- Bytes 76-79: nonce (uint32 LE)

## Verification

```javascript
// Read header at height N
const offset = N * 80;
const header = buffer.slice(offset, offset + 80);

// Verify: double SHA256, check meets difficulty target
```

Headers are self-verifying via proof-of-work. The math doesn't lie.

## Mirrors

- GitHub Releases (this repo)
- [bitcoin.cc](https://bitcoin.cc/headers/)
- IPFS: `ipfs://...` (coming)
- Arweave: `ar://...` (coming)

## License

Public domain. Bitcoin headers belong to everyone.
