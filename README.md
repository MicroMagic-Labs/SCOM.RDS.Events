<p align="center"><img src="https://raw.githubusercontent.com/MicroMagic-Labs/SCOM.RDS.Events/3b022df51542984658e7d524d147d0302a23bcba/assets/micromagic-logo.webp" width="192" alt="MicroMagic logo"></p>

# MicroMagic | SCOM Remote Desktop Services (RDS) Event Management Pack

> **Smarter monitoring. Less noise. More control.**

Free Remote Desktop Services (RDS) event monitoring for Microsoft System Center Operations Manager (SCOM). Select individual event alerts and health monitors for RD Session Host, RD Connection Broker and RD Licensing, rather than relying solely on combined event monitors.

**[⬇ Download the sealed management pack and PDF guide (ZIP)](https://github.com/MicroMagic-Labs/SCOM.RDS.Events/releases/download/v1.0.0.0/Windows.RemoteDesktopServices.Events.Monitoring-1.0.0.0.zip)**

[Download the sealed management pack only (.mp)](https://raw.githubusercontent.com/MicroMagic-Labs/SCOM.RDS.Events/main/Windows.RemoteDesktopServices.Events.Monitoring.mp)

**Release version:** 1.0.0.0

## Why this management pack exists

Have you ever looked at an RDS alert and wished you could simply switch off one noisy event, without losing the monitoring that actually matters?

The native RDS management pack combines multiple event conditions into three complex monitors: RD Connection Broker Communication, Connection Request Management and Remote Desktop License Server Availability. This pack takes a different approach: one event at a time, so you can decide what deserves an alert and what should affect health.

## Design and features

There are **35 alerting rules and 35 corresponding two-state monitors**, all using the existing RDS role discoveries. All 70 workflows are switched off by default, and that's quite deliberate. The last thing you need after importing a new MP is a flood of alerts you didn't ask for.

| Choose a rule when… | Choose a monitor when… |
| --- | --- |
| You want an alert without changing object health. | You want the event to change object health as well as raise an alert. |
| You want repeat alerts suppressed by event ID and logging computer. | You want health to reset automatically after a configurable interval (7 days by default). |

Pick one approach per event unless you specifically want both. The timed reset isn't a confirmation that the problem has gone away. And nothing in this pack switches off the original Microsoft monitors for you; that decision stays firmly with the administrator.

## Changelog

| Version | Date | Change type | What changed |
| --- | --- | --- | --- |
| 1.0.0.0 | 10 Dec 2026 | First sealed release | Standardised the pack identity and kept the original workflow IDs. All rules and monitors ship disabled so administrators can enable individual events. |
| 1.0.0.0 | 9 Dec 2026 | Initial source | Defined 35 alert rules and 35 timed-reset monitors for RD Session Host, RD Connection Broker and RD Licensing events. |

## Default monitoring configuration

| Workflow type | Total | Enabled by default |
| --- | --- | --- |
| Rules | 35 | 0 |
| Unit monitors | 35 | 0 |
| Discoveries | 0 | 0 |


## Getting started

First, make sure the referenced native RDS MP is installed and the relevant RDS roles have been discovered.

1. In **Authoring > Management Pack Objects**, find the individual rule or monitor for an event you care about.
2. Create a scoped `Enabled` override for that workflow. Start small and build up the coverage that works for your environment.
3. For monitors, adjust `TimerWaitInSeconds` if the default seven-day reset isn't right for you.
4. Check the event filters, severity, alert suppression and health recovery before expanding the scope.

If you're planning to replace one of the original multi-event monitors, map and validate the coverage first, then use separate overrides to disable the original workflow. There's no need to switch everything on at once.

See the [administration guide (PDF)](MicroMagic_RDS_Events_1.0.0.0.pdf) for setup instructions and monitoring details.

## Downloads and releases

- [Releases](https://github.com/MicroMagic-Labs/SCOM.RDS.Events/releases) — sealed management packs and SHA-256 checksums.

Obtain the prerequisites listed in the administration guide from their original publishers. The release ZIP contains the sealed MicroMagic pack, its guide, release notes, MIT licence and checksums. Test the pack in a development management group before rolling it out.

## Limitations

This is an alternative to selected event monitoring workflows, not a replacement for the entire RDS MP. Disabled workflows do nothing until you enable them, and a timed reset doesn't mean the underlying fault has been fixed.

## Feedback

Found a bug, spotted something that could be better, or have an idea for a useful addition? We'd love to hear from you. Open a GitHub issue with the MP version, SCOM version and update rollup, target OS, effective workflow configuration, and what you expected versus what actually happened. Please sanitise diagnostics before sharing them and leave out identifying information and secrets.

☕ If these free management packs have helped you, you can [buy me a coffee](https://buymeacoffee.com/micromagic) to support continued development.

## Disclaimer

**No warranties.** This software and accompanying documentation are provided "as is" and "as available", without warranty, representation or condition of any kind, whether express, implied or statutory. To the fullest extent permitted by applicable law, all implied warranties and conditions, including merchantability, satisfactory quality, fitness for a particular purpose, non-infringement and accuracy, are excluded.

**Test before production.** Thoroughly test the software in a controlled lab, sandbox or staging environment before using it on live systems, real data or production workloads. Review the monitoring configuration, maintain appropriate backups and validate compatibility with your environment.

**Use at your own risk.** You assume responsibility for installing, running and relying on this software. To the fullest extent permitted by applicable law, the authors and contributors are not liable for loss, damage, downtime, data loss or corruption, security incidents, or indirect, incidental, special or consequential losses arising from its use or inability to use it.

**Statutory rights.** Nothing in this disclaimer excludes or limits any liability, warranty, remedy or right that cannot lawfully be excluded or limited under applicable law, including liability for death or personal injury caused by negligence, fraud or fraudulent misrepresentation, and mandatory consumer rights where applicable. Rights and remedies may vary by jurisdiction.

**Independent community software.** MicroMagic is independently developed community software, not an official Microsoft product or endorsed or supported by Microsoft. Community support is best-effort; there is no guaranteed response time or commitment to continued maintenance.

## Licence

The MIT licence covers MicroMagic-authored software and accompanying documentation. Obtain Microsoft management packs and other prerequisites separately under the terms of their original publishers.

<details>
<summary>MIT licence terms</summary>

MIT License

Copyright (c) 2026 MicroMagic

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

</details>

---

**MicroMagic** · Independently developed community software; not an official Microsoft product.
