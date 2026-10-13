# Editing a schema

Press the pencil of a schema, in the dashboard or in its page. It opens **the same form that creates a schema, already filled in**,
with the two tabs: the guided form and the YAML editor.

![Editing a schema](https://raw.githubusercontent.com/wiki/didactika/moodle-local_servicemanager/images/edit-guided.png)

## What is different from creating

- **Schema ID** is shown but cannot be changed. To use another ID, create a new schema.
- There is no token option. The token is managed in the [schema page](The-schema-page).
- The button says **Save changes**, and **Cancel** goes back to the schema.

## What saving does

The plugin brings the service user, the role, the service and its functions in line with what you wrote: what you added is
created, and what you removed is taken away, including what the role could assign, override, switch to and see.

## When the version has to go up

If you change the **definition** (the functions, the capabilities, the plugins, the file access or the role), the **version must
be higher** than the current one, and the new version is kept in the [history](Versions-and-comparison). Changing only the name, the
maintainer or the description does not need a new version.

## Old links

`edit.php?id=…` still works: it opens this form.
