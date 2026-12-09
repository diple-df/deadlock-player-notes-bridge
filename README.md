# Deadlock Player Notes — bridge

Storage page for the **Deadlock Player Notes** mod.

The mod runs inside Deadlock's Panorama UI, which has no filesystem and no
network access. To persist notes on your own machine, the mod opens this page in
a hidden embedded browser panel and exchanges messages with it through
`document.title`.

This page has no analytics, no external requests, and no server. All data stays
in this origin's `localStorage`, which means it lives on the machine and in the
browser profile that opened it. Nothing is transmitted anywhere.

## Keys

| Key | Contents |
|---|---|
| `dpn.v1.notes` | `{ "<account_id>": { r: -1\|0\|1, n: "<comment>", u: <ms> } }` |
| `dpn.v1.met` | `{ "<account_id>": { name, first, last, c } }` |
| `dpn.v1.meta` | `{ schema: 1, ver }` |

`r` is the reaction (`1` good, `-1` bad, `0` none). `n` is the comment, at most
50 characters.

## Protocol

Request — the mod sets the URL fragment:

```
#<id>|<encodeURIComponent(JSON.stringify({ op, a }))>
```

Response — the page sets the title, in chunks:

```
DPN|<id>|ok|<index>|<total>|<chunk>
```

Operations: `ping`, `get`, `set`, `touch`, `all`, `replaceAll`.

## Warning

Clearing the game's browser cache, or reinstalling the game, erases this
`localStorage`. Use the mod's **Export** button (it copies JSON to the
clipboard) to keep a backup.
