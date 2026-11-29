# Features Different to Official

This fork ([Mastershort/neonplan3d](https://github.com/Mastershort/neonplan3d)) adds a few things
of its own. This file tracks what's unique here and what, so far, has made it into the official
release — kept up to date as things merge upstream.

## Still unique to this fork

| Feature | Added | What it does |
|---|---|---|
| `fake_on` | [2445ee1](https://github.com/ProvUK/neonplan3d/commit/2445ee11) | A procedural flicker for a TV/monitor screen, independent of any linked entity — works with no media player to tie into. |
| `fake_screens` | [3e277da](https://github.com/ProvUK/neonplan3d/commit/3e277dad) | Building-level setting to switch the `fake_on` flicker off everywhere at once. |
| Ceiling fan furniture | [df403b5](https://github.com/ProvUK/neonplan3d/commit/df403b56) | A real fan + light combo as one fixture, with the light and the fan as two separately tappable zones. |
| Click-to-zoom navigation | [9bb0dcc](https://github.com/ProvUK/neonplan3d/commit/9bb0dcc8) | Left-click a room to zoom into it; right-click to zoom back out. |
| Room panel minimise | [defc117](https://github.com/ProvUK/neonplan3d/commit/defc1179) | A minimise/expand toggle on the room panel's header. |

## Replaced by the official release

| Feature | Added (here) | Replaced by | Landed upstream | Notes |
|---|---|---|---|---|
| Neon sign furniture | [b37b231](https://github.com/ProvUK/neonplan3d/commit/b37b231f) | `neon_sign` furniture type | 3.2.0 | Official version is better: supports your own custom text, not just a fixed two-line font. Credited to ProvUK in Mastershort's commit. |
| Up-and-over garage door | [3b5b3a2](https://github.com/ProvUK/neonplan3d/commit/3b5b3a24) | `garage_kind: "tilt"` | 3.2.0 | Credited to ProvUK in Mastershort's commit. |
| Gates in fence lines | [defc117](https://github.com/ProvUK/neonplan3d/commit/defc1179) | Official gates (#818) | 2.1.0 | Independent — not credited, but more capable (several gates per fence line). |

## How this gets updated

Whenever an upstream merge lands something that duplicates or supersedes a feature in the first
table, it moves to the second table with the version it landed in, and this fork's own version of
that feature is removed from the code.
