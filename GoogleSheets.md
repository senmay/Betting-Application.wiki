## GoogleSheetsController

Endpoint - `/sheet`

### POST `/new`

Create a new sheet in the connected spreadsheet with the given sheet title.

| Parameter   | Type   | Required | Description                |
|-------------|--------|----------|----------------------------|
| sheetTitle  | String | Yes      | Title of the new sheet     |

### DELETE `/delete`

Delete a sheet from the connected spreadsheet with the given sheet title.

| Parameter   | Type   | Required | Description                |
|-------------|--------|----------|----------------------------|
| sheetTitle  | String | Yes      | Title of the sheet to delete |

### POST `/exportTeam`

Export team data to the connected spreadsheet with the given sheet title.

| Parameter   | Type   | Required | Description                |
|-------------|--------|----------|----------------------------|
| sheetTitle  | String | Yes      | Title of the sheet to export data to |


