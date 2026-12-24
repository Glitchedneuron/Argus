# Contracts

- `log-contract.yaml` is the **core contract**: the OTel fields, error fields, limits,
  language rules, performance rules and common events every app shares.
- A **domain contract** adds the events of one business domain, such as payments. It can
  live in `contracts/domains/`, or in the repository of the team that owns it.

The generator takes the core contract plus any number of domain contracts, so an app
generates only the domains it uses. Domain events are plain generated code like core
events. Nothing is loaded or looked up when a log call runs.

## Format

```yaml
domain: payments            # lowercase; the prefix of every event name
version: "1.0"              # version of this file
core_version: "1.0"         # core contract version it was written against
owner: payments-team
namespace: com.example.payments.logging   # optional; default is <core namespace>.<domain>
enums: {}                   # same format as the core contract
events: {}                  # same format as the core contract
```

See [examples/payments.yaml](examples/payments.yaml).

## Rules

The generator checks these and fails the build when one is broken.

1. Every event name starts with `<domain>.`, and two files cannot use the same domain.
2. Only the keys shown above are allowed. The core sets the envelope, error fields, limits,
   language rules and performance rules for every domain.
3. A domain cannot redefine a core event or enum. It can use core enums, but not another
   domain's.
4. An attribute name has the same type in every loaded file. If OTel semantic conventions
   already define the attribute, use that name. Otherwise start it with `<domain>.`.
5. `max_length` cannot exceed `string_limits.override_max_length` in the core contract.
6. The major number of `core_version` matches the loaded core contract.

## Changing a domain contract

Adding an event or an optional attribute raises the minor version. Removing or renaming
anything, changing a type, or making an attribute required raises the major version.
The domain's owner approves changes to its file; the architect owns the core contract.
