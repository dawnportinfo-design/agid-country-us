# United States AGID Country Pack

Seed repository for United States (US).

## Purpose

This repo defines the safe AGID country model, postal status, source policy, quality gates, and synthetic conformance fixtures for United States. It is not a dump of personal addresses.

## Postal status

`postal-code-available-reliable-api`

## Address model

1. `country`
2. `state`
3. `county`
4. `municipality`
5. `street`
6. `delivery_point`
7. `unit`

## Notes

Large country. State, DC, territory, and megacity child repos are recommended.

## Privacy boundary

This repo stores AGID-compatible rules and metadata only. It must not contain personal address records, recipients, private coordinates, proof witnesses, private keys, or connector secrets.
