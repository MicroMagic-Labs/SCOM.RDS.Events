<p align="center"><img src="assets/micromagic-logo.webp" width="192" alt="MicroMagic logo"></p>

# MicroMagic | Remote Desktop Services Monitoring

> **Smarter monitoring. Less noise. More control.**

Independent community management pack for System Center Operations Manager (SCOM).

**Status:** pre-release development · **Source version:** 1.0.0.0

## Why this management pack exists

The native RDS management pack groups multiple event conditions into complex monitors for RD Connection Broker Communication, Connection Request Management and Remote Desktop License Server Availability. Individual event workflows make it easier to tune alert noise, select operationally relevant events and control recovery behaviour.

## Design and features

Provides 35 event alerting rules and 35 corresponding two-state timed-reset monitors, reusing native RDS discoveries. All 70 are deliberately disabled by default, so importing the pack does not activate additional event monitoring. Rules alert without changing health and suppress duplicates by event ID and logging computer. Monitors change health and reset after 604800 seconds (7 days) by default; a timed reset is not proof of resolution. Enable either the rule or monitor for an event, not both, unless duplicate alerts are intentional. The pack does not automatically disable native Microsoft workflows.

## Default monitoring configuration

| Workflow type | Total | Enabled in source |
| --- | --- | --- |
| Rules | 35 | 0 |
| Unit monitors | 35 | 0 |
| Discoveries | 0 | 0 |


## Installation and configuration

Install the referenced native RDS MP and confirm the relevant RDS roles are discovered. In Authoring > Management Pack Objects, find the individual rules or monitors; create scoped Enabled overrides. Review original RDS multi-event monitors and only disable them through separate overrides after coverage has been mapped and validated. Adjust TimerWaitInSeconds if needed. Check events, alert severity, suppression and health recovery in a controlled validation environment.

Read the [administration guide](docs/Administration-Guide.md) for dependencies, individual workflow IDs, defaults, override parameters, tasks, views and limitations.

## Source and releases

- [Management pack XML](src/Custom.Windows.RemoteDesktopServices.Monitoring.xml) — development source, not a sealed release.
- [Release checklist](docs/RELEASE-CHECKLIST.md) — validation requirements.
- [Releases](https://github.com/MicroMagic-Labs/SCOM.RDS.Events/releases) — no published sealed release yet.

The intended distribution model is a sealed MP with separate unsealed override MPs. Compatibility and upgrade validation are pending. Do not interpret this source version as a supported production release.

## Limitations

An event-driven alternative for selected native workflows, not a replacement for the entire RDS management pack. Disabled workflows provide no coverage until enabled. A timed reset clears health state without confirming remediation.

## Feedback

When reporting an issue, include the MP version, SCOM version/update rollup, target OS, effective workflow configuration, expected behaviour and actual behaviour. Remove identifying information and secrets from diagnostics before sharing.

## Licence

Distribution and licensing pending review.

---

**MicroMagic** · Independently developed community software; not an official Microsoft product.
