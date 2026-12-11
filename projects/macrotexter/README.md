[← All projects](../../README.md)

# MacroTexter

**Messaging and nutrition prototype** · Next.js · TypeScript · Postgres · Linq

MacroTexter experiments with logging food and weight in a text conversation. Someone can enter a meal, send a correction, or ask what is left for the day without navigating several screens.

![A fictional meal text and reply beside three processing steps: receive, resolve and record once.](overview.svg)

*Illustrative messages and storage flow. No personal nutrition data.*

## Message to recorded entry

Incoming messages enter a durable Postgres inbox. Simple requests such as a weigh-in, daily totals, or a saved meal take deterministic paths. Ambiguous food descriptions use a bounded model step to interpret the text and look up a candidate food and serving before the app calculates totals from stored values.

## Handling repeat delivery

A messaging provider can retry an event. Repeated message identifiers must not create duplicate entries. The project tests duplicate events, stale worker recovery, and transaction rollback. For a meal photo, the flow asks the user to confirm the proposed entries before writing them.

## Prototype scope

The application has local build and integration tests. A full round trip on a live messaging number remains a deployment verification step.

[← All projects](../../README.md)
