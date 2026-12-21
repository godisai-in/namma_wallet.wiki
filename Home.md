# NammaWallet: export and import tickets

[Problem statement](https://github.com/tossconf/TossHack26-ProblemStatements/issues/26) | [Issues](https://github.com/godisai-in/namma_wallet/issues) | [Project board](https://github.com/orgs/godisai-in/projects/16)

This is the intended approach. It is a starting point: change it through discussion on an issue.

## What we are building

A way to move tickets to a new device: export everything to one file and import it elsewhere. This repository is a fork of [NammaWallet](https://github.com/Namma-Flutter/namma_wallet).

Sharing a ticket as an image, the originally listed work, is already in the app.

## Intended approach

1. Agree the approach with the maintainers first; an [earlier attempt](https://github.com/Namma-Flutter/namma_wallet/pull/215) was not merged.
2. Use one zip file with a versioned `manifest.json` and the original ticket files. The `archive`, `file_picker` and `share_plus` packages are already in the app.
3. Read and write tickets through the existing `TicketDao`.
4. Match on `ticket_id`, which is unique in the database, so importing twice adds nothing.
5. Rewrite file paths on import, because `image_path` and `original_file_path` differ between devices.
6. Validate the whole file before writing anything.

## Design

```mermaid
flowchart LR
    V[Export screen] --> E[Export service]
    V --> I[Import service]
    E --> D[TicketDao]
    I --> D
    D --> DB[(SQLite)]
    E --> Z[Backup zip: manifest and files]
    Z --> I
```

```text
backup.zip
  manifest.json      format version, app version, export time, tickets
  files/<ticket id>/ original PDF or image
```

## Sample workflow

```mermaid
sequenceDiagram
    actor User
    participant Old as Old device
    participant New as New device
    User->>Old: Export tickets
    Old->>Old: Build the zip
    Old-->>User: Share sheet
    User->>New: Move the file and choose Import
    New->>New: Check version and contents
    New-->>User: 12 new, 3 already present
    User->>New: Confirm
    New->>New: Copy files and save tickets
```

## Plan

| Stage | Issues | Done when |
|---|---|---|
| Understand | [1](https://github.com/godisai-in/namma_wallet/issues/1), [2](https://github.com/godisai-in/namma_wallet/issues/2) | Data to export is listed and maintainers agree |
| Format | [3](https://github.com/godisai-in/namma_wallet/issues/3) | Format is documented |
| Build | [4](https://github.com/godisai-in/namma_wallet/issues/4), [5](https://github.com/godisai-in/namma_wallet/issues/5), [6](https://github.com/godisai-in/namma_wallet/issues/6) | Export and import work from the app |
| Harden | [7](https://github.com/godisai-in/namma_wallet/issues/7), [8](https://github.com/godisai-in/namma_wallet/issues/8) | Round-trip tests pass; password option if time allows |

## Open questions

- Should booking reminders and settings be included?
- What happens when the same ticket differs on both devices?
- Which platforms must be supported first?
