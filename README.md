# Disposable GitHub Actions concurrency probe

This repository contains a bounded synthetic probe for a review concern in
[nix-config PR 7486](https://github.com/telometto/nix-config/pull/7486), pinned to
reviewed head `2a2237baf3ed22d686bf0d303effa20f7bf4b0f6`.

It contains no Nix configuration, Nix builds, application data, repository secrets,
or scheduled triggers. It never merges pull requests.

The workflow preserves the effective workflow-dispatch concurrency expression,
running cancellation, revision guard, classifier/two-worker topology, and both
always-running gates. Workers perform short bounded waits. The synthetic gate
preserves full-selection and successful-selected-worker requirements; it does not
implement Nix dependency inventory or builds. The synthetic classifier's delay is
after workflow-level concurrency and is not claimed to force scheduler admission.

All requests in an observation campaign target the same branch and exact commit.
Batch and sample labels do not enter the concurrency key. Creation order,
check-suite identities, observed status transitions, job timing and final gate
results are collected independently. An older successful run alongside a newer
cancelled suite is the failure pattern sought. Local scheduling assumptions are
not treated as hosted observations.

The observer runs from a temporary directory on the operator's machine, using
the existing GitHub CLI login without copying credentials into this repository.
Results and limitations will be retained for inspection after the experiment.
