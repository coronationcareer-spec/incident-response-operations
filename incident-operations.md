# Incident Operations

## Response Lifecycle
Detection -> Classification -> Investigation -> Recovery -> Review

## INC-001: Payment Service Outage
Severity: SEV-1
Status: Resolved

Scenario: Product payment processing becomes unavailable.

Assumed cause: Database connection exhaustion.

Resolution: Database connectivity restored and transaction validated.

## INC-002: Database Performance Degradation
Severity: SEV-2
Status: Investigating

Scenario: Increased database latency affects customer operations.

Investigation: Query performance, resource utilization and connection usage.

## Corrective Actions

- Improve database monitoring.
- Configure alert thresholds.
- Review connection management.
- Test recovery procedures.
