---
name: jujutsu-change-management
description: Use when working in an existing Jujutsu (jj) repository to inspect changes, describe or split work, manage bookmarks, or interoperate with Git. Do not initialize jj in a Git-only repository unless requested.
---

# Jujutsu Change Management

Inspect the installed `jj --version` and repository instructions. Start with `jj status`, `jj log`, `jj diff`, and `jj bookmark list`; identify the working-copy change, parent revisions, conflicts, colocated Git state, and existing user work. Even inspection can snapshot the working copy; it is not a strictly immutable read.

- Jujutsu records a working-copy commit rather than a Git staging area. Use change IDs for evolving local changes and commit IDs for immutable snapshots; do not translate Git index assumptions into jj commands.
- Before an authorized edit, record the current change ID and `jj op log`. Use `jj describe -m "message"` for the current change description and `jj new` to start a child change. Confirm the target revision before split, squash, rebase, abandon, or restore operations; inspect installed help for version-specific flags.
- Keep unrelated working-copy content intact. A split or squash must select only intended paths/hunks. A conflict may be stored in a commit: inspect `jj status` and resolved contents before declaring success.
- Bookmarks are named pointers and do not automatically advance with every new change. Check `jj bookmark list` and the intended target before moving a bookmark. Review Git interoperability rules before mixing commands in a colocated repository.
- Fetch, push, remote bookmark changes, and shared-history rewrites require the user's requested scope. Before an authorized push, inspect the exact bookmark, target revision, remote, and outgoing changes; avoid broad push flags.

Verify `jj diff`, `jj status`, `jj log`, and bookmark targets after the action, then run project checks for affected behavior. Record the final change/commit IDs, remaining conflicts, local versus remote state, and recovery operation ID. Do not treat a successful jj command as application acceptance.

References: [Tutorial](https://docs.jj-vcs.dev/latest/tutorial/) and [Git compatibility](https://docs.jj-vcs.dev/latest/git-compatibility/).
