---
title: "Inhibiting sleep on my laptop"
categories: [notes]
---

Sometimes I'm running a long operation on my laptop and I want to prevent it from getting interrupted by sleep.

I still want the screen to lock, and I still want the display to turn off.

This command does all of those things until it is terminated by ctrl+c:

```sh
systemd-inhibit --what=sleep --why="Manual" sleep infinity
```
