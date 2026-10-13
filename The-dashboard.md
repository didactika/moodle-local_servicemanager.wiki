# The dashboard

The dashboard shows how the web services of the site are, how healthy the schemas are, and the schemas themselves.

![The dashboard](https://raw.githubusercontent.com/wiki/didactika/moodle-local_servicemanager/images/dashboard.png)

## The state of the services

Next to the title there is one line: whether the web services of the site are **Operational**, **Disabled** or **Warning** (on,
but with no protocol), and each protocol (REST, SOAP, XML-RPC) with a check mark if it is on and a grey icon if it is not. When the web services are off, or on without
a protocol, a button says **Enable web services** or **Enable a protocol** and leads straight to the setting. **Manage** leads to the settings of the protocols.

## The health summary

The bar shows how many schemas there are and how they split into **Healthy**, **Warning** and **Critical**. The three buttons at
its right are also the status filter: press one to see only those schemas, press it again to see them all. A status that no
schema has is dimmed and cannot be chosen. The numbers follow the search and the dates, so each button tells you what it would
leave.

## Search and filters

Type in **Search name...** and the list narrows as you type. There is no button to press. The words are looked for in the
name, the schema ID and the version, and all of them must be there; **Esc** clears the search.

**Filters**, next to the search, opens a panel with the dates (from and to) and the number of schemas per page. What you
choose applies at once, and a round badge on the corner of the button counts the filters that are on. The funnel with a cross at the top right of the panel clears them all.

![The filters](https://raw.githubusercontent.com/wiki/didactika/moodle-local_servicemanager/images/dashboard-filters.png)

What you ask for is kept in the address, so a refresh, or a link that you share, shows the same list.

## The actions

At the right of the search there are four buttons:

| Button | What it does |
|---|---|
| Blue **+** | **New schema**: the [guided form](Creating-a-schema). |
| Green arrow | **Import Schemas**: [files and archives](Importing-and-exporting). |
| Blue file | **Export all**: every schema in one ZIP. |
| Book with a small arrow | **Documentation**: a menu with the [YAML reference](YAML-reference), this wiki and the documentation of Moodle. |

![The documentation menu](https://raw.githubusercontent.com/wiki/didactika/moodle-local_servicemanager/images/dashboard-documentation-menu.png)

## The actions of a schema

Each row has four round buttons: the eye (**View**), the pencil (**Edit**), the clock (**Version History**) and the three dots,
which open **Export**, **Disable** or **Enable** and **Delete**.

## Choosing several schemas

Tick the schemas, or **Select all** in the header, and a bar floats at the bottom of the screen with how many are chosen and what
you can do with them: **Enable**, **Disable**, **Export** and **Delete** (which asks you to confirm). **Enable** appears only when
one of them is disabled, and **Disable** only when one is enabled. The cross at its left clears the choice.

![Choosing several schemas](https://raw.githubusercontent.com/wiki/didactika/moodle-local_servicemanager/images/dashboard-selection.png)

## Colour modes

In Moodle 5.3 the dashboard follows the colour mode of the site and the changes that the theme makes to the colours.

![The dashboard in the dark mode](https://raw.githubusercontent.com/wiki/didactika/moodle-local_servicemanager/images/dashboard-dark.png)
