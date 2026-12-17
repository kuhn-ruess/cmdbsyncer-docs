# Service Discovery
<span class="since">Since 4.5.4</span>

The Syncer can run the service discovery in Checkmk on hosts it picks by
their attributes. A host is discovered until a discovery succeeded, then it
is left alone.

## Pick the hosts

Create a rule under _Modules → Checkmk → Service Discovery_. Its
conditions pick the hosts by their attributes, its outcome says what the
discovery may change:

| Option                   | Effect                                   |
| :----------------------- | :--------------------------------------- |
| Add new services         | Monitor services Checkmk found new       |
| Remove vanished services | Remove services Checkmk no longer finds  |
| Update host labels       | Take over the host labels Checkmk found  |

New rules have **Add new services** and **Update host labels** checked.
When several rules match a host, it gets the options of all of them.

## Run it

```bash
./cmdbsyncer checkmk discover_hosts SITEACCOUNT
```

The command takes the hosts the host export of this account would take,
with the Checkmk filter and rewrite rules, and of those the ones a Service
Discovery rule matches. It skips:

- hosts that are not in Checkmk yet: run it after `export_hosts`
- hosts whose last discovery succeeded, unless you add `--force`

Checkmk runs the discovery as a bulk discovery. Only one can run at a time
on a Checkmk site; hosts with different parameters are discovered one group
after the other. `--dry-run` only lists the hosts.

The discovery leaves pending changes in Checkmk. Activate them with
`./cmdbsyncer checkmk activate_changes SITEACCOUNT`, or add the job
**Checkmk: Activate Changes** after **Checkmk: Service Discovery** in the
same cron group.

## Result in the inventory

After the discovery the Syncer reads the result of every host from Checkmk
and writes it to the inventory of the host:

| Attribute                  | Value                                  |
| :------------------------- | :------------------------------------- |
| `cmk_discovery__status`    | `ok` or `failed`                       |
| `cmk_discovery__last_run`  | Time of the last discovery             |
| `cmk_discovery__monitored` | Monitored services after the discovery |
| `cmk_discovery__undecided` | Undecided services after the discovery |
| `cmk_discovery__vanished`  | Vanished services after the discovery  |

A discovery succeeded when Checkmk finished it without error and the host
monitors at least one service afterwards. Undecided or vanished services do
not count as failure, Checkmk may keep some on purpose. A host without
agent or SNMP access has no services and stays `failed`, so every run
discovers it again. To try each host only once, add the condition
`cmk_discovery__status` is not `failed` to the rule.

To discover a host again, run the command with `--force`, or remove the
attributes of the host:
`./cmdbsyncer sys delete_inventory cmk_discovery --hostname HOSTNAME`.
