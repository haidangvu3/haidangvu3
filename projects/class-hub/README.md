[← All projects](../../README.md)

# Class Hub

**Single-user web prototype** · Next.js · TypeScript · SQLite · Canvas and GroupMe integrations

Course information lives in two places. Canvas has the official assignment and GroupMe often has the update students are trying to find. Class Hub brings both into a course-specific view without making the student search the two services separately.

![Class Hub mock interface with an assignment digest and an answer linked to a Canvas announcement and a GroupMe message.](overview.svg)

*Illustrated interface with fictional class content.*

## How it works

After selecting a course and the relevant chat groups, the user runs a sync. The app collects assignments, announcements, file references, and recent messages, then stores them in a local SQLite database. A rules-based score helps bring time-sensitive material into a per-course digest.

## How answers can be checked

A question is answered from the synced course material. References point back to the assignment or message behind the answer, and the interface can report when the materials do not answer it. The digest is cached per day and can be regenerated on demand.

## Prototype scope

The current build uses manual sync for a single user. File names and URLs are indexed, with document-text extraction outside this build.

[← All projects](../../README.md)
