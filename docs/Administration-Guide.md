# Remote Desktop Services Monitoring — administration guide

**MicroMagic | Source version 1.0.0.0 | Pre-release**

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

Keep MP and workflow IDs and the sealing key stable across compatible releases. Back up overrides, confirm dependencies, and validate clean import and in-place upgrade. Removing the MP can remove discovered objects and interrupt monitoring history. Plan a separate migration when moving from unsealed to sealed.

See the [release checklist](RELEASE-CHECKLIST.md) for outstanding validation. No sealed binary or verified compatibility matrix has been published.
