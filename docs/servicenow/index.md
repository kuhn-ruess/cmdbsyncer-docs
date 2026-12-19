# ServiceNow

The ServiceNow plugin connects the Syncer with the ServiceNow CMDB through the
[Table API](https://docs.servicenow.com/bundle/latest-application-development/page/integrate/inbound-rest/concept/c_TableAPI.html)
(`/api/now/table/<class>`). It works in both directions:

| Direction           | What happens                                                                                                                                                     | Command                                                    |
| :------------------ | :--------------------------------------------------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------- |
| ServiceNow → Syncer | Configuration Items of one or more CI classes become hosts; child tables (network adapters, clusters, …) are attached to them as inventory                       | `service_now import_hosts`, `service_now inventorize_data` |
| Syncer → ServiceNow | <span class="since">Since 4.6</span> Hosts become CIs. Export Rules decide the CI class and the fields; existing CIs are found and updated, missing ones created | `service_now export_hosts`                                 |

Combined with the [Netbox plugin](../netbox/index.md), Netbox stays the
source of the network devices, ServiceNow gets them as CIs, and CIs that
exist only in ServiceNow can be written back to Netbox.

## Data Flow

```mermaid
flowchart LR
    NB[(Netbox)] -- "netbox import_devices" --> S[CMDBsyncer hosts]
    S -- "service_now export_hosts<br/>(Export Rules)" --> SN[(ServiceNow CMDB)]
    SN -- "service_now import_hosts<br/>(own CIs left out)" --> S
    S -- "netbox export_devices<br/>(only hosts from ServiceNow)" --> NB
```

1. **Netbox → Syncer.** The Netbox import creates one host per device.
1. **Syncer → ServiceNow.** The export applies the
   [Export Rules](export.md#export-rules), finds the CI of each host and
   creates or updates it.
1. **ServiceNow → Syncer.** The import reads the CI classes of the account
   and leaves out the CIs the export created.
1. **Syncer → Netbox.** Netbox device rules export only the hosts that came
   from ServiceNow.

Every step is a command of its own and can run as a
[Cron Job](../basics/cron.md). The order is in
[Bidirectional Sync](bidirectional.md#schedule).

## Pages

| Page                                           | Content                                                                                          |
| :--------------------------------------------- | :----------------------------------------------------------------------------------------------- |
| [ServiceNow Setup](servicenow_setup.md)        | What a ServiceNow admin configures: integration user, roles, OAuth client credentials            |
| [Account](account.md)                          | All account fields                                                                               |
| [Import](import.md)                            | Import CIs as hosts, own-record exclusion, master account, child tables, Query Table and Compare |
| [Export](export.md)                            | Export Rules, how CIs are matched, renames, dry run, exit code, limitations                      |
| [Netbox → ServiceNow](netbox_to_servicenow.md) | A rule set for network devices from Netbox                                                       |
| [Bidirectional Sync](bidirectional.md)         | ServiceNow → Syncer → Netbox, loop prevention, schedule                                          |
| [Troubleshooting](troubleshooting.md)          | Error messages and silent ServiceNow behaviour, with their causes                                |
