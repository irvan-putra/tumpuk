# tumpuk

_Tumpuk_ is Indonesian for a pile. tumpuk is a collector for sources, not only papers: a paper, a book, a link, a screenshot, a PDF someone sent you. Every one of them raises the same three questions, and tumpuk keeps the answers in one place.

- Do I have it?
- Can I read it?
- Who am I waiting on?

**Nothing is built yet.** This repository holds the plan and nothing else: no app, no code, no release. The README says what the thing is meant to be and, just as plainly, what it is not.

The roadmap is the [issue list](https://github.com/irvan-putra/tumpuk/issues): one issue per capability.

## What exists today

- This README, [LICENSE](LICENSE) and [AI-DECLARATION.md](AI-DECLARATION.md).
- Six open issues, which are the roadmap: the local store and the import format, importing a list of sources, the open-access sweep, the paywalled list you hand to someone, the who-owes record, and sources that are not papers.

That is all of it. Everything else described below is a plan, not a feature.

## Local first, with Zotero as the destination

tumpuk keeps its own store on the device: SQLite, no account, no login, and it works with the network off. Zotero stays the library it already is, on the desktop, and tumpuk reads and writes it over Zotero's local API at `http://localhost:23119/api/`, either on the same machine or over a private tailnet through a forwarder running on the desktop. Reads need no authentication; writes, from Zotero 10 on, use a local API key the user grants at runtime. No zotero.org account and no web API key are involved.

### Why this and not a fork of Zotero for Android

Zotero for Android is an account client. Its build fixes the server: `app/build.gradle.kts` sets `BASE_API_URL` to `https://api.zotero.org`, and nothing in that repository uses a local endpoint (checked 2026-12-25). A fork would inherit exactly that, so tumpuk would need zotero.org to see its own items, metadata would live on Zotero's servers, attachments would download on demand, and the phone would be a window onto an account rather than a library of its own.

What choosing this costs, plainly:

- Reading a file is not a cost. tumpuk hands it to [Tengok](https://github.com/irvan-putra/tengok) over an intent, `ACTION_VIEW` with a content URI, which Tengok already accepts for any type, and falls back to the system viewer when Tengok is not installed. Annotation is the part that is genuinely missing: Tengok reads a PDF page by page and does not mark it up.
- The local API is served on localhost, and Zotero's own documentation says not to forward the port or expose it externally. Reaching it from a phone that is not the desktop therefore needs a forwarder on the desktop inside a private network, a tailnet with `tailscale serve` or a small local proxy, and never the public internet. The bridge is still a pull or a push the user triggers, not a background sync, and on a phone with neither the desktop nor the tailnet reachable, tumpuk's own store is the whole library.

## Where the data lives

The shape tumpuk follows, taken from the app-data decision already made for the other apps:

- **Backup** to Google Drive, append-only where the storage allows.
- **Sync** through DeltaChat, so two devices agree without a server of ours.
- **Public side** through atproto, for anything meant to be public.
- **Backup and sync stay independent**, so a deletion that syncs does not also erase the recovery copy.

## What tumpuk is not

- Not a replacement for Zotero. The library is Zotero's, on the desktop, and tumpuk reads and writes it over the local API.
- Not a way around a paywall. It looks for copies that are already free to read, and for everything else it records that a person, not a script, has the fetching.
- Not built on Zotero's code, and not affiliated with or endorsed by the Zotero project. The Zotero name and logo are trademarks of the Corporation for Digital Scholarship and are not used here.

## Licensing

AGPL-3.0. No Zotero code is vendored here, so no upstream license decides it; it is the strongest copyleft, and the license this project chose from the start. [AI-DECLARATION.md](AI-DECLARATION.md) says what in this repository was AI-written.

## Roadmap

One line per open item, and the line points at the issue that carries it.

- [#1 The local store and the import format](https://github.com/irvan-putra/tumpuk/issues/1)
- [#2 Import a list of sources](https://github.com/irvan-putra/tumpuk/issues/2)
- [#3 Find an open-access copy for each item](https://github.com/irvan-putra/tumpuk/issues/3)
- [#4 Hand a paywalled list to someone who can fetch it](https://github.com/irvan-putra/tumpuk/issues/4)
- [#5 Track who owes which item](https://github.com/irvan-putra/tumpuk/issues/5)
- [#6 Hold sources that are not papers](https://github.com/irvan-putra/tumpuk/issues/6)
