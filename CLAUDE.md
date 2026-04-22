# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

org-caldav is an Emacs Lisp package that syncs Org mode entries with external calendars via CalDAV. It supports two-way sync, one-way (org→cal or cal→org), Google Calendar (via OAuth2), recurring events, and VTODO sync.

## Build & Test

This is an Emacs Lisp package with no build step. All code is in `org-caldav.el`.

**Run tests** (requires a live CalDAV server with calendars "test1" and "test2"):
```sh
TZ="Europe/Berlin" emacs -Q -L . --eval '(setq org-caldav-url "CALDAV-URL")' -l org-caldav-tests.el -f ert
```

A lightweight test server option:
```sh
docker run -v /path/to/data:/data tomsquest/docker-radicale
```

**Byte-compile check:**
```sh
emacs -Q -L . --batch -f batch-byte-compile org-caldav.el
```

**Load in interactive Emacs for manual testing:**
```sh
emacs -Q -L . -l org-caldav.el
```

## Architecture

The package is a single file (`org-caldav.el`, ~2500 lines) plus an integration test file.

### Core Data Model

The central data structure is `org-caldav-event-list`, a list of event tuples: `(uid md5 etag sequence status)`. Accessor/mutator functions are `defsubst` inlines: `org-caldav-event-md5`, `org-caldav-event-etag`, `org-caldav-event-status`, etc. Status values track sync state: `new-in-org`, `new-in-cal`, `changed-in-org`, `changed-in-cal`, `deleted-in-org`, `synced`, `in-org`, `ignored`.

### Sync Flow (`org-caldav-sync` → `org-caldav-sync-calendar`)

1. **Load persisted state** — `org-caldav-load-sync-state` reads previous event list from `org-caldav-save-directory`
2. **Org→DB** — `org-caldav-generate-ics` exports Org to ICS buffer, then `org-caldav-update-eventdb-from-org` diffs MD5 hashes to detect changes
3. **Cal→DB** — `org-caldav-update-eventdb-from-cal` fetches remote etags and diffs against stored etags
4. **Push to cal** — `org-caldav-update-events-in-cal` pushes new/changed events via WebDAV PUT
5. **Pull to org** — `org-caldav-update-events-in-org` fetches changed events, converts ICS→Org, inserts/updates headings
6. **Save state** — `org-caldav-save-sync-state` persists the event list for next run

### Key Subsystems

- **WebDAV layer**: `org-caldav-url-retrieve-synchronously`, `org-caldav-url-dav-get-properties`, `org-caldav-put-event`, `org-caldav-delete-event` — wraps Emacs `url-dav` with retry logic and OAuth2 support
- **ICS↔Org conversion**: `org-caldav-convert-event-or-todo--from-buffer/element` (ICS→alist), `org-caldav-insert-org-event-or-todo` (alist→Org heading), relies on `ox-icalendar` for Org→ICS export
- **Multi-calendar**: `org-caldav-calendars` plist list, each entry overrides global `org-caldav-*` vars via `cl-progv` dynamic binding
- **OAuth2**: conditional paths gated by `(org-caldav-use-oauth2)` (checks if `org-caldav-url` is a symbol), provider config in `org-caldav-oauth2-providers`

### Conflict Resolution

Org always wins: if an event is `changed-in-org` or `deleted-in-org`, calendar changes for that event are ignored in the same sync cycle.

## Conventions

- Package prefix: `org-caldav-` for public, `org-caldav--` for internal functions
- Dependencies: `url-dav`, `ox-icalendar`, `org-id`, `icalendar`, `cl-lib`; optional `oauth2`
- Min versions: Emacs 26.3, Org 9.1
- Use `org-caldav-debug-print` (level 1 or 2) for debug output, not `message`
- Tests are ERT-based integration tests requiring a live CalDAV server
- Manual/documentation lives in `doc/org-caldav.org` (Org) and `doc/org-caldav.texi` (Texinfo)
