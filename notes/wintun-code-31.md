# The network adapter that sometimes won't start

*December 2026 · from [Nearlan](https://github.com/soulforcode/nearlan)*

Nearlan creates a virtual network adapter with [Wintun](https://www.wintun.net), through [EasyTier](https://github.com/EasyTier/EasyTier). On one PC the adapter sometimes appeared but never came up. This is what we saw, what we changed, and what we still don't know.

## What it looks like

- The adapter shows up without an IP address and keeps its default name.
- Event Viewer, Kernel-PnP, event 411: the device had a problem starting.
- Problem code `0x1F` (31), status `0xC00002F0`.

If you landed here from a search for those numbers, that's the same problem.

## What we know

It happened five times in one day. In a later comparison the same old code worked eight times out of eight, so we could not trigger it on purpose.

The first guess was that Windows was confusing a new adapter with an old one of the same name. EasyTier derives the adapter's identity from its name, so that made sense. But one of the five failures had a brand new name. The name alone isn't the cause.

The closest report is on the [WireGuard mailing list from June 2021](https://lists.zx2c4.com/pipermail/wireguard/2021-June/006825.html): the same status code, after the tunnel process had been killed, and only a restart of the PC helped. Nearlan was also killing the EasyTier process when a room closed.

## What we changed

1. **Close it, don't kill it.** The process now gets a Ctrl+C and five seconds to remove its own adapter. It is killed only if that doesn't work.
2. **A new name every time**, `Nearlan-` plus six random characters.
3. **Clean up leftovers** before starting and after closing. Only adapters that carry our name and are no longer present are removed.
4. **Notice the failure early.** Instead of waiting for an address until time runs out, the app asks Windows whether the device failed to start.
5. **Try again**, up to four times within about 50 seconds, waiting a little longer each time.

If it still fails, the app says so and suggests its other mode, which needs no adapter.

## What we don't know

- The cause inside Windows. The mailing list thread is a similar case, not proof.
- Whether trying again gets past a real code 31. After these changes the adapter started in every test, so the retry has only been tested with a simulated failure.

If you know more about `0xC00002F0`, please [open an issue](https://github.com/soulforcode/nearlan/issues).
