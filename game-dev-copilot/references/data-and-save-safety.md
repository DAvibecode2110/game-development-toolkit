# Data, Save, and Persistence Safety

## Treat persistence changes as high risk

Before editing, identify:
- current schema/version;
- save location and format;
- ownership and write timing;
- compatibility expectations;
- cloud/local sync behavior if present;
- backup/recovery behavior;
- migration entry points.

## Migration requirements

For a schema change:
1. define source and target versions;
2. make migration deterministic and idempotent where feasible;
3. preserve unknown/future fields when appropriate;
4. handle missing, malformed, partial, and corrupted data;
5. avoid destructive fallback defaults;
6. keep a recovery/backup path;
7. test migration from representative older versions;
8. test interrupted or repeated migration when relevant.

## Minimum test cases

- fresh save;
- current-version save;
- supported older save;
- missing fields;
- invalid/corrupt data;
- interrupted write;
- cloud conflict/sync failure where relevant;
- future-version save should not be silently overwritten.

Never reset or invalidate user progress without explicit authorization.
