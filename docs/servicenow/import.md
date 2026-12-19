# Import from ServiceNow

The import reads Configuration Items with the ServiceNow
[Table API](https://docs.servicenow.com/bundle/latest-application-development/page/integrate/inbound-rest/concept/c_TableAPI.html)
and turns every record into a host of the Syncer. A typical source is the
`cmdb_ci_server` table, but any table works: `cmdb_ci_linux_server`,
`cmdb_ci_win_server`, `cmdb_ci_ip_switch`, `cmdb_ci` or a custom table.

## How to Set it Up

1. In ServiceNow, create an integration user that can read the CMDB tables
   (`cmdb_read` is enough for an import only account), see
   [ServiceNow Setup](servicenow_setup.md).
1. Create an [Account](../basics/accounts.md) of type **ServiceNow** with at
   least the address, the credentials and `tables` (see [Account](account.md)).
1. Check the account with [Query Table](#query-a-table) before the first
   import.
1. Import with a [Cron Job](../basics/cron.md) (*ServiceNow: Import hosts*)
   or from the command line:

    ```bash
    ./cmdbsyncer service_now import_hosts ACCOUNTNAME
    ```

    `--debug` shows every request and stops at the first error.

The plugin pages through each table with `sysparm_offset` and
`sysparm_limit`, so tables of any size are imported completely. With an empty
`sysparm_limit` neither parameter is sent and each table is read in one
request. Every record becomes a host whose labels are the record's fields;
reference fields are folded down to their display value (with the default
`sysparm_display_value=true`).

To a field list in `sysparm_fields`, the import adds only the fields it needs
to name the host and `correlation_id` for the own-record check, and drops
them from the labels again. It does not add `sys_id`: keep `sys_id` in the
list if the [reverse path to Netbox](bidirectional.md) is used.

A record whose `hostname_field` is empty is skipped and counted in the log
entry of the run (`skipped_without_hostname`).

## CIs the Syncer Exported Itself

<span class="since">Since 4.6</span>

When the same Syncer also [exports](export.md) to ServiceNow, the import
would read the CIs of its own export again and create a second host for
each. The import therefore leaves out every record whose `correlation_id`
starts with `<export_correlation_prefix><account>:` of one of the ServiceNow
accounts of this Syncer (default prefix `cmdbsyncer:`, e.g.
`cmdbsyncer:snow-export:`). A CI someone else marks with the prefix alone,
e.g. `cmdbsyncer:netbox:42`, is imported.

- The check is on by default: `import_exclude_own_records = True`. Set it to
  `False` to import every record.
- The import prints how many records it left out, e.g.
  `Imported 1 objects from cmdb_ci_ip_switch, left out 17 created by this Syncer`,
  and the log entry of the run carries `skipped_own_records`.
- **Query Table** shows such a record without a hostname, as the import
  would not create it.
- Use the **same `export_correlation_prefix` on all ServiceNow accounts**. The
  import account combines its own prefix with the names of all ServiceNow
  accounts, not with the prefix of the export account.
- Renaming or deleting an exporting account makes its CIs foreign: the
  import reads them again, and the export no longer finds them by
  `correlation_id`.
- A foreign CI the export adopted and gave the account's `correlation_id`
  counts as an own record from then on, see
  [Choosing Identifier Fields](export.md#choosing-identifier-fields).

## Master Account and Ownership

A host belongs to the account that imported it last: if a second import
delivers a host with the same name, it takes the host over. Only an account
with **Is Master** (see [Accounts](../basics/accounts.md)) owns its hosts
exclusively: an import of another, non master account leaves them alone and
prints `Host <host> not saved: owned by master <account>`.

Import CIs that exist **only in ServiceNow** (created by hand, by Discovery,
by another tool) with an account that has **Is Master** set and the role
**Main source**. Hosts of a ServiceNow account are
[never exported back to ServiceNow](export.md#hosts-from-servicenow-are-never-exported),
and that guard only works while the ServiceNow account owns the host. The
full setup is in [Bidirectional Sync](bidirectional.md#loop-prevention).

## Behind an API Gateway

An API gateway in front of the instance publishes the same tables under its
own context path, for example
`https://gateway.example.com/servicenow/table/cmdb_ci_unix_server` instead of
`https://instance.service-now.com/api/now/table/cmdb_ci_unix_server`.

Put the part in front of `/table/<name>` into `api_path`: `/servicenow` for
the example above, or an empty value if the gateway offers the tables
straight behind the address. Without the field, `/api/now` is used. A key or
tenant header the gateway wants goes into `custom_headers`.

## Network Adapters and Databases of a Server

Tables like `cmdb_ci_network_adapter` or `cmdb_ci_db_instance` do not hold
servers, their records belong *to* a server. Put them into
`inventorize_tables` instead of `tables`, each with the way its records find
their host:

```text
inventorize_key            = snow
inventorize_tables         = cmdb_ci_network_adapter:cmdb_ci, cmdb_ci_cluster:rel
inventorize_relation_types = Contains::Contained by
```

Then run:

```bash
./cmdbsyncer service_now inventorize_data ACCOUNTNAME
```

### The Two Matchers

- `table:<field>`: the named field of the record holds the name of the host,
  like the `cmdb_ci` reference of `cmdb_ci_network_adapter`. **Query Table**
  shows which field holds the server name; with `sysparm_display_value=true`
  it contains the name, not the sys_id.
- `table:rel`: the host is looked up in the relationship table `cmdb_rel_ci`,
  for CI classes that carry no reference of their own (a cluster, an
  application or a database is linked to its server there). Both directions
  are searched, so the host may be `parent` or `child`.

Narrow `cmdb_rel_ci` with `inventorize_relation_types`: several types are
separated by commas, an empty value reads them all. The types are the ones
ServiceNow shows on the relationship, e.g. `Contains::Contained by`,
`Runs on::Runs`, `Owns::Owned by`. The table is read once per run, however
many tables use `rel`.

### Finding the Host

A relation or reference names the CI (`ldom-s02`), while the import may have
created the host as `ldom-s02.example.com`. `inventorize_host_label` (default
`name`) names the host label that holds the ServiceNow name. A CI no host
carries falls back to `inventorize_rewrite_parent`, e.g.
`{{HOSTNAME}}.example.com`, and is otherwise reported as an unknown host.
Hosts are never created here; records that find no host are counted in the
job log and skipped. A record related to several servers lands on each.

### Inventory Attributes

The table name is appended to `inventorize_key`, so `snow` becomes
`snow_cmdb_ci_cluster` and `snow_cmdb_ci_network_adapter`. Each table only
ever replaces its own attributes. Every record becomes a numbered group, so
a server with several network cards keeps all of them:

```text
snow_cmdb_ci_network_adapter__0_name        eth0
snow_cmdb_ci_network_adapter__0_ip_address  192.0.2.11
snow_cmdb_ci_network_adapter__1_name        eth1
snow_cmdb_ci_network_adapter__1_ip_address  192.0.2.12
```

## Query a Table

**Modules → ServiceNow → Query Table** reads a table the way the import
reads it and writes nothing. Pick the account and its settings (tables, API
path, query, field list, display values and hostname field) are filled in;
they can be changed for one query without touching the account.

- Several tables, comma separated, are read one after the other and shown
  together, each record marked with its table. *Max. results* applies per
  table.
- The result shows the request that was sent and, for every record, all its
  fields plus the name it would be imported under, or that it would be
  skipped because the hostname field is empty. A wrong login, path or
  hostname field shows up right away.
- **All fields** next to the field list asks for every field and keeps the
  list for the next query.
- **Relations** in the header of a record shows the relations of that CI in
  a panel on the right, as in [Compare with the Syncer](#compare-with-the-syncer).
  The `sys_id` of every record is read even when the field list leaves it
  out; it is then not shown among the fields.

### Edit Query and Fields as a List

**Edit as list** under the query shows one condition per line, and the
values of an `IN` list each on an indented line:

```text
sys_class_nameINcmdb_ci_linux_server
    cmdb_ci_win_server
    cmdb_ci_esx_server
operational_status=1
```

A line starts a condition (`^` in the query), an indented line adds a value
to the list above it (`,`). `OR` or `NQ` at the start of a line keep their
meaning. **Edit as list** under the fields shows one field per line. Every
change goes straight into the form.

### Save into the Account

**Save into account** writes table, API path, hostname field, query and
fields into the account; with **All fields** the account gets no field list.
A single table replaces the account's table if it has one, and is added if
it reads several. Several tables in the form become the account's list.
Saving needs the right to edit accounts.

### Compare with the Syncer

**Compare with Syncer** reads every record of the tables with the query of
the form and compares the names with the hosts an export of the Syncer would
send (no objects, no archived hosts). Upper and lower case do not count.
**Max. results** does not apply.

- The arrow next to the button lists the accounts hosts come from; hosts of
  ticked accounts are left out, e.g. the ones a CSV import created. **Save
  into account** keeps that choice in `compare_exclude_accounts`. The button
  next to the account reloads the account settings without reloading the
  page.
- The result counts the records read, the records without hostname, the
  names found in both, the Syncer hosts missing in ServiceNow and the
  ServiceNow names without Syncer host. A click on a count opens its names in
  a new window, with a filter field and the class (`sys_class_name`) of every
  ServiceNow name; a Syncer host links to its debug page.

| Note                       | Meaning                                                                                                                                         |
| :------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------- |
| Other domain in ServiceNow | ServiceNow has the Syncer host under another domain, e.g. `srv01.example.org` for `srv01.example.com`                                           |
| Other domain in the Syncer | The Syncer has the ServiceNow name under another domain                                                                                         |
| Outside the query          | ServiceNow has the host, but the query of the form leaves it out. The note shows the values of the fields the query tests, e.g. `monitor=false` |

On the page of the Syncer hosts missing in ServiceNow, **Look up outside the
query** (shown when the form has a query) looks the hosts without a note up
once more without the query, by the start of the hostname field, 40 hosts
per request, and fills in *Outside the query*.

A click on a name opens a panel on the right with every field of its
ServiceNow records; Esc closes it. The filter for fields and values stays set
from one name to the next. In *Found in both* every attribute of the Syncer
host stands next to the ServiceNow fields that match it, whatever they are
called:

| Mark    | Meaning                                                                  |
| :------ | :----------------------------------------------------------------------- |
| same    | The value is the same, upper and lower case aside                        |
| similar | One value holds the other, e.g. `DL380 Gen10` and `ProLiant DL380 Gen10` |
| differs | The field has the name of the attribute, the value is another            |

Values shorter than three characters and values like `true`, `false` or
`none` are only matched by name. Shown are the matched attributes and the
ServiceNow fields of the class, the hostname field, the query and the field
list of the form; **All fields** adds the others.

Below the fields the panel lists the relations of the record from
`cmdb_rel_ci`: type, whether the other CI is parent or child, and its name,
class and `sys_id`. A type not in `inventorize_relation_types` is marked
*not inventorized*. A click on the other CI opens its fields and relations.
If the user may not read `cmdb_rel_ci`, the panel shows the error instead.

**ServiceNow names by class**, below the counts, lists every class with its
name and id (e.g. *Linux Server* and `cmdb_ci_linux_server`), how many names
it has and how many of them have a Syncer host. A click on a class opens its
names, the ones with a Syncer host first. A class marked *partly in the
Syncer* is imported in part, so a filter of the query or a hostname rule may
drop records that should come in.

To compare several CI classes, enter their tables comma separated, or query
the base table with a class filter, e.g. table `cmdb_ci` with
`sys_class_nameINcmdb_ci_linux_server,cmdb_ci_win_server`. Without a
`rewrite_hostname` only the hostname field, the class and the `sys_id` are
read, so a large table is compared quickly. With a rewrite the fields of the
form are read, plus the class and the `sys_id`.

The page needs the `servicenow` role (or a global admin).
