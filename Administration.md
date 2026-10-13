# Administration

## Where things are

| What | Where |
|---|---|
| The dashboard | **Site administration → Server → Web Service Manager → Dashboard** |
| The settings | **Site administration → Server → Web Service Manager → Settings** |

## Permissions

| Capability | Who has it by default | What it allows |
|---|---|---|
| `local/servicemanager:view` | Managers | See the dashboard, the schemas, their history and the comparison. |
| `local/servicemanager:manage` | Managers | Create, edit, enable, disable, delete and import schemas, make tokens and roll back. |

The buttons that change something do not appear for someone who can only view.

## Settings

| Setting | What it does |
|---|---|
| **Notification emails** | Addresses (comma separated) that receive the report of the health check. |
| **Also notify site administrators** | Sends it to the administrators too. |
| **Notification level** | The least severe status that sends a notification: all, warning or critical. |
| **Enable health check** | Runs the scheduled health check of the schemas. |
| **Enable cleanup** and **Log retention (days)** | Delete the logs of the health checks that are older than the days you say (30 by default). |
| **Enable Version Retention** and **Max Versions Per Schema** | Keep only the latest versions of each schema in the history, deleting the oldest first. |

## The health check

A scheduled task goes through every schema and checks that what it provisioned is still there and works: the functions (and whether
this Moodle still has them), the service user, the service and the token. Each schema is left as **Healthy**, **Warning** (something that
is not critical is missing) or **Critical** (something that it needs is missing), and the result is written in the log of its page. The
tasks of the plugin (the health check, the validation, the cleanup of logs and the cleanup of versions) are in **Site administration →
Server → Scheduled tasks**.

## The web services of the plugin

The plugin has web services of its own, for scripts and pipelines that create or update schemas without the interface. They are in
the external service `ws_servicemanager`; authorise a user that has `local/servicemanager:manage` and call:

| Function | Type | What it does |
|---|---|---|
| `local_servicemanager_get_schemas` | read | List the schemas. |
| `local_servicemanager_get_schema` | read | One schema, by ID. |
| `local_servicemanager_create_schema` | write | Create a schema from YAML. |
| `local_servicemanager_update_schema` | write | Update a schema with new YAML. |
| `local_servicemanager_delete_schema` | write | Delete a schema and what it created. |
| `local_servicemanager_get_version` | read | The YAML of one version of a schema. |
| `local_servicemanager_get_suggestions` | read | The suggestions of the fields of the guided form. |

## Updating the plugin

After you update the code, open **Site administration → Notifications** (or run `php admin/cli/upgrade.php`). Moodle registers the web
service functions of the plugin when its version changes, so skipping the upgrade makes the fields that suggest as you type fail.

## Uninstalling

Uninstalling the plugin deletes every schema first, and with each one its service user, role, service and token.
