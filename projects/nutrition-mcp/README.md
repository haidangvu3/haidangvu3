[← All projects](../../README.md)

# Nutrition MCP

**Integration adaptation** · TypeScript · Model Context Protocol · Node.js tests

This project adapts an existing Bevel Model Context Protocol integration. I focused on the tool interface and response schema so an AI client could work with selected nutrition information without receiving the full underlying health records.

![The MCP adapter selects food, serving, date and nutrients to send to an AI client while upstream records stay on the source side.](overview.svg)

*Simplified data flow with fictional field labels and no health records.*

## What the integration exposes

Nutrition tools can look up a food, work with a dated entry, or return totals against a goal. Responses are assembled from explicitly selected fields, such as food, serving, date, and nutrients. Fields that do not serve those tasks, such as the exact time of a meal, stay out of the response.

## Keeping operations separate

I adapted the tool surface so a request for one kind of information returns only the relevant result. Tests cover the response shape and tool isolation, including cases where an upstream record contains fields outside the intended response.

## Project ownership

The base integration is upstream work. This case study covers my adaptation and the tests around data selection and tool behavior.

[← All projects](../../README.md)
