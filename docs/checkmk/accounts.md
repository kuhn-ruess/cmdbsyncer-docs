# Checkmk Account Settings

These extra settings are available on Checkmk accounts in addition to the standard address, username, and password fields.

| Field                                | Description                                                                              |
| :----------------------------------- | :--------------------------------------------------------------------------------------- |
| `limit_by_accounts`                  | Comma-separated list of account names — only export hosts imported by those accounts. Prefix a name with `!` to exclude it instead (e.g. `!ldap` exports everything except hosts from the `ldap` account) |
| `limit_by_hostnames`                 | Comma-separated list of hostnames — only export these specific hosts                     |
| `limit_by_folders`                   | Only export hosts (and Setup rules) whose target folder is within the given folders — see [Limit Host Export to Folders](limit_host_export_folders.md) |
| `list_disabled_hosts`                | Print a list of disabled hosts at the end of the export run                              |
| `dont_delete_hosts_if_more_then`     | Do not delete any hosts if the total number of hosts to delete exceeds this number       |
| `dont_delete_hosts_in_folders`       | Never delete hosts in Checkmk that lie in these folders, comma-separated, subfolders included (e.g. `/manual`). <span class="since">Since 4.5.4</span> |
| `dont_activate_changes_if_more_then` | Do not activate changes if the number of pending changes exceeds this number             |
| `wait_for_activate_changes`          | Wait until Checkmk has finished the activation and report whether it succeeded — by default the Syncer only starts the activation and returns |
| `import_filter`                      | Hosts whose names start with any of the given strings (comma-separated) are not imported |
| `bakery_key_id` / `bakery_passphrase` | Signing key for `bake_and_sign_agents` — see [Bake and Sign Agents](bake_sign.md)       |

Generic account options like `request_timeout` or the SSL certificate fields
apply to Checkmk accounts too — see [Accounts](../basics/accounts.md).

## Safety Thresholds

The `dont_delete_hosts_if_more_then` and `dont_activate_changes_if_more_then` settings act as safety guards. They prevent bulk deletions or large change activations from happening automatically — for example if an import source is temporarily unavailable and returns an empty dataset.

Set these to a value that represents an unexpected number of changes for your environment.

When the limit stops a deletion you meant to happen, run the export once by
hand with `--force-delete`: it deletes the hosts regardless of
`dont_delete_hosts_if_more_then`. Hosts in `dont_delete_hosts_in_folders` and
hosts with the rule action Don't Delete still stay.
<span class="since">Since 4.5.4</span>

```bash
./cmdbsyncer checkmk export_hosts SITEACCOUNT --force-delete
```

## Waiting for Activate Changes

By default the Syncer only triggers the activation and finishes; Checkmk applies the changes on its own afterwards. That keeps a sync run short even when an activation takes minutes.

Set `wait_for_activate_changes` on the account if you want the Syncer to wait until Checkmk reports the activation as done. Only then can the run tell you that the activation itself failed — for example because the user is not allowed to activate foreign changes. Note that the run then takes as long as the activation does.

## Object Type Limiting

For large environments with many different object types in the Syncer database, you can limit which object types are considered during an export. This filtering happens directly at the database level and is faster than using standard filter rules.

Go to the Checkmk account, add a Plugin Setting, select the operation, and choose the object types to include.

See also: [Large Environments](big_environments.md)
