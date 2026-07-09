# Deja Vu

**The latest Bitcoin Core, with the pre-v30 OP_RETURN limit put back to what it was in v29.**

Deja Vu is [Bitcoin Core](https://github.com/bitcoin/bitcoin) — unmodified — except that
the default OP_RETURN / `datacarrier` relay limit is restored to the **83-byte** value that
shipped through v29, before v30 raised it to 100,000 bytes.

That's the entire idea. No new features, no re-architecture. If you want modern Bitcoin
Core's security updates *and* the old data-carrier relay policy, this is the smallest
possible way to get both.

## The entire change

Deja Vu differs from upstream Bitcoin Core by **three lines in three files**:

| File | Change |
| --- | --- |
| `src/policy/policy.h` | `MAX_OP_RETURN_RELAY = 83` (was `MAX_STANDARD_TX_WEIGHT / WITNESS_SCALE_FACTOR`, i.e. 100000) |
| `CMakeLists.txt` | `CLIENT_NAME "Deja Vu"` |
| `src/init.cpp` | user-agent comment seeded with `Deja Vu` → `/Satoshi:31.1.0(Deja Vu)/` |

Only the first line changes node behavior. The other two are honest labeling: the build
identifies itself as "Deja Vu" (not "Bitcoin Core", which is a trademark) and announces
itself truthfully on the P2P network while staying fully protocol-compatible.

**See it for yourself:** [`v31.1…deja-vu`](https://github.com/ryanstratford/deja-vu/compare/v31.1...deja-vu)
— the full diff in one click.

## What this does and doesn't touch

- **Policy only.** This changes what *your* node relays and accepts into its own mempool by
  default. It does **not** touch consensus — Deja Vu validates the exact same blocks as
  Bitcoin Core.
- Everything remains configurable at runtime with `-datacarrier` and `-datacarriersize`,
  exactly as in upstream.

## Why not just run Knots?

Knots is a large, long-lived divergence from Core (tens of thousands of lines). Deja Vu is
three lines. That means:

- You can audit the *entire* difference in under a minute.
- It **rebases cleanly onto every new Bitcoin Core release**, so you inherit all of Core's
  security fixes with essentially zero maintenance risk.

## Status

🚧 **Reproducible binaries are being built now** using Bitcoin Core's own
[Guix](contrib/guix/) pipeline (Linux, ARM64, and Windows). **Watch / star this repo** —
release binaries with `SHA256SUMS` and signatures will be posted here as soon as they're
ready.

Based on **Bitcoin Core v31.1**.

## Build it yourself

Deja Vu builds exactly like Bitcoin Core — see [`doc/`](doc/). In short, on Linux:

```sh
cmake -B build
cmake --build build
```

For bit-for-bit reproducible release builds, see [`contrib/guix/`](contrib/guix/).

## Disclaimer

Deja Vu is **experimental software provided "as is", without warranty of any kind**, under the [MIT license](COPYING). Running a Bitcoin node and handling bitcoin carry risk; **you use this software entirely at your own risk.** Nothing here is financial advice. Always verify the release signature and checksums before running any binary.

## License & attribution

Deja Vu is built on Bitcoin Core and distributed under the same [MIT license](COPYING).
All copyright and credit for Bitcoin Core belong to The Bitcoin Core developers. Deja Vu is
an independent, unaffiliated fork and is not endorsed by the Bitcoin Core project.
