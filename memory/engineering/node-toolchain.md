---
name: node-toolchain
description: Default Node toolchain for new services is 20 LTS, not 18
metadata:
  type: user
  team: engineering
---

New engineers and new services should default to Node 20 LTS.

**Why:** Node 18 reaches end-of-life before this product's next major version and several dependencies have already dropped 18 support.

**How to apply:** When the engineer persona scaffolds a new service or reviews a `package.json` engines field, flag anything pinned to Node 18 as needing an upgrade path.
