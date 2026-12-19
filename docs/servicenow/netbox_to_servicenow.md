# Netbox → ServiceNow

<span class="since">Since 4.6</span>

A worked example: Netbox network devices are exported as CIs into
ServiceNow. Only devices with a network role are exported, the CI class
follows the Netbox role (`cmdb_ci_ip_switch`, `cmdb_ci_ip_router`,
`cmdb_ci_ip_firewall`), the Netbox status is mapped to `install_status` and
`operational_status`, and devices that came from ServiceNow (see
[Bidirectional Sync](bidirectional.md)) are not sent back. Adapt the rule set
to your own roles, statuses and fields.

The examples use a Netbox account named `netbox` and a ServiceNow account
named `snow-export`.

## Prerequisites

- ServiceNow prepared as in [ServiceNow Setup](servicenow_setup.md),
  optionally with the `NetBox` choice for `discovery_source`.
- Netbox devices imported: `./cmdbsyncer netbox import_devices netbox`
  (the Netbox account needs a v1 token, see [Netbox Setup](../netbox/index.md)).
- A ServiceNow account `snow-export` (see [Account](account.md)), e.g.:

  ```text
  auth_type                  basic  (or oauth_client_credentials)
  export_default_class       cmdb_ci_netgear
  export_identifier_fields   serial_number,correlation_id
  export_correlation_prefix  cmdbsyncer:
  ```

  `serial_number,correlation_id` keeps the CI of a renamed device and adopts
  existing CIs with the same serial, see
  [Choosing Identifier Fields](export.md#choosing-identifier-fields) and
  [Variations](#variations).
- On the Netbox account, `delete_host_if_not_found_on_import` (e.g.
  `source_account_name:netbox`, see
  [Global Options](../basics/accounts.md#global-options)), see
  [Renames](export.md#renames).

## Step 1: Flatten the Netbox Labels

With the default `NETBOX_IMPORT_NESTED = False`, the Netbox import stores
nested objects (`role`, `status`, `site`, `device_type`, `primary_ip4`, …)
as lists of `[key, value]` pairs, and `custom_fields` as a dict. Jinja's
`dict()` turns such a list back into a mapping: `{{ dict(role).slug }}`.

One rewrite rule creates plain attributes once.
**Modules → ServiceNow → Rewrite Attributes → Create**:

- Name: `flatten Netbox labels`
- Condition: `SOURCE_ACCOUNT` equal `netbox`
- One outcome per new attribute: *Old Attribute Name* = the new name (it does
  not exist yet, so it is created), operation for the name **Don't Use**,
  operation for the value **With Jinja Template**, *New Value* = the template.

| Attribute         | Template                                                              |
| :---------------- | :-------------------------------------------------------------------- |
| `nb_role`         | `{{ dict(role).slug if role else 'none' }}`                           |
| `nb_status`       | `{{ dict(status).value }}`                                            |
| `nb_site`         | `{{ dict(site).name }}`                                               |
| `nb_location`     | `{{ dict(location).name }}`                                           |
| `nb_manufacturer` | `{{ dict(device_type).manufacturer.name }}`                           |
| `nb_model`        | `{{ dict(device_type).model }}`                                       |
| `nb_platform`     | `{{ dict(platform).name }}`                                           |
| `nb_ip4`          | `{{ dict(primary_ip4).address.split('/')[0] }}`                       |
| `nb_origin`       | `{{ 'servicenow' if custom_fields.servicenow_sys_id else 'netbox' }}` |

`nb_origin` needs the Netbox custom field `servicenow_sys_id` of the
[reverse path](bidirectional.md#netbox-custom-fields); leave it out if you
only export. Rewrite attributes are only used by the ServiceNow export; they
change nothing on the host itself.

## Step 2: Export Rules

**Modules → ServiceNow → Export Rules.** Every rule has the condition
`SOURCE_ACCOUNT` equal `netbox` (match type *all*) plus the conditions below,
and the sort order of the first column.

| #         | Rule                        | Condition                                                             | Outcomes                                                                    |
| :-------- | :-------------------------- | :-------------------------------------------------------------------- | :-------------------------------------------------------------------------- |
| 10        | only network devices        | `nb_role` **not** in list `access-switch,core-switch,router,firewall` | `ignore_host`                                                               |
| 20        | not devices from ServiceNow | `nb_origin` equal `servicenow`                                        | `ignore_host`                                                               |
| 30        | class switch                | `nb_role` in list `access-switch,core-switch`                         | `snow_class` = `cmdb_ci_ip_switch`, `snow_field` = `device_type:switch`     |
| 40        | class router                | `nb_role` equal `router`                                              | `snow_class` = `cmdb_ci_ip_router`, `snow_field` = `device_type:router`     |
| 50        | class firewall              | `nb_role` equal `firewall`                                            | `snow_class` = `cmdb_ci_ip_firewall`, `snow_field` = `device_type:firewall` |
| 60        | core fields                 | *(none)*                                                              | see [Core Fields](#core-fields)                                             |
| 70 to 130 | status *X*                  | `nb_status` equal *X*                                                 | see [Status Mapping](#status-mapping)                                       |

Every network role maps to a class, so `export_default_class` is only a
fallback for roles you add later.

### Core Fields

Rule 60, one `snow_field` outcome per line:

```jinja
serial_number:{{ serial or '' }}
asset_tag:{{ asset_tag or '' }}
model_number:{{ nb_model }}
{% set m = {'Aruba (HPE)': 'Hewlett-Packard', 'Cisco': 'Cisco', 'Dell': 'Dell Inc.'}.get(nb_manufacturer) %}{% if m %}manufacturer:{{ m }}{% endif %}
ip_address:{{ nb_ip4 }}
short_description:{{ description or '' }}
firmware_version:{{ custom_fields.sw_version or '' }}
discovery_source:NetBox
comments:NetBox device {{ id }} | site {{ nb_site | default('') }}{% if nb_location is defined %} / {{ nb_location }}{% endif %} | role {{ nb_role }} | platform {{ nb_platform | default('') }} | {{ display_url }}
```

| ServiceNow field   | From Netbox                             | Notes                                                                                                           |
| :----------------- | :-------------------------------------- | :-------------------------------------------------------------------------------------------------------------- |
| `name`             | device name                             | set automatically                                                                                               |
| `correlation_id`   | *(none)*                                | set automatically: `cmdbsyncer:snow-export:<device name>`                                                       |
| `serial_number`    | `serial`                                | `or ''` keeps the text `None` out; first identifier field, finds the CI after a rename                          |
| `model_number`     | device type model                       | free text; `model_id` would be a reference to `cmdb_model`                                                      |
| `manufacturer`     | device type manufacturer                | mapped to existing `core_company` names, see below                                                              |
| `firmware_version` | custom field `sw_version`               | the netgear classes have no `os_version`                                                                        |
| `discovery_source` | *(none)*                                | needs the [`NetBox` choice](servicenow_setup.md#5-optional-discovery-source-netbox); else use `Other Automated` |
| `comments`         | id, site, location, role, platform, URL | the way back to the Netbox device                                                                               |
| `device_type`      | role                                    | set by the class rules                                                                                          |

Netbox custom fields are under `custom_fields`, e.g.
`{{ custom_fields.sw_version }}`. Any other custom field works the same way.
Since Netbox 4.7 a selection custom field comes as value and label, e.g.
`{'value': 'done', 'label': 'Done'}`: use `{{ custom_fields.ztp_state.value }}`
(before 4.7: `{{ custom_fields.ztp_state }}`).

!!! tip "Empty Netbox values"
    `serial_number:{{ serial or '' }}` sends an empty string when the device
    has no serial, which clears the field in ServiceNow: Netbox is the
    source. If ServiceNow should keep its value in that case, write
    `{% if serial %}serial_number:{{ serial }}{% endif %}` instead.

### Status Mapping

One rule per Netbox status, condition `nb_status` equal the status, two
`snow_field` outcomes with the integer values:

| Netbox status   | `install_status`  | `operational_status` | Outcomes                                   |
| :-------------- | :---------------- | :------------------- | :----------------------------------------- |
| active          | 1 Installed       | 1 Operational        | `install_status:1`, `operational_status:1` |
| offline         | 1 Installed       | 2 Non-Operational    | `install_status:1`, `operational_status:2` |
| planned         | 2 On Order        | 2 Non-Operational    | `install_status:2`, `operational_status:2` |
| staged          | 4 Pending Install | 5 Ready              | `install_status:4`, `operational_status:5` |
| failed          | 5 Pending Repair  | 2 Non-Operational    | `install_status:5`, `operational_status:2` |
| inventory       | 6 In Stock        | 5 Ready              | `install_status:6`, `operational_status:5` |
| decommissioning | 7 Retired         | 6 Retired            | `install_status:7`, `operational_status:6` |

Send the integer values: labels only work with the exact case, and a wrong
value is ignored **without an error**. The choice lists of your instance may
differ, check them with
`GET /api/now/table/sys_choice?sysparm_query=name=cmdb^ORname=cmdb_ci^elementINinstall_status,operational_status^language=en&sysparm_fields=element,value,label`.

The mapping is a proposal; `offline` could also be `3 In Maintenance`.
Mapping `decommissioning` to *Retired* is the only way the export retires a
CI.

## Reference Fields: Manufacturer and Location

ServiceNow resolves a name sent to a reference field to the matching record:
`manufacturer:Cisco` becomes the `sys_id` of the company *Cisco*. An
**unknown name is stored as plain text in the reference column**: the CI
shows an empty manufacturer, the API answers 201, and no company is created.
The export does no lookups of its own.

**Manufacturer.** The template maps the Netbox manufacturer names to
`core_company` names that exist in ServiceNow, and sets no manufacturer for
names not in the map. Extend the map, or create the missing companies first.

**Location is not sent.** Netbox sites and locations rarely exist with the
same names in `cmn_location`, and every unknown name would be a broken
reference. The example writes site and location into `comments` instead.
To fill `location`, map the sites to existing locations the same way:

```jinja
{% set l = {'DC1': 'Data Center 1', 'HQ': 'Headquarters'}.get(nb_site) %}{% if l %}location:{{ l }}{% endif %}
```

`company` cannot be set by the integration user, see
[Check the CI Classes](servicenow_setup.md#6-check-the-ci-classes-and-fields).

## Step 3: Check, Dry Run, Export

```bash
# rules and CI of one device
./cmdbsyncer service_now debug_host sw-core-01

# what would happen, nothing is written
./cmdbsyncer service_now export_hosts snow-export --dry-run

# export
./cmdbsyncer service_now export_hosts snow-export
```

The `comments` field of a created CI:

```text
NetBox device 6 | site HQ / Building B | role access-switch | platform ArubaOS-CX | https://netbox.example.com/dcim/devices/6/
```

Then schedule the Netbox import and the ServiceNow export as cron jobs, in
this order (see [Schedule](bidirectional.md#schedule)).

## Variations

- **Only own CIs.** Leave `export_identifier_fields` at its default
  `correlation_id`, and add a stable `snow_correlation_id`, e.g.
  `cmdbsyncer:snow-export:nb-{{ id }}`, to rule 60 before the first export
  (see [Renames](export.md#renames)).
- **More classes.** Servers or VMs need their own classes
  (`cmdb_ci_linux_server`, `cmdb_ci_vmware_instance`, …), conditions and
  fields (`os`, `os_version`, `cpu_count`, `ram`, …) and a decision about
  which tool owns those CIs.
