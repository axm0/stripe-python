---
title: "Use `stripe.max_network_retries` in `StripeClient` when the option isn't set"
semver_level: patch
github_issues_resolved:
- https://github.com/stripe/stripe-python/issues/2039
---

A `StripeClient` created without `max_network_retries` now retries up to 2 times by default, like the global client. Pass `max_network_retries=0` to turn retries off.
