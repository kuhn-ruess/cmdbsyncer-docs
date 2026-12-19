# Troubleshooting

<span class="since">Since 4.6</span>

Messages of the ServiceNow module, their causes and fixes. How the export
reports a failing host, the summary line and the exit code are described in
[Output and Errors](export.md#output-and-errors). `--debug` shows the full
traceback and stops at the first failing host.

## Login and Permissions

### `401 from …: invalid login for ServiceNow`

The full message ends with `Answer:` and the start of ServiceNow's answer,
which tells the cases apart:

- Wrong user name or password, a locked or inactive user, or *Password needs
  reset* set on the user.
- Basic auth with a user without *Web service access only* on an instance
  that enforces the
  [Basic Auth Restriction](servicenow_setup.md#basic-auth-restriction).
  Set the flag on the user or switch the account to OAuth.
- A gateway in front of the instance that answers 401 while throttling; the
  message then also lists rate limit headers.

### `no OAuth token for client …`

The token request was refused. ServiceNow answers `access_denied` for
**every** reason, so check in this order:

1. The system property
   `glide.oauth.inbound.client.credential.grant_type.enabled` exists and is
   `true` ([Setup 4.1](servicenow_setup.md#41-enable-the-client-credentials-grant)).
1. Client id in `oauth_client_id`, client secret in the **password** field of
   the account.
1. The OAuth application is active, has *Default Grant type* *Client
   Credentials* and an **OAuth Application User**
   ([Setup 4.2](servicenow_setup.md#42-create-the-oauth-application)).
1. `oauth_token_path` is right (default `/oauth_token.do`).

The token is fetched even in a dry run, so a dry run tests the OAuth setup.

### `auth_type oauth_client_credentials needs oauth_client_id and the client secret in the password of the account`

One of the two fields is empty. `Unknown auth_type '…', use basic or
oauth_client_credentials` means a typo in `auth_type`.

### `403 … User Not Authorized (User is unauthorized to access table: …)`

The user has no read role for the table. Assign `sn_cmdb_editor` (export) or
`cmdb_read` (import), see [Roles](servicenow_setup.md#2-assign-roles).

### `403 … Operation Failed (ACL Exception Insert Failed due to security constraints)`

The user can read but not create CIs, typically with only `cmdb_read` or
`sn_cmdb_user`. Assign `sn_cmdb_editor`. If the user has it already, see
[Upgraded Instances](servicenow_setup.md#upgraded-instances-cmdb-roles). The
same message with *Update* means the update ACL of the class refuses the
write.

### `403 … User Not Authorized (Access to unscoped api is not allowed)`

OAuth only: the application is *Securely scoped* or *Useraccount scoped*
without an auth scope, see
[Setup 4.3](servicenow_setup.md#43-scope-restriction).

### 403 on every call, although the roles are right

The `REST_Endpoint` ACL *Table API* is active and requires
`snc_platform_rest_api_access`, or a REST API Access Policy restricts the
authentication method, see
[Setup 3](servicenow_setup.md#3-optional-rest-api-access-role).

## Address and Network

### `… the answer is no JSON, so nothing answers the Table API under this path`

The request reached something that is not the Table API: a wrong address,
the API path doubled (address already ends in `/api/now`), a login page of a
proxy, or a gateway with its own context path
([Behind an API Gateway](import.md#behind-an-api-gateway)).

### `Could not reach ServiceNow: …`

DNS, proxy, firewall or TLS. For a private CA, fill `ca_cert_chain` or
`ca_root_cert` instead of switching `verify_cert` off.

### `429 from …: ServiceNow is rate limiting this account`

A REST rate limit rule matched, after three retries (see
[Retries](export.md#retries-and-rate-limits)). Wait for the reset, lower
`sysparm_limit`, or raise the limit of the rule (**System Web Services →
REST → Rate Limit Rules**).

## Export

### `No CI class: set export_default_class or a snow_class rule`

No `snow_class` rule matched the host and the account has no
`export_default_class`.

### `More than one … has …, nothing written.`

An identifier field matched several CIs of the class. Merge or delete the
duplicates in ServiceNow, or use an identifier that is unique, such as the
default `correlation_id`.

### `CI … is of class …, the rules ask for ….`

The message comes in two forms. `CI <sys_id> is of class <class>` means the
host was exported before with another class (the `sys_id` is stored on the
host). `CI <sys_id> with <field>=<value> is of class <class>` means no CI of
the wanted class has this identifier value, but a CI of another class has.
The Table API cannot change the class of a CI: fix the `snow_class` rule, or
reclassify the CI in ServiceNow (**Configuration → CI Class Manager** or the
`sys_class_name` field as admin) and run the export again.

### `CI … was already written for … in this run, nothing written.`

Two hosts found the same CI in one run: an old host left over after a
[rename](export.md#renames), or two devices with the same serial number.
Set `delete_host_if_not_found_on_import` on the import account or archive
the old host; fix duplicate serials at the source.

### A CI was created twice

- The CI existed without the `correlation_id` the export looks for, and no
  other identifier field found it, see
  [Choosing Identifier Fields](export.md#choosing-identifier-fields).
- The host was renamed, see below.
- Two Syncer accounts export the same host: the default correlation id
  contains the account name.
- A CI that came from ServiceNow was taken over by another import and
  exported as a Netbox host, see [Loop Prevention](bidirectional.md#loop-prevention).

### A renamed device gets a second CI

A renamed device is a new host whose correlation id no longer matches, and
the serial number did not find the CI. Causes and fixes are in
[Renames](export.md#renames). Retire or delete the second CI by hand.

### Broken reference fields

The CI shows an empty *Manufacturer* or *Location*, but the API returned
201 or 200: no record with that name exists, or the name is ambiguous. Read
the CIs with `sysparm_display_value=all`; a broken reference has a `value`
but an empty `display_value`. Map the names as in
[Netbox → ServiceNow](netbox_to_servicenow.md#reference-fields-manufacturer-and-location),
or create the missing records first.

### A field is not written, no error

ServiceNow ignores a value without an error when:

- a choice field gets a value not in its choice list, or a label with the
  wrong case (`installed` instead of `Installed`). Send the integer values.
- the user may not write the field: `company` needs admin by default.
- the field does not exist on the class (e.g. `os_version` on
  `cmdb_ci_ip_switch`; use `firmware_version`).

`debug_host` shows what the rules produce; compare it with the CI.

### Every run updates the same fields

The value the rule produces differs from both the stored value and the
display value, e.g. a reference name that does not resolve, or a value
ServiceNow normalises (trailing spaces, date formats). Check the field in the
`--dry-run` output and send exactly what ServiceNow stores.

### A host is not exported

- `ignore_host` matched or no rule produced outcomes: check with
  `./cmdbsyncer service_now debug_host <host>`.
- The host comes from a ServiceNow account (`--debug` shows
  `Skip <host>: imported from ServiceNow`).
- The object filter of the account for *ServiceNow: Export hosts* excludes it.

## Import

### The import leaves CIs out

`left out N created by this Syncer` counts CIs whose `correlation_id` starts
with `<export_correlation_prefix><account>:` of a ServiceNow account of this
Syncer, see [Import](import.md#cis-the-syncer-exported-itself). To import
them anyway, set `import_exclude_own_records` to `False`.

### `Managed by different master` or `Host … not saved: owned by master …`

Another account with *Is Master* owns the host. That is intended in a
[round trip](bidirectional.md); otherwise check which account should own it.

### Netbox devices set to *decommissioning* after a Netbox export

The cleanup of the Netbox export decommissions the devices of its account
that it did not export, see the
[prerequisites](bidirectional.md#prerequisites).
