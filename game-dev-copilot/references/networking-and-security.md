# Networking, Multiplayer, and Security

## Establish the model

Identify:
- client-server, listen server, peer-to-peer, or relay model;
- authoritative owner for each important state;
- replication frequency and serialization;
- session/lobby/match lifecycle;
- matchmaking and identity providers;
- trust boundaries and threat model.

## Failure conditions

Consider:
- latency and jitter;
- packet loss and reordering;
- timeout and reconnect;
- duplicate requests/messages;
- host migration where relevant;
- disconnect during state changes;
- stale or conflicting state;
- version mismatch;
- server/client clock differences.

## Security rules

- Do not trust client claims for currency, inventory, damage, progression, or competitive outcomes by default.
- Validate inputs and state transitions at the authority boundary.
- Avoid secrets in client builds, source control, logs, or screenshots.
- Do not log unnecessary personal data.
- Consider abuse, replay, injection, denial-of-service, and unauthorized access appropriate to the project.

Do not prescribe a security architecture without understanding the actual networking model and threat surface.
