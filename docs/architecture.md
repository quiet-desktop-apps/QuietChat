# QuietChat architecture

QuietChat is a native Python/GTK4 desktop UI plus a reusable TypeScript backend.
The earlier terminal UI remains a first-class launch option. Neither embeds a
browser. The choice is recorded in [ADR 0001](decisions/0001-native-clients.md).

```mermaid
flowchart LR
    GTK["Python + GTK4 desktop"] <-->|"bounded JSON-lines IPC"| Bridge["Node.js native bridge"]
    TUI["TypeScript + neo-blessed terminal"] --> Core["Transport, store and media modules"]
    Bridge --> Core
    Core <-->|"Baileys protocol"| WA["WhatsApp servers"]
    Core --> DB["Local SQLite: messages and saved login"]
    GTK --> Desktop["D-Bus tray, notifications and launcher count"]
    Core --> Assets["Bounded thumbnail and media caches"]
    Assets --> Viewer["mpv on demand / ffmpeg thumbnails"]
```

## Components and ownership

| Component | Responsibility |
|---|---|
| `native/app.py` | GTK widgets, current message page, drafts, actions, clipboard and view lifecycle |
| `native/message_scroll.py` | Layout-driven bottom following and preservation of deliberate scroll position |
| `native/bridge.py` | Child process, bounded result queue and main-loop callback delivery |
| `native/desktop_services.py` | StatusNotifierItem, notifications, unread reconciliation and launcher counts |
| `native/clipboard_images.py` | Async image encoding and private temporary attachment lifetime |
| `native/input_method.py` | Process-local Wayland/IBus selection; preserve explicit user choices |
| `src/native-bridge.ts` | Typed backend operations over JSON lines; revisions for unread snapshots |
| `src/transport.ts` | Baileys connection, QR lifecycle, sends and incoming events |
| `src/identities.ts` | Participant IDs, safe profile names and protocol-declared mention parts |
| `src/store.ts`, `src/auth.ts` | SQLite message/contact state, retention and saved authentication |
| `src/media.ts`, `src/received-media.ts`, `src/native-assets.ts` | File validation, received attachment metadata, download, previews and cache limits |
| `src/ui.ts`, `src/terminal-*.ts` | Terminal widgets, keyboard handling and Unicode-width adaptation |

UI events and backend completions are explicit. Generation/revision checks discard
stale results after chat switches, reconnects or read-state changes. A send remains
pending until its backend reply; silence or elapsed time is not success. This does
not imply recipient delivery or read receipts.

## Resource lifetime

Only one 60-message page owns GTK message widgets. Changing chats or hiding to the
tray destroys that page's widgets and decoded images. Hiding also releases sidebar
widgets, decoded avatars and attachment thumbnails, retaining their disk files
and drafts. Visibility epochs reject late display responses; hidden notifications
do not rebuild the UI. A coalesced cleanup collects cycles and optionally returns
unused native heap pages through glibc after navigation settles. Sidebar queries return up to
200 chats; only visible avatars are requested. Decoded offscreen photos are
evicted; unavailable-photo metadata remains bounded to 64 entries.
Opening a conversation follows the latest message as GTK completes layout and
late previews change its height. Scrolling up suspends following. A transparent
bottom-right shortcut restores the latest page directly, without fetching all
intermediate pages. Adjustment signals coalesce into one idle callback after
GTK allocation returns: changing the adjustment inside allocation can leave the
scrollbar and child transform inconsistent. Pending work is cancelled when the
page is released or the app quits. There are no fixed-delay scroll timers; the
controller holds only the adjustment, callback handle and scalar position state.
Thumbnails are bounded to 12 automatic previews per page and two workers. Backend
history retains up to 10,000 messages. Preview disk cache is 200 files / 16 MiB;
media disk cache is 256 MiB, with 100 MiB per attachment. Clipboard drafts have
separate 32-megapixel, 100 MiB/image and 256 MiB combined limits.

The bridge uses a 128-item queue and processes at most 32 callbacks per GTK tick.
Per-chat drafts persist in memory until sent/cleared/quit; they are a deliberate
retention exception, not a claim that every inactive chat uses zero RAM. Allocators
can retain freed pages. Hiding the window keeps the connection and notifications
alive. Fully quitting stops the backend and cleans temporary clipboard images.

## Privacy and service boundaries

Received audio/voice messages retain duration and attachment metadata; documents
retain their display filename and caption, including document-with-caption
envelopes. Payloads download only on explicit open, streamed through the shared
100 MiB/file and 256 MiB disk-cache limits, one download at a time. Audio uses
mpv; documents use `xdg-open` and the user's associated external application.
Neither receives an automatic preview. Local filenames are hashed; document
extensions come from a bounded list of recognized formats (otherwise `.bin`).
Remote filenames are display text and never shell commands or filesystem paths.
External viewer memory is separate from QuietChat's reported UI/backend RSS.

Baileys 7.2 uses the SQLite auth adapter for message-secret records as well as
session keys. The adapter streams record IDs so the SDK can clean up cleared or
deleted chats without loading all stored values. Its message fallback rejects an
explicit sender-direction mismatch; ordinary quote lookups still work in either
direction. The SDK recent-message cache remains disabled. Sharp is an explicit
dependency for outgoing image thumbnails, since Baileys now makes it optional.

