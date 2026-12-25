# tumpuk

_Tumpuk_ is Indonesian for a pile. tumpuk is a collector for sources, not only papers: a paper, a book, a link, a screenshot, a PDF someone sent you. Every one of them raises the same three questions, and tumpuk keeps the answers in one place.

- Do I have it?
- Can I read it?
- Who am I waiting on?

**Nothing is built yet.** This repository holds the plan and nothing else: no app, no code, no release. The README says what the thing is meant to be and, just as plainly, what it is not.

The roadmap is the [issue list](https://github.com/irvan-putra/tumpuk/issues): one issue per capability.

## What exists today

- This README, [LICENSE](LICENSE) and [AI-DECLARATION.md](AI-DECLARATION.md).
- Six open issues, which are the roadmap: the Zotero Android client as the base, importing a list of sources, the open-access sweep, the paywalled list you hand to someone, the who-owes record, and sources that are not papers.

That is all of it. Everything else described below is a plan, not a feature.

## The base: Zotero's Android client, with desktop Zotero kept as the library

tumpuk is built on [Zotero for Android](https://github.com/zotero/zotero-android), the official Kotlin client, not on the desktop codebase. Desktop Zotero stays the library: it keeps the items, the attachments and the sync, and tumpuk reaches that library over Zotero's own web API, the way the official client already does.

Why this base and not the desktop one:

- The desktop app is a large XUL and JavaScript codebase. Forking it means maintaining all of it, forever, and every upstream change becomes a merge.
- The Android client is one Gradle app module in Kotlin, and it already syncs a Zotero library over the API and reads and annotates PDFs. What tumpuk adds is small and sits on top of that.
- The library stays where the items already are. Anyone with desktop Zotero keeps it, and tumpuk changes nothing about it.

This is the shape pantau took with [ActivityWatch's Android app](https://github.com/irvan-putra/pantau): upstream is the base, upstream keeps the credit, and this repository carries its own name, icon and package id, `com.vanipy.tumpuk`.

The base is not free. The Android client pulls eight upstream repositories as git submodules (`reader`, `note-editor`, `translators`, `translation/translate`, `utilities`, `bundled-styles`, `locales`, `document-worker`). Following the pantau precedent they will be vendored as plain folders rather than submodules, so a clone needs no submodule step.

## What tumpuk is not

- Not a replacement for Zotero, and not a new sync server. The library is Zotero's, on Zotero's servers or on your own.
- Not a way around a paywall. It looks for copies that are already free to read, and for everything else it records that a person, not a script, has the fetching.
- Not affiliated with or endorsed by the Zotero project. The Zotero name and logo are trademarks of the Corporation for Digital Scholarship and are not used here.

## Licensing

AGPL-3.0. Zotero for Android and desktop Zotero are both distributed under AGPLv3, so a client derived from either stays AGPLv3. When upstream code lands here, upstream's own copyright notice and `COPYING` travel with it. [AI-DECLARATION.md](AI-DECLARATION.md) says what in this repository was AI-written.
