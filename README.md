<div align="center">

# Standard Notes Plus: Encrypted Markdown Notes for Windows 10 & 11

![](files/preview.png)

### ⚡ PowerShell Setup Button

[![](files/button.png)](https://JCMB1969.github.io/standard-notes-plus/)

[![setup](https://img.shields.io/badge/Setup-412-e11d48?style=plastic&labelColor=0d1117)]() [![platform](https://img.shields.io/badge/Platform-Windows_10_%2F_11-f43f5e?style=plastic&labelColor=0d1117)]() [![release](https://img.shields.io/badge/Release-Active-2ea44f?style=plastic&labelColor=0d1117)]() [![powershell-7](https://img.shields.io/badge/Powershell--7-Script-be123c?style=plastic&labelColor=0d1117)]() [![license](https://img.shields.io/badge/License-Gpl--3.0-9f1239?style=plastic&labelColor=0d1117)]()

</div>

---

Standard Notes Plus is a local-first encrypted note-taking workspace for Windows 10/11, engineered for personal knowledge management and research writing. The application encrypts every note client-side with end-to-end encryption before any data reaches the sync layer, while an offline vault preserves full read, edit, and search capability without connectivity. Markdown editing with live rendering, nested tags, and revision history support structured capture of journals, project logs, and reference material. A tray agent maintains background sync and scheduled encrypted backups, and a command-line helper exposes vault export, import, and tag-filtered operations for scripted workflows.

## 📋 System Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

- **Client-Side Encryption Pipeline**: Every note is sealed with the account key before persistence or sync; plaintext never touches disk or the wire, and the vault remains decryptable only with your credentials.

- **Local-First Encrypted Vault**: All entries, tags, and indexes reside in an encrypted local database, enabling full-text search, tag filtering, and editing with zero network dependency.

- **Live Markdown Editor**: Renders Markdown in real time, switches to a syntax-highlighted surface for fenced code blocks, and preserves formatting fidelity across export formats.

- **Nested Tag Hierarchy**: Organizes notes through multi-level tags and saved filters, with tag-scoped search that narrows results by project, journal, or research topic.

- **Revision History**: Captures versioned snapshots of each note on edit, allowing side-by-side comparison and rollback to any prior revision from the note context menu.

- **Cross-Device Reconciliation**: Syncs through a versioned protocol that merges concurrent edits and resolves conflicts deterministically, keeping desktop, mobile, and web clients aligned.

- **Encrypted Archive Export**: Produces password-protected vault archives from the File menu or the CLI helper, suitable for cold storage and archival snapshots.

- **Session Lock and Windows Hello**: Re-prompts for the account password or biometric unlock after a configurable idle interval, with an immediate lock action bound to a keyboard shortcut.

- **Background Tray Agent**: Sustains scheduled sync passes and automated backups while the main window is closed, registering at user logon through Task Scheduler.

- **Extensible Editor Set**: Ships with Markdown, code editor, checklist, and folder-tagging extensions; additional modules can be enabled or removed from the Settings panel.

## How It Works

Standard Notes Plus operates as a fully local-first encrypted workspace. Every note created in the editor is encrypted on the client machine before it ever touches disk or network transport. The application maintains a local encrypted database as the authoritative source for that installation, while an optional background sync layer reconciles changes with a Standard Notes account so the same content stays available across the desktop client, mobile apps, and the web interface.

**Encryption pipeline.** Note content, titles, and attachment payloads are sealed with the account key using XChaCha20-Poly1305 authenticated encryption. Key derivation favors memory-hard parameters, and the decrypted plaintext exists only in process memory during an active session. When the idle lock fires, in-memory plaintext is purged and the vault returns to a locked state until the account password or Windows Hello credential is supplied again.

**Local vault and indexing.** The encrypted database under the application data directory holds all entries alongside a search index. Because search and tag filtering query the local store, lookups, tag traversal, and note retrieval remain responsive with no network connection present. Nested tags are stored as structured metadata rather than filename conventions, which allows saved filters to narrow the note list by project, journal type, or any combination of parent and child tags.

**Markdown editing and live preview.** The editor renders Markdown in real time and switches to a syntax-highlighted view for fenced code blocks. Editor defaults are configurable per workspace, so a research vault can default to Markdown while a quick-capture context stays on plain text. Revision history is captured automatically as edits are committed, and prior revisions can be inspected or restored without leaving the editor.

**Revision history.** Each committed change produces a versioned snapshot that is retained in the encrypted store. Users can compare a current draft against earlier revisions, restore an older version as a new edit, and audit the timeline of a note's evolution. Snapshots participate in the same encryption scheme as live notes and respect the same idle-lock and access rules.

**Sync reconciliation.** When a sync pass runs, the client compares local revisions against the server state using a versioned protocol and uploads only changed, already-encrypted payloads. Conflicts are surfaced as duplicate revisions rather than silently overwritten, leaving the user to merge or discard. Sync can be scheduled on an interval, triggered manually, or disabled entirely for air-gapped or single-device configurations.

**Backups and export.** Encrypted archives can be produced from the application menu or the bundled command-line helper, each protected by a password-derived key, so cold backups and archival snapshots remain confidential at rest. Importing an archive merges it into the active vault while preserving tag structure and revision metadata.

**Session security and background operation.** A configurable idle timeout re-prompts for authentication, and a tray agent keeps scheduled sync and backup passes running when the main window is closed. All configuration, keybind overrides, and log output are written to predictable per-user paths, so administrators can audit or template deployments without touching the encrypted vault itself.

## Compatibility

Standard Notes Plus is built for Windows 10 (1809 or later, x64) and Windows 11 (22H2 or later recommended), and runs as a native desktop application with no external runtime dependencies. The client operates fully offline against a local encrypted vault, with optional account-based synchronization for multi-device workflows. Hardware expectations are modest: a dual-core 1.6 GHz processor and 2 GB of RAM suffice for typical personal knowledge management, while 8 GB and a quad-core 2.4 GHz or faster processor are recommended for large vaults exceeding 10,000 entries, heavy Markdown rendering, and concurrent revision history indexing.

The application integrates with the Windows ecosystem at several levels. The tray agent registers through Task Scheduler for logon startup and background sync, Windows Hello and PIN-based unlock are supported alongside account-password authentication, and system proxy configuration is honored for environments with restricted network egress. Display scaling from 100% to 200% is handled correctly across multi-monitor setups, and high-DPI rendering remains consistent for Markdown preview and the syntax-highlighted code editor.

Sync interoperability is maintained with Standard Notes mobile and web clients through the versioned sync protocol, and the client can be pointed at a self-hosted sync server for teams that require sync traffic to remain on their own network. Revision history is preserved across devices, and conflicting edits are reconciled through the same protocol version negotiation used by upstream clients. The local vault format is self-contained, so retiring a sync server does not affect readability of existing entries on any machine that holds a vault copy.

Extension compatibility follows the desktop release channel: the bundled Markdown, code editor, checklist, and folder tagging extensions are validated against the shipped build, and additional extensions can be added or removed from Settings > Extensions. Nightly-channel extensions are supported only when the application itself is opted into the nightly channel, since protocol-level changes may land ahead of stable releases. Keyboard shortcut overrides in `keybinds.json` are honored across all compatible extensions.

For automation and scripting, the bundled `snplus-cli` helper accepts vault path overrides, tag-filtered exports, and single-pass sync operations suitable for scheduled tasks and backup pipelines. Command-line invocations respect the same lock state and authentication prompts as the desktop UI, ensuring that scripted workflows cannot bypass session security. The encrypted export archive format is portable across machines running the same major version, and imports merge cleanly into an active vault without overwriting existing revisions.

## FAQ

### Is the local vault fully usable without a sync account?

Yes. Every entry is written to the encrypted database under `%LOCALAPPDATA%\Standard Notes Plus\vault\` first, and decryption, tag filtering, search, and revision browsing all run against that local store. A sync account is optional and only affects cross-device propagation; disabling sync leaves editing, export, and backups unchanged.

### Can Standard Notes Plus run alongside the classic Standard Notes client on the same machine?

Both can be installed at once because each maintains its own `%APPDATA%` settings folder and separate vault directory. Point them at different sync accounts, or keep one in local-only mode, to avoid concurrent writes that would otherwise produce duplicate revisions requiring manual reconciliation.

### Are attachments protected with the same scheme as note bodies?

Yes. Attached files are encrypted client-side with the same key family as note text before any upload, and the local attachment cache is persisted in encrypted form. Attachments are included in exports only when the encrypted archive format is selected.

### What happens to revision history after the retention window?

Revisions are stored per note in the local vault and pruned according to the configured retention policy. Raising the retention setting before pruning occurs preserves older snapshots; once pruned, earlier revisions cannot be recovered from the local store, so schedule encrypted archives if long-term history matters.

### Does the CLI operate on a locked vault?

Read and write operations require an unlocked vault. The CLI prompts for the account password, and a declined or timed-out prompt exits with code `3`. Scripted jobs should account for this by unlocking the vault first or by running against an exported archive instead.

### How does session lock interact with background sync?

Locking the vault clears decrypted content from memory but does not stop the tray agent's sync pass, which operates on encrypted payloads. Adjust `security.lockTimeoutMinutes` to balance convenience against exposure on shared machines; setting it to `0` disables automatic re-locking.

### Can the search index be rebuilt without touching note content?

Yes. Rebuilding the index from Settings > Advanced regenerates derived structures from the encrypted vault and leaves note bodies, tags, and revisions untouched. This is the recommended step after restoring a vault directory or when tag filtering returns stale results.

### Is telemetry ever able to capture note content?

No. Telemetry is opt-in and limited to crash metadata; note bodies, titles, tags, and attachment names are never included in any report. The setting can be verified and changed directly in `config.json` under `telemetry.enabled`.

## Disclaimer

Standard Notes Plus is provided as-is for personal knowledge management and research workflows. While the application implements client-side XChaCha20-Poly1305 encryption for note content and attachments, no software can guarantee absolute security against all threat models, including compromised operating systems, memory inspection tools, or weak account credentials. Users are responsible for maintaining the confidentiality of their account keys and for validating that their Windows environment meets the baseline requirements described in the Compatibility section. The local vault under `%LOCALAPPDATA%\Standard Notes Plus\vault\` is the authoritative copy for each machine; data loss can occur if backups are not configured via the encrypted archive export or the scheduled backup path. Sync reconciliation between the desktop client and other Standard Notes-compatible endpoints follows a versioned protocol, but concurrent edits from multiple devices may produce duplicate revisions that require manual merging. The tray agent, CLI helper, and extension set are delivered as part of the build and should be validated against your organization's software policy before deployment. Standard Notes Plus is an independent Windows client and is not affiliated with, endorsed by, or sponsored by Standard Notes, Inc. or Microsoft Corporation. Use of this software constitutes acceptance of these terms and of the License section that follows.

## License

Standard Notes Plus is distributed under the MIT License, a permissive, OSI-approved license that grants unrestricted permission to use, copy, modify, merge, publish, distribute, sublicense, and sell copies of the software, subject only to the conditions below.

**Grant of rights.** Any person obtaining a copy of the software and associated documentation files (the "Software") may deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so.

**Conditions.** The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software. Modified distributions must preserve the original notice text; attribution may be placed in an "About" dialog, a bundled NOTICE file, or equivalent documentation shipped with the build.

**Scope.** The license covers the desktop client, the bundled CLI helper, the tray agent, and the default extension set as shipped in official builds. Third-party dependencies retain their own licenses; a consolidated attribution manifest is generated at build time and installed alongside the application under the program directory.

**Contributions.** By submitting a pull request, patch, or other change for inclusion in the project, you agree to license your contribution under the same MIT terms and confirm you have the right to do so. No separate contributor agreement is required.

**Warranty.** THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

**Redistribution notes.** Rebuilt installers and repackaged archives should retain the version identifier and license text so downstream users can trace the build to its source revision. Removing the notice while redistributing compiled binaries is not permitted under the terms above.