# Web Service Manager

Web Service Manager (`local_servicemanager`) sets up Moodle web services from one YAML file. You write what a service needs, the
functions it calls and, if you want, what its role may do, and the plugin creates the service user, the role, the capabilities,
the external service and the token, and keeps them in line with the file every time you change it.

![The dashboard](https://raw.githubusercontent.com/wiki/didactika/moodle-local_servicemanager/images/dashboard.png)

Each schema is a closed room for one consumer: its own user, its own role, its own service and its own token. A token that is
leaked, or a consumer that misbehaves, can reach only what its schema declares. Disabling or deleting the schema closes the room.

## How to read this manual

Start with the row that looks like what you want to do and read the chapters in that order.

| You want to | Read, in this order |
|---|---|
| **Create your first service** (about five minutes) | [Getting started](Getting-started) |
| **Know your way around the dashboard** | [The dashboard](The-dashboard) |
| **Create or change a schema** | [Creating a schema](Creating-a-schema) → [Editing a schema](Editing-a-schema) |
| **Read what a schema gave a service** | [The schema page](The-schema-page) |
| **See what changed between two versions, or go back** | [Versions and comparison](Versions-and-comparison) |
| **Move schemas between sites** | [Importing and exporting](Importing-and-exporting) |
| **Write the YAML by hand** | [YAML reference](YAML-reference) |
| **Set the notifications, the health checks and the permissions** | [Administration](Administration) |
| **Fix something that does not work** | [Troubleshooting](Troubleshooting) |

## The chapters

| Chapter | What it explains |
|---|---|
| [Getting started](Getting-started) | Turn the web services on and create a service with a token. |
| [The dashboard](The-dashboard) | The health summary, the search and the filters, the actions and the floating bar. |
| [Creating a schema](Creating-a-schema) | The guided form, with suggestions as you type, and the YAML editor. |
| [Editing a schema](Editing-a-schema) | The same form, filled in with the schema. |
| [The schema page](The-schema-page) | Information, access and role, the functions with their capabilities, and the resources it created. |
| [Versions and comparison](Versions-and-comparison) | The history, the YAML of each version, the comparison and the way back. |
| [Importing and exporting](Importing-and-exporting) | Files and archives. |
| [YAML reference](YAML-reference) | Every field, the rules and the names of what is created. |
| [Administration](Administration) | Settings, notifications, health checks and permissions. |
| [Troubleshooting](Troubleshooting) | What to check, error by error. |

## Releases

| Branch | Moodle | Interface |
|---|---|---|
| `main` | 5.3 | React and TypeScript |
| `MOODLE_400_STABLE` | 4.0 to 5.2 | Mustache and AMD |

Both look the same and do the same. The 5.3 line follows the colour modes of Moodle, including the dark one.
