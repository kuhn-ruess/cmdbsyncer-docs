# ServiceNow Setup

<span class="since">Since 4.6</span>

What a ServiceNow administrator prepares before the Syncer can import and
export CIs. It applies to the releases *Brazil* and *Australia*. Menu paths
are the navigator paths of the Next Experience UI (**All** menu).
`https://<instance>.service-now.com` stands for the base URL of your instance.

## Checklist

| #   | Step                                                                                      | Needed for                                                                                   |
| :-- | :---------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------- |
| 1   | [Integration user](#1-create-the-integration-user) with *Web service access only*         | always (required for basic auth under the [Basic Auth Restriction](#basic-auth-restriction)) |
| 2   | [Roles](#2-assign-roles) `sn_cmdb_editor` and `inventory_user` (import only: `cmdb_read`) | always                                                                                       |
| 3   | [Role `snc_platform_rest_api_access`](#3-optional-rest-api-access-role)                   | instances with an active *Table API* REST ACL                                                |
| 4   | [System property for client credentials](#41-enable-the-client-credentials-grant)         | OAuth only                                                                                   |
| 5   | [OAuth application](#42-create-the-oauth-application) with *OAuth Application User*       | OAuth only                                                                                   |
| 6   | [Choice `NetBox`](#5-optional-discovery-source-netbox) for `discovery_source`             | optional                                                                                     |
| 7   | [Check the CI classes](#6-check-the-ci-classes-and-fields) the rules write to             | export                                                                                       |
| 8   | [Verify](#7-verify-the-setup)                                                             | always                                                                                       |

## 1. Create the Integration User

**All → User Administration → Users → New**:

| Field                     | Value                                                                                                                                        |
| :------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------- |
| User ID                   | e.g. `svc_cmdbsyncer`                                                                                                                        |
| First name / Last name    | e.g. `cmdbsyncer` / `Integration`                                                                                                            |
| Web service access only   | ✓. The user cannot log in to the UI. Required for basic auth on instances with an enforced [Basic Auth Restriction](#basic-auth-restriction) |
| Internal Integration User | ✓ (where available)                                                                                                                          |
| Identity type             | `Machine` (where available)                                                                                                                  |
| Active                    | ✓                                                                                                                                            |

Save, then set a long random password with the **Set Password** UI action.
With OAuth the password is not used, but the user is still needed: the
token acts as this user.

## 2. Assign Roles

Open the user, related list **Roles → Edit…**, add the roles and save.

| Use                 | Roles                                 | Why                                                                                                                                                                                                                                                              |
| :------------------ | :------------------------------------ | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Export (and import) | `sn_cmdb_editor` and `inventory_user` | `sn_cmdb_editor` creates, reads and updates CIs in all CMDB classes and reads `cmdb_rel_ci`. `inventory_user` adds read access to `core_company` (manufacturers). `sn_cmdb_editor` alone is enough to write CIs; ServiceNow still resolves `manufacturer: Cisco` |
| Import only         | `cmdb_read` (or `sn_cmdb_user`)       | Read access to the CI tables and `cmdb_rel_ci`, no write access                                                                                                                                                                                                  |

Without a read role every Table API call fails with 403 *User Not
Authorized*; with a read role only, creating a CI fails with 403 *ACL
Exception Insert Failed* (see [Troubleshooting](troubleshooting.md#login-and-permissions)).
`itil` and `asset` work as well, but grant far more than a CMDB integration
needs. Some of these roles may be subscription roles, check licensing.

!!! warning "Every CI write role can also delete"
    There is no out of the box role that allows creating and updating CIs
    but not deleting them: `sn_cmdb_editor`, `itil` and `asset` all can
    delete CIs. The Syncer never sends a DELETE, but treat the credentials
    accordingly, or create a custom role with write ACLs and without delete
    ACLs.

### Upgraded Instances: CMDB Roles

Since *Australia*, `sn_cmdb_editor` has create,
update and delete access to the CMDB tables. Instances upgraded **directly
from Xanadu or Yokohama** only get it after the on demand scheduled job
**Remove CMDB Roles from ITIL roles and Add CUD access to
sn_cmdb_admin/sn_cmdb_editor roles** has run (**All → System Definition →
Scheduled Jobs**, needs `admin`, changes role assignments instance wide).
Until then a user with `sn_cmdb_editor` gets *ACL Exception Insert Failed*.

## 3. Optional: REST API Access Role

ServiceNow ships a `REST_Endpoint` ACL named **Table API** that requires the
role `snc_platform_rest_api_access`. It is **inactive** by default; hardened
instances often activate it, and then every Table API call of a user without
the role fails with 403. The role grants no data access by itself, so
assigning it does no harm.

To check: **All → System Security → Access Control (ACL)**, type
`REST_Endpoint`, name `Table API`. Also check **All → System Web Services →
API Access Policies → REST API Access Policies**: an active policy for the
Table API may restrict the allowed authentication methods.

## 4. Optional: OAuth 2.0 Client Credentials

With `auth_type = oauth_client_credentials` the Syncer gets a bearer token
from `/oauth_token.do` with the client credentials grant. No user password is
stored in the Syncer, only the client id and the client secret (the account
fields are in [Account](account.md#authentication)).

### 4.1 Enable the Client Credentials Grant

The grant is switched off by a system property that **does not exist by
default**. Type `sys_properties.list` in the navigator → **New**:

| Field | Value                                                      |
| :---- | :--------------------------------------------------------- |
| Name  | `glide.oauth.inbound.client.credential.grant_type.enabled` |
| Type  | `true \| false`                                            |
| Value | `true`                                                     |

Without it, the token endpoint answers
`401 {"error":"server_error","error_description":"access_denied"}`, the same
answer as for a wrong client secret.

### 4.2 Create the OAuth Application

**All → System OAuth → Application Registry → New**. On current releases
choose **New Inbound Integration Experience** and then the OAuth client
credentials grant; the classic **Create an OAuth API endpoint for external
clients** creates the same kind of record.

| Field                      | Value                                                                 |
| :------------------------- | :-------------------------------------------------------------------- |
| Name                       | e.g. `cmdbsyncer`                                                     |
| Client ID                  | generated, goes into the account field `oauth_client_id`              |
| Client Secret              | generated or entered, goes into the **password** field of the account |
| Default Grant type         | `Client Credentials` (the default would be `Password`)                |
| **OAuth Application User** | the integration user, e.g. `svc_cmdbsyncer` (required)                |
| Access Token Lifespan      | `1800` seconds (default)                                              |
| Scope Restriction          | `Broadly scoped` (default), see [4.3](#43-scope-restriction)          |
| Active                     | ✓                                                                     |

The token acts as the OAuth Application User, with exactly that user's
roles. No refresh token is issued; the Syncer fetches one token per run and
a new one once when ServiceNow answers 401, so runs longer than the lifespan
keep working.

### 4.3 Scope Restriction

| Scope Restriction                     | Auth scope mapped | Table API                                   |
| :------------------------------------ | :---------------- | :------------------------------------------ |
| Broadly scoped (default)              | *(none)*          | 200                                         |
| Securely scoped or Useraccount scoped | none              | 403 *Access to unscoped api is not allowed* |
| Securely scoped or Useraccount scoped | `useraccount`     | 200                                         |

To use *Securely scoped*, add the auth scope **`useraccount`** in the related
list **Auth Scopes** of the application. The Syncer sends no `scope`
parameter.

## 5. Optional: Discovery Source NetBox

`discovery_source` is a choice field: values not in its choice list are
dropped without an error. Out of the box, `Other Automated` or `ServiceNow`
work. To mark CIs as coming from Netbox, add a choice: right click the
**Discovery source** label of any CI form → **Show Choice List → New** (or
**All → System Definition → Choice Lists**), table `cmdb_ci`, element
`discovery_source`, label and value `NetBox`, language `en`.

## 6. Check the CI Classes and Fields

Every CI class is a table (**All → System Definition → Tables**). Fields are
inherited, so also look at the parent classes. The network classes
`cmdb_ci_ip_switch`, `cmdb_ci_ip_router` and `cmdb_ci_ip_firewall` extend
`cmdb_ci_netgear` → `cmdb_ci_hardware` → `cmdb_ci`. Fields worth knowing:

| Field                                                | Type                         | Notes                                                                                                              |
| :--------------------------------------------------- | :--------------------------- | :----------------------------------------------------------------------------------------------------------------- |
| `name`, `serial_number`, `asset_tag`, `model_number` | string                       | Neither `name` nor `serial_number` is unique: the Table API accepts duplicates                                     |
| `correlation_id`                                     | string (512)                 | Key of the export, see [Export](export.md#how-the-export-finds-an-existing-ci)                                     |
| `manufacturer`                                       | reference → `core_company`   | Resolved by name                                                                                                   |
| `model_id`                                           | reference → `cmdb_model`     | Resolved by display name, e.g. `Cisco Catalyst 6500`                                                               |
| `location`                                           | reference → `cmn_location`   | Resolved by name                                                                                                   |
| `ip_address`                                         | IP                           | Plain address without prefix length                                                                                |
| `install_status`, `operational_status`               | integer choice               | Values see [status mapping](netbox_to_servicenow.md#status-mapping)                                                |
| `device_type`                                        | choice on `cmdb_ci_netgear`  | `switch`, `router`, `firewall`, `layer_3_switch`, …                                                                |
| `firmware_version`                                   | string (40)                  | on `cmdb_ci_netgear`. The netgear classes have **no `os` or `os_version`**; these exist on `cmdb_ci_computer` only |
| `discovery_source`                                   | choice                       | see [above](#5-optional-discovery-source-netbox)                                                                   |
| `assignment_group`                                   | reference → `sys_user_group` | labelled **Change group** in the form                                                                              |
| `company`                                            | reference → `core_company`   | write ACL `cmdb.company` allows **admin only** by default: dropped without an error for the integration user       |

## 7. Verify the Setup

Read a CI table as the integration user (expect 200):

```bash
curl -s -o /dev/null -w '%{http_code}\n' -u "svc_cmdbsyncer:$SN_PASSWORD" \
  "https://<instance>.service-now.com/api/now/table/cmdb_ci_ip_switch?sysparm_limit=1"
```

In the Syncer, **Modules → ServiceNow → Query Table** with the new account
checks login (OAuth included), path and read roles. For the export, a
[dry run](export.md#dry-run) reads ServiceNow with the account and writes
nothing.

## Basic Auth Restriction

Newer releases can restrict HTTP basic auth for inbound REST calls (**All →
System Security → Basic Auth Restriction**; *Brazil* also marks basic auth
for future deprecation). With enforcement on, basic auth only works for
users that

- have *Web service access only* set, or
- have the role `snc_basic_auth_api_access`, or
- are external (`snc_external`) users.

Everybody else gets `401 User is not authenticated`, even with the right
password. The state is in the system properties
`glide.authenticate.basic_auth.restriction.active`, `.enforce` and
`.enforcement_date`.

An integration user created as in [step 1](#1-create-the-integration-user)
is not affected, and OAuth client credentials are not affected at all. Do not
grant `snc_basic_auth_api_access` to a user that can log in to the UI for
the Syncer; set *Web service access only* or use OAuth.

## Security Notes

- Use a dedicated integration user with *Web service access only* and the
  CMDB roles above, not `admin` or `itil`.
- Prefer OAuth client credentials: the secret can be rotated in the
  Application Registry without touching the user, and the token lives
  30 minutes. No out of the box rate limit rule targets the Table API or the
  token endpoint.
- The Syncer stores the password or client secret encrypted. The client id
  and the instance URL are not secret and appear in error messages and logs.
