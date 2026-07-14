# Boomerang

**The latest Bitcoin Core, with the pre-v30 OP_RETURN relay policy put back exactly as it was in v29.**

Boomerang is [Bitcoin Core](https://github.com/bitcoin/bitcoin) — unmodified — except that the
default OP_RETURN / `datacarrier` **relay policy** is restored to what shipped through v29,
before v30 loosened it.

That's the entire idea. No new features, no re-architecture. If you want modern Bitcoin
Core's security updates *and* the old data-carrier relay policy, this is the smallest
possible way to get both.

## What v30 changed, and what Boomerang restores

v30 made **two** changes to OP_RETURN standardness. Boomerang reverses **both**, so the
relay behavior is byte-for-byte identical to v29:

1. **Size.** v30 raised the default `-datacarriersize` from **83 bytes** to 100,000. Boomerang puts it back to 83.
2. **Output count.** v30 dropped the long-standing rule that a standard transaction may carry **at most one** OP_RETURN output. Boomerang restores it (`multi-op-return`).

Together these mean a Boomerang node relays at most one OP_RETURN output of ≤ 83 bytes, exactly as v29 did.

## The entire change

Boomerang differs from upstream Bitcoin Core by a handful of lines across four files — the
full diff is auditable in a minute:

| File | Change | Behavior? |
| --- | --- | --- |
| `src/policy/policy.h` | `MAX_OP_RETURN_RELAY = 83` (was 100000) | ✅ size limit |
| `src/policy/policy.cpp` | restore the single-OP_RETURN-output rule (`multi-op-return`) | ✅ output-count limit |
| `CMakeLists.txt` | `CLIENT_NAME "Boomerang"` | labeling only |
| `src/init.cpp` | user-agent comment → `/Satoshi:31.1.0(Boomerang)/` | labeling only |

The last two are honest labeling: the build identifies itself as "Boomerang" (not "Bitcoin
Core", which is a trademark) and announces itself truthfully on the P2P network while staying
fully protocol-compatible.

**See it for yourself:** [`v31.1…boomerang`](https://github.com/ryanstratford/boomerang/compare/v31.1...boomerang)
— the full diff in one click.

## What this does and doesn't touch

- **Policy only.** This changes what *your* node relays and accepts into its own mempool by
  default. It does **not** touch consensus — Boomerang validates the exact same blocks as
  Bitcoin Core.
- Everything remains configurable at runtime with `-datacarrier` and `-datacarriersize`,
  exactly as in upstream.
- **Scope:** this is specifically the v29 OP_RETURN relay policy. It is not a general
  anti-spam node and does not filter witness-based data (e.g. inscriptions) — that is a
  separate mechanism and a separate debate.

## Why not just run Knots?

Knots is a large, long-lived divergence from Core (tens of thousands of lines). Boomerang is
a few. That means:

- You can audit the *entire* difference in under a minute.
- It **rebases cleanly onto every new Bitcoin Core release**, so you inherit all of Core's
  security fixes with essentially zero maintenance risk.

## Verify & run

Reproducible, signed release binaries (Linux x86_64/ARM64, Windows) are on the
[**Releases page**](https://github.com/ryanstratford/boomerang/releases). Verify before running:

```sh
gpg --import boomerang-signing-key.asc
gpg --verify SHA256SUMS.asc SHA256SUMS
sha256sum --ignore-missing -c SHA256SUMS
```

Based on **Bitcoin Core v31.1**.

## Build it yourself

Boomerang builds exactly like Bitcoin Core — see [`doc/`](doc/). In short, on Linux:

```sh
cmake -B build
cmake --build build
```

For bit-for-bit reproducible release builds, see [`contrib/guix/`](contrib/guix/).

## Disclaimer

Boomerang is **experimental software provided "as is", without warranty of any kind**, under the [MIT license](COPYING). Running a Bitcoin node and handling bitcoin carry risk; **you use this software entirely at your own risk.** Nothing here is financial advice. Always verify the release signature and checksums before running any binary.

## License & attribution

Boomerang is built on Bitcoin Core and distributed under the same [MIT license](COPYING).
All copyright and credit for Bitcoin Core belong to The Bitcoin Core developers. Boomerang is
an independent, unaffiliated fork and is not endorsed by the Bitcoin Core project.
