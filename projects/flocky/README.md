[← All projects](../../README.md)

# Flocky

**iOS place-research prototype** · SwiftUI · place search · public-source reporting

Flocky helps someone look up public information for a place they care about. The person chooses a location and search radius, then sees a report organized by source, with a route back to the original publisher.

![Neutral map mockup with a selected search radius beside a report distinguishing zero results, no coverage and source unavailable.](overview.svg)

*Illustrated report for a fictional area.*

## From place search to report

The experience starts with an area on a map and leads to a dated breakdown of the sources available for that area. The report shows geographic coverage, freshness, and a link to the original source where available.

## Designing for missing information

A successful search that returns zero results, a source that does not cover the area, and a source that cannot be reached are three distinct states. The report presents each directly. It also preserves the source’s wording so a person can check what was actually published.

## Returning to an area

The prototype explores saved places, previous checks, and explicitly saved offline areas. The focus is making it easy to revisit what was checked and inspect the sources behind a report.

[← All projects](../../README.md)