Disappearing and view-once audio/documents remain unsupported and are not
retained. Earlier versions discarded raw payloads for unsupported messages, so
existing placeholders cannot be reconstructed locally. If history supplies the
same audio/document again, its placeholder is upgraded without a second unread
increment or notification. Otherwise the sender must resend it. Sending new
audio/documents is outside this receiving-only feature.

Local state is under `$XDG_DATA_HOME/quietchat` or `~/.local/share/quietchat`.
The SQLite database includes login keys and message data and is not encrypted at
rest; private file/directory permissions are the local protection. Authentication
is never committed or bundled. One instance owns a data directory at a time.

Baileys connects to WhatsApp's service infrastructure. Avatars and media download
on demand; public URL previews are fetched only on request, with time/size limits,
and never execute website code. The user's browser handles clicked links.
There is no Quiet-operated account server or analytics backend. Dependencies and
service providers still have their own behaviour and terms.

System notifications can reveal sender names, excerpts and avatars to the local
desktop. Users can disable notifications in the menu. Read-state revisions clear
badges and the app's own notifications without clearing other apps' messages.

## Frontend differences and verification

The terminal frontend shares pairing, transport and storage. It does not implement
the native tray or desktop notification service. Images/videos open in mpv instead
of inline terminal rendering. Quit one frontend before starting the other.

Tests cover typed operations, fake protocol events, storage, media fixtures,
physical terminal/GTK keyboard input, clipboard, D-Bus notification races and
bounded switching. These tests do not certify WhatsApp interoperability or account
safety. See [verification](verification.md) and [memory](memory.md).

## Participant identity and group mentions

The message's participant ID is separate from its display name. History can carry
that ID on `WebMessageInfo.participant`, while live messages normally use
`key.participant`. Explicit phone/LID mappings from contacts, message alternate
IDs and mapping events link the two address forms. Saved names outrank profile
names. Legacy cached names have unknown provenance and remain preserved until
explicit contact sync supplies a saved name. If WhatsApp has not supplied a name, the UI uses a verified phone number or a
short `Unknown participant (…1234)` label. Routing keeps the full participant ID;
it does not infer identity from numbers or merge participants by display label.

Schema version 1 adds contact-name provenance and an indexed phone/LID table.
A one-time streaming pass learns profile names from retained protocol history;
message bodies, raw reply keys and credentials are not rewritten. Read-time name
resolution updates old messages as names arrive, using the existing 60-message
page bound. Mention parts are derived only from declared mention metadata, with
100 targets/occurrences per message; GTK receives at most 16,000 displayed text
characters. Notification frames omit those parts and retain the 300-character
text limit. No network lookup or permanent image cache is added for names.

GTK escapes names into internal links; only participant IDs attached to that
message can trigger direct-chat navigation. The backend resolves an existing
linked direct chat where possible. Navigation preserves drafts and never sends a
message. The terminal shares name resolution; participant-click navigation is a
desktop feature.

The signed-in account supplies normalized phone and LID identities from saved
credentials, pairing and connection updates. These override display names with
`You`, including `@You` in declared mentions and searchable self-chat/contact
labels. Only the two current account IDs are retained in memory; alias resolution
uses the existing indexed table. No network lookup or new cache is introduced.
Saved contact names, message bodies and routing IDs remain unchanged.

History-sync mapping batches and participant-update events feed the same identity
index. At account startup the auth adapter streams already-saved Baileys numeric
reverse mappings into that index, without copying credentials or message bodies.
New mapping writes notify the UI only when a mapping changes. Supplied usernames
are a last name fallback below profile and saved contact names. Identity-bearing
protocol stubs can update names without becoming visible chat messages. No group
roster fetch, full-history download or additional in-memory contact cache is used.

Quoted previews also resolve declared mentions at read time. Where the quoted
payload lacks metadata, the matching retained original can supply it only if the
text matches exactly. Missing originals and ordinary numeric text are not guessed.
Quotes remain capped at 200 characters and private quoted content stays hidden;
protocol reply payloads and message keys are never rewritten.

## Synced mute policy

`chat_mutes` persists WhatsApp mute deadlines and a local update revision. Explicit
unmutes are retained so the newest setting wins across linked phone/LID identities.
History and incremental updates preserve omitted fields; timed mutes accept Unix
seconds/milliseconds, and indefinite mutes remain silent. Sidebar unread counts
continue to include muted chats. The native bridge provides a separate filtered
notification map for both the dock and tray, and checks popup eligibility again
after avatar completion. Policy changes immediately cancel pending popups and
withdraw existing ones, using the same revision rules as read-state updates.
One backend timer handles the next expiry, including when the UI is hidden;
unmuting/expiry restores badges without replaying old popups.

Versions before 0.2.13 discarded mute settings. The first eligible connection now
reads a verified `regular_high` settings snapshot through Baileys' query/decoding
APIs and imports only mute actions. This does not modify the SDK sync cursor or
replay chat-deletion/read/history actions. SDK MAC verification is enabled; decoder
warnings reject the refresh rather than accepting partial policy. Queries have
15-second timeouts, external fetches a 30-second signal, and the refresh is limited
to five batches and 10,000 mute entries. Temporary snapshot data is released after
import; there is no additional long-lived contact cache or per-chat timer.
Newer live updates take precedence over the in-flight snapshot. Desktop alerts and
badges stay paused until the initial import succeeds; messages and in-app counts
continue. A failure shows a reconnect notice and does not retry continuously.
Normal synced updates are used after this one-time import, without writing any
mute preference back to the phone.
