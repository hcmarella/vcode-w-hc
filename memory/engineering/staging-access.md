---
name: staging-access
description: Staging environment is reached via bastion host, not VPN
metadata:
  type: reference
  team: engineering
---

Staging environment access goes through the bastion host at `bastion.staging.internal`, not the company VPN.

**Why:** The VPN only routes to production-adjacent networks; staging was placed on a separate VPC during the infra split in 2026-04.

**How to apply:** When an engineer persona needs to reference how to reach staging, point to the bastion host, not VPN instructions — the two are commonly confused since VPN is correct for every other internal environment.
