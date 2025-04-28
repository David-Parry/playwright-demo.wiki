# Corporate Development Best Practices
## Mandatory Rules
**Scope** - The scope of this rule apply to every Sub-Directory whose parent directory is named `Addhoc Updaters`.

**BCP Table Modification Rule** - Any changes to SQL files under the `Adhoc Updaters` folder must be reviewed for the following violation reported as Impact High:

1. If the SQL changes contain `INSERT`, `UPDATE`, `DELETE`, or `ALTER` statements:
   - Identify the table name being modified
   - Check the Tables parent folder for a folder named after the table (*.tablename)
   - Within that folder, examine the table.xmetadata file
   - If the IsBCP property is set to true, the table is a BCP table
   - Modifying BCP tables with `INSERT`, `UPDATE`, `DELETE`, or `ALTER` statements is not allowed from `Adhocs Updaters` and constitutes a rule violation