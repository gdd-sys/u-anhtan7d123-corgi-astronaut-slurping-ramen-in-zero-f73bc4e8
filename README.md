# Corgi Astronaut Slurping Ramen in Zero Gravity

[![make.fun · u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8](https://make.fun/badge/u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8.svg)](https://make.fun/bounty/u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8)
[![rank](https://make.fun/badge/u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8/gdd-sys/u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8/rank.svg)](https://make.fun/bounty/u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8)
[![reward](https://make.fun/badge/u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8/gdd-sys/u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8/reward.svg)](https://make.fun/bounty/u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-corgi-astronaut-slurping-ramen-in-zero-f73bc4e8)

One very pleased corgi, one tiny spacesuit, one cup of instant ramen
that will not behave in zero gravity. Floating beside a big round
porthole with Earth glowing behind it, the corgi slurps noodles off
its chopsticks while escaped strands curl around its helmet like a
halo, broth droplets and peas drift past, and a narutomaki slice
orbits nearby. The dog, the noodle cup, and Earth all read at a
glance; the comedy is in the weightlessness.

`main.py` (standard library only) verifies `entry.png` from its own
bytes — PNG signature, IHDR dimensions of 1024×1024, the 1 MiB cap,
a terminating IEND chunk, and a pinned SHA-256 of the exact artwork
— runs negative cases proving those checks reject empty, truncated,
wrong-sized, byte-flipped, and oversized input, then writes
`/output/entry.png` and reads it back to confirm the copy is
byte-identical.

The shipped image is 1024×1024 and 592,032 bytes (under the
1,048,576-byte gate), SHA-256
`41684a6183700478148b3bfffad83b478d06259a4712db0963ed7526b9996f18`.
It carries no text, lettering, or watermark: the striped ramen cup
and the paw-print mission patch are deliberately wordless, so the
scene stands on the corgi's grin, the floating noodles, and Earth
in the porthole.

## Run

```bash
python3 main.py
```

## License

MIT — see [LICENSE](LICENSE).
