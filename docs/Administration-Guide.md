# Remote Desktop Services Monitoring — administration guide

**MicroMagic | Source version 1.0.0.0 | Community preview**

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

## Default monitoring configuration

| Workflow type | Total | Enabled in source |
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

## Dependencies

Versions referenced in the source manifest; not a tested compatibility matrix.

| Alias | Management pack ID | Referenced version |
| --- | --- | --- |
| Windows | `Microsoft.Windows.Library` | 6.1.7221.0 |
| SystemHealth | `System.Health.Library` | 6.1.7221.0 |
| System | `System.Library` | 6.1.7221.0 |
| RDS | `Microsoft.Windows.Server.2016.RemoteDesktopServices` | 10.0.6.0 |

## Workflow inventory

IDs below omit common prefix `Custom.Windows.RemoteDesktopServices.Monitoring.`. Enabled values reflect workflow definitions, not effective configuration after overrides.

### Rules (35)

| Display name | ID suffix | Target | Enabled | Key defaults |
| --- | --- | --- | --- | --- |
| RD Connection Broker Communication ID 1014 | `BrokerCommunication.Event1014.Rule` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDSessionHost` | No | — |
| RD Connection Broker Communication ID 1013 | `BrokerCommunication.Event1013.Rule` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDSessionHost` | No | — |
| RD Connection Broker Communication ID 1296 | `BrokerCommunication.Event1296.Rule` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDSessionHost` | No | — |
| RD Connection Broker Communication ID 1284 | `BrokerCommunication.Event1284.Rule` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDSessionHost` | No | — |
| RD Connection Broker Communication ID 1306 | `BrokerCommunication.Event1306.Rule` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDSessionHost` | No | — |
| RD Connection Broker Communication ID 1298 | `BrokerCommunication.Event1298.Rule` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDSessionHost` | No | — |
| RD Connection Broker Communication ID 1299 | `BrokerCommunication.Event1299.Rule` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDSessionHost` | No | — |
| RD Connection Broker Communication ID 1282 | `BrokerCommunication.Event1282.Rule` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDSessionHost` | No | — |
| RD Connection Broker Communication ID 1300 | `BrokerCommunication.Event1300.Rule` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDSessionHost` | No | — |
| Connection Request Management ID 1298 | `ConnectionRequest.Event1298.Rule` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDConnectionBroker` | No | — |
| Connection Request Management ID 1297 | `ConnectionRequest.Event1297.Rule` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDConnectionBroker` | No | — |
| Connection Request Management ID 1281 | `ConnectionRequest.Event1281.Rule` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDConnectionBroker` | No | — |
| Connection Request Management ID 1280 | `ConnectionRequest.Event1280.Rule` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDConnectionBroker` | No | — |
| Connection Request Management ID 1282 | `ConnectionRequest.Event1282.Rule` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDConnectionBroker` | No | — |
| Connection Request Management ID 945 | `ConnectionRequest.Event945.Rule` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDConnectionBroker` | No | — |
| Connection Request Management ID 785 | `ConnectionRequest.Event785.Rule` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDConnectionBroker` | No | — |
| Connection Request Management ID 770 | `ConnectionRequest.Event770.Rule` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDConnectionBroker` | No | — |
| Connection Request Management ID 771 | `ConnectionRequest.Event771.Rule` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDConnectionBroker` | No | — |
| Connection Request Management ID 802 | `ConnectionRequest.Event802.Rule` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDConnectionBroker` | No | — |
| Connection Request Management ID 1022 | `ConnectionRequest.Event1022.Rule` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDConnectionBroker` | No | — |
| Connection Request Management ID 804 | `ConnectionRequest.Event804.Rule` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDConnectionBroker` | No | — |
| Connection Request Management ID 896 | `ConnectionRequest.Event896.Rule` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDConnectionBroker` | No | — |
| Connection Request Management ID 899 | `ConnectionRequest.Event899.Rule` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDConnectionBroker` | No | — |
| Remote Desktop License Server Availability ID 4117 | `LicenseAvailability.Event4117.Rule` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDLicensing` | No | — |
| Remote Desktop License Server Availability ID 36 | `LicenseAvailability.Event36.Rule` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDLicensing` | No | — |
| Remote Desktop License Server Availability ID 4142 | `LicenseAvailability.Event4142.Rule` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDLicensing` | No | — |
| Remote Desktop License Server Availability ID 4115 | `LicenseAvailability.Event4115.Rule` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDLicensing` | No | — |
| Remote Desktop License Server Availability ID 4104 | `LicenseAvailability.Event4104.Rule` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDLicensing` | No | — |
| Remote Desktop License Server Availability ID 27 | `LicenseAvailability.Event27.Rule` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDLicensing` | No | — |
| Remote Desktop License Server Availability ID 28 | `LicenseAvailability.Event28.Rule` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDLicensing` | No | — |
| Remote Desktop License Server Availability ID 30 | `LicenseAvailability.Event30.Rule` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDLicensing` | No | — |
| Remote Desktop License Server Availability ID 4097 | `LicenseAvailability.Event4097.Rule` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDLicensing` | No | — |
| Remote Desktop License Server Availability ID 37 | `LicenseAvailability.Event37.Rule` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDLicensing` | No | — |
| Remote Desktop License Server Availability ID 3 | `LicenseAvailability.Event3.Rule` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDLicensing` | No | — |
| Remote Desktop License Server Availability ID 1 | `LicenseAvailability.Event1.Rule` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDLicensing` | No | — |

### Unit monitors (35)

| Display name | ID suffix | Target | Enabled | Key defaults | Alert generation |
| --- | --- | --- | --- | --- | --- |
| RD Connection Broker Communication ID 1014 | `BrokerCommunication.Event1014.Monitor` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDSessionHost` | No | TimerWaitInSeconds=604800 | Configured; requires enabled monitor |
| RD Connection Broker Communication ID 1013 | `BrokerCommunication.Event1013.Monitor` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDSessionHost` | No | TimerWaitInSeconds=604800 | Configured; requires enabled monitor |
| RD Connection Broker Communication ID 1296 | `BrokerCommunication.Event1296.Monitor` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDSessionHost` | No | TimerWaitInSeconds=604800 | Configured; requires enabled monitor |
| RD Connection Broker Communication ID 1284 | `BrokerCommunication.Event1284.Monitor` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDSessionHost` | No | TimerWaitInSeconds=604800 | Configured; requires enabled monitor |
| RD Connection Broker Communication ID 1306 | `BrokerCommunication.Event1306.Monitor` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDSessionHost` | No | TimerWaitInSeconds=604800 | Configured; requires enabled monitor |
| RD Connection Broker Communication ID 1298 | `BrokerCommunication.Event1298.Monitor` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDSessionHost` | No | TimerWaitInSeconds=604800 | Configured; requires enabled monitor |
| RD Connection Broker Communication ID 1299 | `BrokerCommunication.Event1299.Monitor` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDSessionHost` | No | TimerWaitInSeconds=604800 | Configured; requires enabled monitor |
| RD Connection Broker Communication ID 1282 | `BrokerCommunication.Event1282.Monitor` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDSessionHost` | No | TimerWaitInSeconds=604800 | Configured; requires enabled monitor |
| RD Connection Broker Communication ID 1300 | `BrokerCommunication.Event1300.Monitor` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDSessionHost` | No | TimerWaitInSeconds=604800 | Configured; requires enabled monitor |
| Connection Request Management ID 1298 | `ConnectionRequest.Event1298.Monitor` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDConnectionBroker` | No | TimerWaitInSeconds=604800 | Configured; requires enabled monitor |
| Connection Request Management ID 1297 | `ConnectionRequest.Event1297.Monitor` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDConnectionBroker` | No | TimerWaitInSeconds=604800 | Configured; requires enabled monitor |
| Connection Request Management ID 1281 | `ConnectionRequest.Event1281.Monitor` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDConnectionBroker` | No | TimerWaitInSeconds=604800 | Configured; requires enabled monitor |
| Connection Request Management ID 1280 | `ConnectionRequest.Event1280.Monitor` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDConnectionBroker` | No | TimerWaitInSeconds=604800 | Configured; requires enabled monitor |
| Connection Request Management ID 1282 | `ConnectionRequest.Event1282.Monitor` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDConnectionBroker` | No | TimerWaitInSeconds=604800 | Configured; requires enabled monitor |
| Connection Request Management ID 945 | `ConnectionRequest.Event945.Monitor` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDConnectionBroker` | No | TimerWaitInSeconds=604800 | Configured; requires enabled monitor |
| Connection Request Management ID 785 | `ConnectionRequest.Event785.Monitor` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDConnectionBroker` | No | TimerWaitInSeconds=604800 | Configured; requires enabled monitor |
| Connection Request Management ID 770 | `ConnectionRequest.Event770.Monitor` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDConnectionBroker` | No | TimerWaitInSeconds=604800 | Configured; requires enabled monitor |
| Connection Request Management ID 771 | `ConnectionRequest.Event771.Monitor` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDConnectionBroker` | No | TimerWaitInSeconds=604800 | Configured; requires enabled monitor |
| Connection Request Management ID 802 | `ConnectionRequest.Event802.Monitor` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDConnectionBroker` | No | TimerWaitInSeconds=604800 | Configured; requires enabled monitor |
| Connection Request Management ID 1022 | `ConnectionRequest.Event1022.Monitor` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDConnectionBroker` | No | TimerWaitInSeconds=604800 | Configured; requires enabled monitor |
| Connection Request Management ID 804 | `ConnectionRequest.Event804.Monitor` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDConnectionBroker` | No | TimerWaitInSeconds=604800 | Configured; requires enabled monitor |
| Connection Request Management ID 896 | `ConnectionRequest.Event896.Monitor` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDConnectionBroker` | No | TimerWaitInSeconds=604800 | Configured; requires enabled monitor |
| Connection Request Management ID 899 | `ConnectionRequest.Event899.Monitor` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDConnectionBroker` | No | TimerWaitInSeconds=604800 | Configured; requires enabled monitor |
| Remote Desktop License Server Availability ID 4117 | `LicenseAvailability.Event4117.Monitor` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDLicensing` | No | TimerWaitInSeconds=604800 | Configured; requires enabled monitor |
| Remote Desktop License Server Availability ID 36 | `LicenseAvailability.Event36.Monitor` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDLicensing` | No | TimerWaitInSeconds=604800 | Configured; requires enabled monitor |
| Remote Desktop License Server Availability ID 4142 | `LicenseAvailability.Event4142.Monitor` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDLicensing` | No | TimerWaitInSeconds=604800 | Configured; requires enabled monitor |
| Remote Desktop License Server Availability ID 4115 | `LicenseAvailability.Event4115.Monitor` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDLicensing` | No | TimerWaitInSeconds=604800 | Configured; requires enabled monitor |
| Remote Desktop License Server Availability ID 4104 | `LicenseAvailability.Event4104.Monitor` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDLicensing` | No | TimerWaitInSeconds=604800 | Configured; requires enabled monitor |
| Remote Desktop License Server Availability ID 27 | `LicenseAvailability.Event27.Monitor` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDLicensing` | No | TimerWaitInSeconds=604800 | Configured; requires enabled monitor |
| Remote Desktop License Server Availability ID 28 | `LicenseAvailability.Event28.Monitor` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDLicensing` | No | TimerWaitInSeconds=604800 | Configured; requires enabled monitor |
| Remote Desktop License Server Availability ID 30 | `LicenseAvailability.Event30.Monitor` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDLicensing` | No | TimerWaitInSeconds=604800 | Configured; requires enabled monitor |
| Remote Desktop License Server Availability ID 4097 | `LicenseAvailability.Event4097.Monitor` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDLicensing` | No | TimerWaitInSeconds=604800 | Configured; requires enabled monitor |
| Remote Desktop License Server Availability ID 37 | `LicenseAvailability.Event37.Monitor` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDLicensing` | No | TimerWaitInSeconds=604800 | Configured; requires enabled monitor |
| Remote Desktop License Server Availability ID 3 | `LicenseAvailability.Event3.Monitor` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDLicensing` | No | TimerWaitInSeconds=604800 | Configured; requires enabled monitor |
| Remote Desktop License Server Availability ID 1 | `LicenseAvailability.Event1.Monitor` | `RDS!Microsoft.Windows.Server.10.0.RemoteDesktopServicesRole.Service.RDLicensing` | No | TimerWaitInSeconds=604800 | Configured; requires enabled monitor |

### Discoveries (0)

None; existing classes are reused.
### Tasks and views

None.
## Overrideable parameters

Custom parameter declarations and literal workflow defaults. Target-derived values require effective configuration review. Standard Enabled and alert settings may also be available.

| Workflow ID suffix | Custom parameters / defaults |
| --- | --- |
| `BrokerCommunication.Event1014.Rule` | No custom parameters identified; standard SCOM overrides may apply. |
| `BrokerCommunication.Event1013.Rule` | No custom parameters identified; standard SCOM overrides may apply. |
| `BrokerCommunication.Event1296.Rule` | No custom parameters identified; standard SCOM overrides may apply. |
| `BrokerCommunication.Event1284.Rule` | No custom parameters identified; standard SCOM overrides may apply. |
| `BrokerCommunication.Event1306.Rule` | No custom parameters identified; standard SCOM overrides may apply. |
| `BrokerCommunication.Event1298.Rule` | No custom parameters identified; standard SCOM overrides may apply. |
| `BrokerCommunication.Event1299.Rule` | No custom parameters identified; standard SCOM overrides may apply. |
| `BrokerCommunication.Event1282.Rule` | No custom parameters identified; standard SCOM overrides may apply. |
| `BrokerCommunication.Event1300.Rule` | No custom parameters identified; standard SCOM overrides may apply. |
| `ConnectionRequest.Event1298.Rule` | No custom parameters identified; standard SCOM overrides may apply. |
| `ConnectionRequest.Event1297.Rule` | No custom parameters identified; standard SCOM overrides may apply. |
| `ConnectionRequest.Event1281.Rule` | No custom parameters identified; standard SCOM overrides may apply. |
| `ConnectionRequest.Event1280.Rule` | No custom parameters identified; standard SCOM overrides may apply. |
| `ConnectionRequest.Event1282.Rule` | No custom parameters identified; standard SCOM overrides may apply. |
| `ConnectionRequest.Event945.Rule` | No custom parameters identified; standard SCOM overrides may apply. |
| `ConnectionRequest.Event785.Rule` | No custom parameters identified; standard SCOM overrides may apply. |
| `ConnectionRequest.Event770.Rule` | No custom parameters identified; standard SCOM overrides may apply. |
| `ConnectionRequest.Event771.Rule` | No custom parameters identified; standard SCOM overrides may apply. |
| `ConnectionRequest.Event802.Rule` | No custom parameters identified; standard SCOM overrides may apply. |
| `ConnectionRequest.Event1022.Rule` | No custom parameters identified; standard SCOM overrides may apply. |
| `ConnectionRequest.Event804.Rule` | No custom parameters identified; standard SCOM overrides may apply. |
| `ConnectionRequest.Event896.Rule` | No custom parameters identified; standard SCOM overrides may apply. |
| `ConnectionRequest.Event899.Rule` | No custom parameters identified; standard SCOM overrides may apply. |
| `LicenseAvailability.Event4117.Rule` | No custom parameters identified; standard SCOM overrides may apply. |
| `LicenseAvailability.Event36.Rule` | No custom parameters identified; standard SCOM overrides may apply. |
| `LicenseAvailability.Event4142.Rule` | No custom parameters identified; standard SCOM overrides may apply. |
| `LicenseAvailability.Event4115.Rule` | No custom parameters identified; standard SCOM overrides may apply. |
| `LicenseAvailability.Event4104.Rule` | No custom parameters identified; standard SCOM overrides may apply. |
| `LicenseAvailability.Event27.Rule` | No custom parameters identified; standard SCOM overrides may apply. |
| `LicenseAvailability.Event28.Rule` | No custom parameters identified; standard SCOM overrides may apply. |
| `LicenseAvailability.Event30.Rule` | No custom parameters identified; standard SCOM overrides may apply. |
| `LicenseAvailability.Event4097.Rule` | No custom parameters identified; standard SCOM overrides may apply. |
| `LicenseAvailability.Event37.Rule` | No custom parameters identified; standard SCOM overrides may apply. |
| `LicenseAvailability.Event3.Rule` | No custom parameters identified; standard SCOM overrides may apply. |
| `LicenseAvailability.Event1.Rule` | No custom parameters identified; standard SCOM overrides may apply. |
| `BrokerCommunication.Event1014.Monitor` | `TimerWaitInSeconds`=`604800` |
| `BrokerCommunication.Event1013.Monitor` | `TimerWaitInSeconds`=`604800` |
| `BrokerCommunication.Event1296.Monitor` | `TimerWaitInSeconds`=`604800` |
| `BrokerCommunication.Event1284.Monitor` | `TimerWaitInSeconds`=`604800` |
| `BrokerCommunication.Event1306.Monitor` | `TimerWaitInSeconds`=`604800` |
| `BrokerCommunication.Event1298.Monitor` | `TimerWaitInSeconds`=`604800` |
| `BrokerCommunication.Event1299.Monitor` | `TimerWaitInSeconds`=`604800` |
| `BrokerCommunication.Event1282.Monitor` | `TimerWaitInSeconds`=`604800` |
| `BrokerCommunication.Event1300.Monitor` | `TimerWaitInSeconds`=`604800` |
| `ConnectionRequest.Event1298.Monitor` | `TimerWaitInSeconds`=`604800` |
| `ConnectionRequest.Event1297.Monitor` | `TimerWaitInSeconds`=`604800` |
| `ConnectionRequest.Event1281.Monitor` | `TimerWaitInSeconds`=`604800` |
| `ConnectionRequest.Event1280.Monitor` | `TimerWaitInSeconds`=`604800` |
| `ConnectionRequest.Event1282.Monitor` | `TimerWaitInSeconds`=`604800` |
| `ConnectionRequest.Event945.Monitor` | `TimerWaitInSeconds`=`604800` |
| `ConnectionRequest.Event785.Monitor` | `TimerWaitInSeconds`=`604800` |
| `ConnectionRequest.Event770.Monitor` | `TimerWaitInSeconds`=`604800` |
| `ConnectionRequest.Event771.Monitor` | `TimerWaitInSeconds`=`604800` |
| `ConnectionRequest.Event802.Monitor` | `TimerWaitInSeconds`=`604800` |
| `ConnectionRequest.Event1022.Monitor` | `TimerWaitInSeconds`=`604800` |
| `ConnectionRequest.Event804.Monitor` | `TimerWaitInSeconds`=`604800` |
| `ConnectionRequest.Event896.Monitor` | `TimerWaitInSeconds`=`604800` |
| `ConnectionRequest.Event899.Monitor` | `TimerWaitInSeconds`=`604800` |
| `LicenseAvailability.Event4117.Monitor` | `TimerWaitInSeconds`=`604800` |
| `LicenseAvailability.Event36.Monitor` | `TimerWaitInSeconds`=`604800` |
| `LicenseAvailability.Event4142.Monitor` | `TimerWaitInSeconds`=`604800` |
| `LicenseAvailability.Event4115.Monitor` | `TimerWaitInSeconds`=`604800` |
| `LicenseAvailability.Event4104.Monitor` | `TimerWaitInSeconds`=`604800` |
| `LicenseAvailability.Event27.Monitor` | `TimerWaitInSeconds`=`604800` |
| `LicenseAvailability.Event28.Monitor` | `TimerWaitInSeconds`=`604800` |
| `LicenseAvailability.Event30.Monitor` | `TimerWaitInSeconds`=`604800` |
| `LicenseAvailability.Event4097.Monitor` | `TimerWaitInSeconds`=`604800` |
| `LicenseAvailability.Event37.Monitor` | `TimerWaitInSeconds`=`604800` |
| `LicenseAvailability.Event3.Monitor` | `TimerWaitInSeconds`=`604800` |
| `LicenseAvailability.Event1.Monitor` | `TimerWaitInSeconds`=`604800` |

## Event mapping and recovery

| Event | Event log | Description |
| --- | --- | --- |
| RD Connection Broker Communication ID 1014 | Microsoft-Windows-TerminalServices-SessionBroker-Client/Operational | Windows event ID 1014 in Microsoft-Windows-TerminalServices-SessionBroker-Client/Operational; Channel = Microsoft-Windows-TerminalServices-SessionBroker-Client/Operational. Original severity: Critical. Target: RDSessionHost. Alert-only rule; duplicates suppressed by event ID and logging computer. |
| RD Connection Broker Communication ID 1013 | Microsoft-Windows-TerminalServices-SessionBroker-Client/Operational | Windows event ID 1013 in Microsoft-Windows-TerminalServices-SessionBroker-Client/Operational; Channel = Microsoft-Windows-TerminalServices-SessionBroker-Client/Operational. Original severity: Critical. Target: RDSessionHost. Alert-only rule; duplicates suppressed by event ID and logging computer. |
| RD Connection Broker Communication ID 1296 | Microsoft-Windows-TerminalServices-SessionBroker-Client/Operational | Windows event ID 1296 in Microsoft-Windows-TerminalServices-SessionBroker-Client/Operational; Channel = Microsoft-Windows-TerminalServices-SessionBroker-Client/Operational. Original severity: Critical. Target: RDSessionHost. Alert-only rule; duplicates suppressed by event ID and logging computer. |
| RD Connection Broker Communication ID 1284 | Microsoft-Windows-TerminalServices-SessionBroker-Client/Operational | Windows event ID 1284 in Microsoft-Windows-TerminalServices-SessionBroker-Client/Operational; Channel = Microsoft-Windows-TerminalServices-SessionBroker-Client/Operational. Original severity: Critical. Target: RDSessionHost. Alert-only rule; duplicates suppressed by event ID and logging computer. |
| RD Connection Broker Communication ID 1306 | Microsoft-Windows-TerminalServices-SessionBroker-Client/Operational | Windows event ID 1306 in Microsoft-Windows-TerminalServices-SessionBroker-Client/Operational; Channel = Microsoft-Windows-TerminalServices-SessionBroker-Client/Operational. Original severity: Critical. Target: RDSessionHost. Alert-only rule; duplicates suppressed by event ID and logging computer. |
| RD Connection Broker Communication ID 1298 | Microsoft-Windows-TerminalServices-SessionBroker-Client/Operational | Windows event ID 1298 in Microsoft-Windows-TerminalServices-SessionBroker-Client/Operational; Channel = Microsoft-Windows-TerminalServices-SessionBroker-Client/Operational. Original severity: Critical. Target: RDSessionHost. Alert-only rule; duplicates suppressed by event ID and logging computer. |
| RD Connection Broker Communication ID 1299 | Microsoft-Windows-TerminalServices-SessionBroker-Client/Operational | Windows event ID 1299 in Microsoft-Windows-TerminalServices-SessionBroker-Client/Operational; Channel = Microsoft-Windows-TerminalServices-SessionBroker-Client/Operational. Original severity: Critical. Target: RDSessionHost. Alert-only rule; duplicates suppressed by event ID and logging computer. |
| RD Connection Broker Communication ID 1282 | Microsoft-Windows-TerminalServices-SessionBroker-Client/Operational | Windows event ID 1282 in Microsoft-Windows-TerminalServices-SessionBroker-Client/Operational; Channel = Microsoft-Windows-TerminalServices-SessionBroker-Client/Operational. Original severity: Warning. Target: RDSessionHost. Alert-only rule; duplicates suppressed by event ID and logging computer. |
| RD Connection Broker Communication ID 1300 | Microsoft-Windows-TerminalServices-SessionBroker-Client/Operational | Windows event ID 1300 in Microsoft-Windows-TerminalServices-SessionBroker-Client/Operational; Channel = Microsoft-Windows-TerminalServices-SessionBroker-Client/Operational. Original severity: Warning. Target: RDSessionHost. Alert-only rule; duplicates suppressed by event ID and logging computer. |
| Connection Request Management ID 1298 | Microsoft-Windows-TerminalServices-SessionBroker/Operational | Windows event ID 1298 in Microsoft-Windows-TerminalServices-SessionBroker/Operational; Channel = Microsoft-Windows-TerminalServices-SessionBroker/Operational. Original severity: Critical. Target: RDConnectionBroker. Alert-only rule; duplicates suppressed by event ID and logging computer. |
| Connection Request Management ID 1297 | Microsoft-Windows-TerminalServices-SessionBroker/Operational | Windows event ID 1297 in Microsoft-Windows-TerminalServices-SessionBroker/Operational; Channel = Microsoft-Windows-TerminalServices-SessionBroker/Operational. Original severity: Critical. Target: RDConnectionBroker. Alert-only rule; duplicates suppressed by event ID and logging computer. |
| Connection Request Management ID 1281 | Microsoft-Windows-TerminalServices-SessionBroker/Operational | Windows event ID 1281 in Microsoft-Windows-TerminalServices-SessionBroker/Operational; Channel = Microsoft-Windows-TerminalServices-SessionBroker/Operational. Original severity: Critical. Target: RDConnectionBroker. Alert-only rule; duplicates suppressed by event ID and logging computer. |
| Connection Request Management ID 1280 | Microsoft-Windows-TerminalServices-SessionBroker/Operational | Windows event ID 1280 in Microsoft-Windows-TerminalServices-SessionBroker/Operational; Channel = Microsoft-Windows-TerminalServices-SessionBroker/Operational. Original severity: Critical. Target: RDConnectionBroker. Alert-only rule; duplicates suppressed by event ID and logging computer. |
| Connection Request Management ID 1282 | Microsoft-Windows-TerminalServices-SessionBroker/Operational | Windows event ID 1282 in Microsoft-Windows-TerminalServices-SessionBroker/Operational; Channel = Microsoft-Windows-TerminalServices-SessionBroker/Operational. Original severity: Critical. Target: RDConnectionBroker. Alert-only rule; duplicates suppressed by event ID and logging computer. |
| Connection Request Management ID 945 | Microsoft-Windows-TerminalServices-SessionBroker/Operational | Windows event ID 945 in Microsoft-Windows-TerminalServices-SessionBroker/Operational; Channel = Microsoft-Windows-TerminalServices-SessionBroker/Operational. Original severity: Critical. Target: RDConnectionBroker. Alert-only rule; duplicates suppressed by event ID and logging computer. |
| Connection Request Management ID 785 | Microsoft-Windows-TerminalServices-SessionBroker/Operational | Windows event ID 785 in Microsoft-Windows-TerminalServices-SessionBroker/Operational; Channel = Microsoft-Windows-TerminalServices-SessionBroker/Operational. Original severity: Critical. Target: RDConnectionBroker. Alert-only rule; duplicates suppressed by event ID and logging computer. |
| Connection Request Management ID 770 | Microsoft-Windows-TerminalServices-SessionBroker/Operational | Windows event ID 770 in Microsoft-Windows-TerminalServices-SessionBroker/Operational; Channel = Microsoft-Windows-TerminalServices-SessionBroker/Operational. Original severity: Critical. Target: RDConnectionBroker. Alert-only rule; duplicates suppressed by event ID and logging computer. |
| Connection Request Management ID 771 | Microsoft-Windows-TerminalServices-SessionBroker/Operational | Windows event ID 771 in Microsoft-Windows-TerminalServices-SessionBroker/Operational; Channel = Microsoft-Windows-TerminalServices-SessionBroker/Operational. Original severity: Critical. Target: RDConnectionBroker. Alert-only rule; duplicates suppressed by event ID and logging computer. |
| Connection Request Management ID 802 | Microsoft-Windows-TerminalServices-SessionBroker/Operational | Windows event ID 802 in Microsoft-Windows-TerminalServices-SessionBroker/Operational; Channel = Microsoft-Windows-TerminalServices-SessionBroker/Operational. Original severity: Critical. Target: RDConnectionBroker. Alert-only rule; duplicates suppressed by event ID and logging computer. |
| Connection Request Management ID 1022 | Microsoft-Windows-TerminalServices-SessionBroker/Operational | Windows event ID 1022 in Microsoft-Windows-TerminalServices-SessionBroker/Operational; Channel = Microsoft-Windows-TerminalServices-SessionBroker/Operational. Original severity: Warning. Target: RDConnectionBroker. Alert-only rule; duplicates suppressed by event ID and logging computer. |
| Connection Request Management ID 804 | Microsoft-Windows-TerminalServices-SessionBroker/Operational | Windows event ID 804 in Microsoft-Windows-TerminalServices-SessionBroker/Operational; Channel = Microsoft-Windows-TerminalServices-SessionBroker/Operational. Original severity: Warning. Target: RDConnectionBroker. Alert-only rule; duplicates suppressed by event ID and logging computer. |
| Connection Request Management ID 896 | Microsoft-Windows-TerminalServices-SessionBroker/Operational | Windows event ID 896 in Microsoft-Windows-TerminalServices-SessionBroker/Operational; Channel = Microsoft-Windows-TerminalServices-SessionBroker/Operational. Original severity: Warning. Target: RDConnectionBroker. Alert-only rule; duplicates suppressed by event ID and logging computer. |
| Connection Request Management ID 899 | Microsoft-Windows-TerminalServices-SessionBroker/Operational | Windows event ID 899 in Microsoft-Windows-TerminalServices-SessionBroker/Operational; Channel = Microsoft-Windows-TerminalServices-SessionBroker/Operational. Original severity: Warning. Target: RDConnectionBroker. Alert-only rule; duplicates suppressed by event ID and logging computer. |
| Remote Desktop License Server Availability ID 4117 | System | Windows event ID 4117 in System; PublisherName = Microsoft-Windows-TerminalServices-Licensing. Original severity: Critical. Target: RDLicensing. Alert-only rule; duplicates suppressed by event ID and logging computer. |
| Remote Desktop License Server Availability ID 36 | System | Windows event ID 36 in System; PublisherName = Microsoft-Windows-TerminalServices-Licensing. Original severity: Critical. Target: RDLicensing. Alert-only rule; duplicates suppressed by event ID and logging computer. |
| Remote Desktop License Server Availability ID 4142 | System | Windows event ID 4142 in System; PublisherName = Microsoft-Windows-TerminalServices-Licensing. Original severity: Critical. Target: RDLicensing. Alert-only rule; duplicates suppressed by event ID and logging computer. |
| Remote Desktop License Server Availability ID 4115 | System | Windows event ID 4115 in System; PublisherName = Microsoft-Windows-TerminalServices-Licensing. Original severity: Critical. Target: RDLicensing. Alert-only rule; duplicates suppressed by event ID and logging computer. |
| Remote Desktop License Server Availability ID 4104 | System | Windows event ID 4104 in System; PublisherName = Microsoft-Windows-TerminalServices-Licensing. Original severity: Critical. Target: RDLicensing. Alert-only rule; duplicates suppressed by event ID and logging computer. |
| Remote Desktop License Server Availability ID 27 | System | Windows event ID 27 in System; PublisherName = Microsoft-Windows-TerminalServices-Licensing. Original severity: Critical. Target: RDLicensing. Alert-only rule; duplicates suppressed by event ID and logging computer. |
| Remote Desktop License Server Availability ID 28 | System | Windows event ID 28 in System; PublisherName = Microsoft-Windows-TerminalServices-Licensing. Original severity: Critical. Target: RDLicensing. Alert-only rule; duplicates suppressed by event ID and logging computer. |
| Remote Desktop License Server Availability ID 30 | System | Windows event ID 30 in System; PublisherName = Microsoft-Windows-TerminalServices-Licensing. Original severity: Critical. Target: RDLicensing. Alert-only rule; duplicates suppressed by event ID and logging computer. |
| Remote Desktop License Server Availability ID 4097 | System | Windows event ID 4097 in System; PublisherName = Microsoft-Windows-TerminalServices-Licensing. Original severity: Critical. Target: RDLicensing. Alert-only rule; duplicates suppressed by event ID and logging computer. |
| Remote Desktop License Server Availability ID 37 | System | Windows event ID 37 in System; PublisherName = Microsoft-Windows-TerminalServices-Licensing. Original severity: Critical. Target: RDLicensing. Alert-only rule; duplicates suppressed by event ID and logging computer. |
| Remote Desktop License Server Availability ID 3 | System | Windows event ID 3 in System; PublisherName = Microsoft-Windows-TerminalServices-Licensing. Original severity: Critical. Target: RDLicensing. Alert-only rule; duplicates suppressed by event ID and logging computer. |
| Remote Desktop License Server Availability ID 1 | System | Windows event ID 1 in System; PublisherName = Microsoft-Windows-TerminalServices-Licensing. Original severity: Warning. Target: RDLicensing. Alert-only rule; duplicates suppressed by event ID and logging computer. |

Timed health reset does not confirm that the underlying problem is resolved. Do not enable both matching rule and monitor unless duplicate alerts are intended.

## Upgrades and removal

For a compatible sealed upgrade, check dependencies and import the newer sealed MP directly over the installed version. Keep separate unsealed override MPs installed: there is no need to export or reimport them. Compatible releases preserve the MP and workflow IDs and sealing key. Verify effective overrides afterwards. Routine configuration backups are good practice, not an upgrade prerequisite. Bear in mind that removing an MP can remove discovered objects and interrupt monitoring history. If you're moving from an unsealed version to a sealed one, plan that as a separate migration rather than a routine upgrade.

See the [release checklist](RELEASE-CHECKLIST.md) for outstanding validation. No sealed binary or verified compatibility matrix has been published.

## A few things to bear in mind

This is an alternative to selected event monitoring workflows, not a replacement for the entire RDS MP. Disabled workflows do nothing until you enable them, and a timed reset doesn't mean the underlying fault has been fixed.

## Disclaimer

**No warranties.** This software and accompanying documentation are provided "as is" and "as available", without warranty, representation or condition of any kind, whether express, implied or statutory. To the fullest extent permitted by applicable law, all implied warranties and conditions, including merchantability, satisfactory quality, fitness for a particular purpose, non-infringement and accuracy, are excluded.

**Test before production.** Thoroughly test the software in a controlled lab, sandbox or staging environment before using it on live systems, real data or production workloads. Review the monitoring configuration, maintain appropriate backups and validate compatibility with your environment.

**Use at your own risk.** You assume responsibility for installing, running and relying on this software. To the fullest extent permitted by applicable law, the authors and contributors are not liable for loss, damage, downtime, data loss or corruption, security incidents, or indirect, incidental, special or consequential losses arising from its use or inability to use it.

**Statutory rights.** Nothing in this disclaimer excludes or limits any liability, warranty, remedy or right that cannot lawfully be excluded or limited under applicable law, including liability for death or personal injury caused by negligence, fraud or fraudulent misrepresentation, and mandatory consumer rights where applicable. Rights and remedies may vary by jurisdiction.

**Independent community software.** MicroMagic is independently developed community software, not an official Microsoft product or endorsed or supported by Microsoft. Community support is best-effort; there is no guaranteed response time or commitment to continued maintenance.
