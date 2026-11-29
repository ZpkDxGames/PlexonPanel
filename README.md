# PlexonPanel

PlexonPanel is a control plane for Paper servers. The [6.0.0 durability release](https://github.com/ZpkDxGames/PlexonPanel/releases/tag/v6.0.0) adds independent full-backup preflight gates, explicit local/Drive destinations, visible countdowns and reviewed recovery resolution. Protocol 3 and the existing configuration schemas remain compatible. See [v6 release and installation notes](docs/release-6.0.0.md). Preserve existing private configuration and instance identity when replacing JARs.

## Fleet and deployment contract

PlexonPanel coordinates multiple Paper 26.2 servers on Java 25 with one non-root Linux Host per instance, a browser Dashboard, and a coordination-only Worker or standalone relay. Signed Protocol 3 carries the shared fleet contract; Paper/Host configuration schemas are 5. Server UUID, node UUID and immutable instance key determine routing, authorization, paths and units. Display names can change independently.

The [PlexonPanel Dashboard](https://github.com/ZpkDxGames/PlexonPanel-Dashboard) is the browser interface and is deployed independently. Install the updated Host through existing instance units after staging acceptance. Preserve the prior working binaries, relay configuration and instance identities until verified rollback is ready.

## Matched components

Download `PlexonPanel-6.0.0.jar` (Paper plugin) and `plexonpanel-host-6.0.0.jar` (Linux service) from the [same release](https://github.com/ZpkDxGames/PlexonPanel/releases/tag/v6.0.0). Verify both against its `SHA256SUMS.txt`. The Host JAR is architecture-neutral Java, and CI checks Linux x64 and ARM64.

The release manifest records the matched Dashboard revision, CI runs and component evidence. Follow the [6.0.0 installation notes](docs/release-6.0.0.md) before adopting destination-aware Dashboard controls. Review the relay contract and the existing installation as part of the upgrade.

Paper owns pairing/device authority, Minecraft/JVM telemetry, players/chat and command execution. Host owns its exact Minecraft systemd service, cgroup accounting, private backups/provider state and retained namespace journal history. Healthy Host console is preferred; an explicitly enabled Paper fallback remains bounded, redacted and live-only. Host has read access to its paired server, no server-directory write access and no global journal group.

## Instance setup and migration

Use the canonical per-instance paths/accounts and units in [service deployment](docs/INSTANCE_SERVICE_DEPLOYMENT.md). Initialize the public node UUID once; allocate unique server UUIDs, keys and game/RCON ports in the root-controlled [node registry](docs/NODE_INSTANCE_REGISTRY.md). Host configuration planning/apply is an explicit local operation; [Paper bootstrap](docs/PAPER_FLEET_BOOTSTRAP.md) validates public authority before migrating configuration or creating keys. [Private configuration validation](docs/INSTANCE_CONFIGURATION_VALIDATION.md) checks owners/modes/ACLs, allowed groups and RCON consistency without printing secrets.

The [exact service/journal rule](docs/INSTANCE_AUTHORIZATION.md), stable shared node lock, bounded JVM shutdown, pinned read-authority helper and [private provider state](docs/PROVIDER_RUNTIME_STATE.md) are supplied in `host-agent/examples/fleet/`. All Hosts on one node obey one backup lease through archive/upload/recovery. Runtime token refresh uses isolated writable state; root-controlled provider seeds stay protected.

Ordinary restarts retain identities and device grants. [Intentional clone/rekey](docs/INSTANCE_CLONE_REKEY.md) allocates a new instance and preserves old/copied private state outside server backup includes. Pair each server independently; revocation/selection/confirmation/completion remain bound to the original server and signed session.

## Release gates and rollback

Use the [6.0.0 verification and staging notes](docs/release-6.0.0.md#verification) before changing a live installation. Verify two-server routing and controls, backup contention and integrity, namespace and filesystem isolation, recovery, browser behavior, migration, and rollback on staging. The release records any operational gates that still need an operator. The [5.0.0 release notes](docs/release-5.0.0.md) and [5.0.0 gate states](docs/release-gates-5.0.0.json) document the previous release line.

Original 4.0 binaries, private configuration, service paths, relay coordination and Caddy/certificate state must remain recoverable. Historical [4.0 source README](https://github.com/ZpkDxGames/PlexonPanel/blob/9efa8fcaf3d75d859e01fd712a2826aa8f974f29/README.md) describes that retained installation. No source merge grants permission to delete those materials or replace the standalone relay in isolation.

See [Protocol 3](docs/PROTOCOL.md), [privacy](PRIVACY.md), [changelog](CHANGELOG.md) and the synchronized Dashboard deployment gate for operational details.
