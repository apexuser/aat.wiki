## Installation
### First installation
First installation means that you had never tried to install this application before and hadn't created any of it database objects.

1. open SQL*Plus as SYSDBA and execute script `aat_schema.sql` (it requires also files `auth_pkg.sql` and `auth_pkg_body.sql`), choose new schema name, password and tablespace. Script creates a new schema ("template schema" further) and a number of tables, triggers, constraints and a package `auth_pkg` in it
2. log in into `INTERNAL` workspace in APEX as admin
3. go to `Manage Workspaces` -> `Manage Workspace to Schema Assignments` and assign your template schema to desired workspace
4. log in into your workspace as a developer
5. go to `Application Builder` and press the `Import` button
6. choose: file `f100.sql`, `File Type` - `Database Application, Page or Component Export`, `File Character Set` - `Unicode UTF-8`, then click `Next`
7. choose `Parsing schema` - template schema, `Build Status` and `Application ID` - on your choice, and click `Install`
8. choose `Install Supporting Objects` - `Yes`
9. new application initialization: open SQL*Plus as template schema user and run script `app_init.sql` or execute procedure `init_new_app` of a package `auth_pkg`
10. run new application and log in with new admin credentials.

### Repeated installations
If you want to create several different applications, based on this template, you need to repeat steps 4 - 10 of first installation for every new application.