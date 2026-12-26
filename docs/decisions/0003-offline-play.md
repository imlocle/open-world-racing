# ADR 0003 - Offline-first single-player

- Status: Accepted
- Date: 2026-12-26

## Context

Player ownership and career must work without services.

## Decision or proposal

Keep gameplay, content, settings and saves local.

## Alternatives considered

Cloud profiles and backend races would add service dependencies and ongoing operations.

## Consequences

Support local loading, recovery and offline play from first run.

## Limitations

Cross-device sync and competitive online services are deferred.

## Validation requirements

Test packaged first launch, complete loop, save and reload without a network.

## Related documentation

[Offline-first single-player specification](../architecture/save-system.md)
