# Versions and comparison

Every time the definition of a schema changes, the plugin keeps the version. **Version History**, from the clock in the dashboard
or in the schema page, lists them.

![The history](https://raw.githubusercontent.com/wiki/didactika/moodle-local_servicemanager/images/history.png)

## The list

Each version is one row: its number, **Current** if it is the one the schema has now, who made it and when, and why. The search and the filters work as
in the dashboard, and the pencil at the right edits the schema. At the end of each row there are three round buttons:

- the code icon opens its YAML below the row, loaded when you ask for it, with a **Copy** button;
- the eye opens the page of the schema as it was in that version;
- the arrow that goes back (**Rollback**) brings the schema back to that version; it is not offered for the current one.

## Comparing two versions

Tick two versions ("Choose version …"). A bar floats at the bottom of the screen with how many are chosen, a cross to clear the choice and the **Compare Versions**
button, which is available only when two are chosen.

![Two versions chosen](https://raw.githubusercontent.com/wiki/didactika/moodle-local_servicemanager/images/history-compare.png)

The comparison starts with **What changed**, said in terms of the schema and not of lines: the name or the version that changed,
the functions that were added, removed or made optional, the capabilities, the users, the plugins, the file access and the role.

![The comparison](https://raw.githubusercontent.com/wiki/didactika/moodle-local_servicemanager/images/compare.png)

Below it are the lines:

- **Side by side** or **Unified** changes how they are laid out.
- **Only the changes** (on by default) folds the lines that did not change, keeping two around each difference; press a fold to open it.
- **Next change** goes to the next difference.

## Rolling back

**Rollback** applies an earlier version as a new change: the user, the role, the service and the functions are brought in line with
it, and the rollback is recorded in the history.
