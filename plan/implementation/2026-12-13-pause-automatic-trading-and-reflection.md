# Pause automatic paper trading and reflection suggestions

## Decision

Keep scheduled preopen, manual review, intraday, and outcome evaluation analysis. Do not submit stock or option paper orders from those scheduled runs. Remove scheduled reflection and strategy evolution runs. Keep explicit manual entrypoints available.

## Implementation

1. Set both paper order execution flags to false for the deployed scheduler, and make false the code default for stock orders.
2. Remove reflection and strategy evolution from the default scheduler registry.
3. Update scheduler tests and deployment documentation to record the paused behavior.
4. Run unit tests, deploy the scheduler image to the Raspberry Pi, and verify effective flags, registered jobs, service health, and persistent Postgres storage.
