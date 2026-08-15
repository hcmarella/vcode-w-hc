---
name: grpc-migration
description: Internal services migrated from REST to gRPC for service-to-service calls
metadata:
  type: project
  team: engineering
---

We migrated internal service-to-service calls from REST/JSON to gRPC, completed 2026-06-01. External-facing APIs are unaffected and remain REST.

**Why:** REST payload serialization overhead was showing up as the top latency contributor in the checkout path under load testing.

**How to apply:** New internal services should default to gRPC. REST is still correct for anything public-facing or browser-called.
