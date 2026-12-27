# TNT Time (Unofficial Marrow Port)

<!-- pictures -->
<img src="./docs/logo.svg" width="96" align="right" alt="">

![TNT Time in the game](./docs/cover.webp)

![before](./docs/before.webp)

![later](./docs/later.webp)
<!-- /pictures -->

Shows the seconds left above primed TNT. For vanilla Minecraft `26.4.1`, written in Blood for
[Marrow](https://marrowmc.com). Client only: it works on any server.

> **Unofficial port:** an independent Marrow port of
> [TNT Time](https://github.com/shateq/tnttime) by Shateq (commit
> `899639429821c09070084c7dd05ee225c9237fc0`, MIT). It is not made by, endorsed by, or affiliated with
> them or Mojang Studios.

## What happens

Above every primed TNT within 64 blocks there is a name tag with the time, like `3.15`, also seen
through walls. The colour goes from dark aqua over green and gold to dark red. With Minecraft's
"Chat colors" option off it is white.

## Better than the original

- **F1 hides it.** The original keeps the numbers on the screen when the HUD is hidden, unlike
  every other name tag.
- **A named TNT stays readable.** The original draws the time over the TNT's name.

[`PARITY.md`](./PARITY.md) has the full comparison.

## Install

In the Marrow launcher, or `marrow add tnttime`.

## Status

Tested with `marrow test`, `marrow check --strict-wiring`, `marrow pack`, a full compile, and a short
fuzz. Its in-game test, [`tests/e2e/tnttime.json`](./tests/e2e/tnttime.json), passes in the real Minecraft 26.4.1.

```
marrow test .
```

## License

Port code: MIT ([`LICENSE`](./LICENSE)). The behaviour comes from upstream: MIT
([`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM), [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md)).
