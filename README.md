# AodJig firmware

Update files for AodJig boards. The page of your board fetches them from here, so normally you need nothing on this page.

| In `files/` | |
|---|---|
| `aodjig-open-<version>.enc` | one version of the firmware |
| `list.json` | the version for everybody |
| `test.json` | the newest test version |

The firmware files are signed and encrypted. A board installs only files with a valid signature.

To install one by hand: open it in `files/`, download it, and choose it on your board's page under "Install a file by hand".
