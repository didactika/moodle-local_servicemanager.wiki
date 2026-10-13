# The schema page

![A schema](https://raw.githubusercontent.com/wiki/didactika/moodle-local_servicemanager/images/schema.png)

The main column, at the left, has the information of the schema, its functions, what it created and the health checks. The column at the right has the access and the role: the things that are lists.

## Schema Information

The description and, in one row, the version, the maintainer, when it was created and last modified and whether it is enabled. At the
right of the title there are the actions, as round icons:

| Icon | What it does |
|---|---|
| Pencil | **Edit**: the [form](Editing-a-schema), filled in. |
| Clock | **Version History**: the [history](Versions-and-comparison). |
| Download | **Export** this schema as a YAML file. |
| Switch | **Disable** or **Enable**. A disabled schema suspends its service user and its service. The page changes where it is and says so in a message; it does not reload. |
| Bin | **Delete**: removes the schema and everything it created. It asks you to confirm. |

## Access and requirements

The **Token** (active or none) with a button that makes one, or a new one. A window asks you to confirm, the token appears right there, small, with a
copy button, and it is shown once; a new token makes the old one stop working. Then the **File Access** (download and upload), the **Required Plugins** (with a
warning for one that is not installed) and the **Extra Capabilities**, as chips. When there are more than eight, the first ones are shown and a `+N` button opens all of them
in a window that scrolls, with a search.

## Role

When the schema says what the role may do, this card lists, each in its own block with how many there are, where the role can be assigned and which roles it may
assign, override, switch to and see, and which capabilities it is kept from or forbidden. A long list shows the first chips and a `+N` button that opens all of them.

![A schema with a role](https://raw.githubusercontent.com/wiki/didactika/moodle-local_servicemanager/images/schema-role.png)

## Functions

Each function has an icon (a pen for the ones that write, an eye for the ones that read), its name, **Read** or **Write**, **Critical**
if the schema needs it, what Moodle says it does, and a badge if this Moodle does not have it. With eight functions or more, a search box
appears above the list.

Press **N capabilities** to see, in a window, the capabilities that whoever calls the function must have.

![The capabilities of a function](https://raw.githubusercontent.com/wiki/didactika/moodle-local_servicemanager/images/schema-capabilities.png)

## Provisioned Resources

The **service user**, the **service role** and the **external service**, each with a link to its page in Moodle and its name.

## Health check

The log of the scheduled health checks (see [Administration](Administration)), which you can filter by status.
