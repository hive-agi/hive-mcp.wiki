# Open and Closed Code

The hive ecosystem mixes two kinds of repository: open source and proprietary. This page explains which is which, how a repo declares itself, and what may cross between them. It is written for contributors.

## Two kinds of repository

**Open-source repos.** These are public and openly licensed. hive-mcp itself is `AGPL-3.0-or-later`, and many of the libraries around it are `EPL`, `MIT` or `AGPL`. They can be read, used and reused freely under their terms.

**Proprietary repos.** These are closed. They are published (as libraries or products) but their source is not offered under an open licence.

## How a repo declares its licence

Each repo declares its licence in `version.edn`, under `:license :name`. Open repos name a real open licence there. Proprietary repos use the identifier `LicenseRef-Proprietary`, and their source files carry the matching SPDX header at the top.

So a single file tells you what you are looking at: an SPDX header naming an open licence means the file belongs to an open repo; a `LicenseRef-Proprietary` header means it belongs to a proprietary one.

## The rules

These rules keep the open ecosystem genuinely open, so that someone who takes only the open repos can build and ship without needing anything closed.

1. An open repo must **not** contain proprietary source code.
2. An open repo must **not** carry proprietary SPDX headers.
3. An open repo must **not** depend on proprietary Maven coordinates.
4. An open repo must **not** call into proprietary namespaces.
5. Naming a proprietary product in prose is always fine — text in a README or a doc comment can mention it freely.
6. An open library may depend only on **published** open libraries.

In short: an open repo is self-contained with respect to openness. Nothing it compiles against, links to, or calls at runtime may be closed.

## If a rule has to be broken

Sometimes there is a legitimate reason to break a rule — a documented integration point where the two worlds genuinely have to meet. Such an exception is not silent: it must be approved by the maintainer, and it is recorded as an approved exception rather than left as an accident.

## What enforces this

The maintainers run tooling that checks these rules. It refuses an agent edit that would break one, so the check happens at the moment of the change rather than at review time. When the tooling refuses an edit that should be allowed, the fix is to get the exception approved by the maintainer, not to work around the check.
