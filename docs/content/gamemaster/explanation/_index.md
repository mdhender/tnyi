---
title: Explanation
weight: 20
---

These pages explain how parts of T'Nyi work behind the scenes, so the choices you make while running a game make sense.

- [Seeds and repeatable results]({{< relref "seeds" >}}) covers how seeds make generators and turns repeatable, and why you can generate a game with one seed and play it with another.
- [How the game keeps its history]({{< relref "temporal-data" >}}) covers temporal data: how the datastore keeps every turn's values without copying the whole game each turn.
