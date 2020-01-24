| Permission  | Browser description | Reason |
| ----------  | ------------------- | ------ |
| `bookmarks` | Read and modify bookmarks | core functionality |
| `tabs`      | Access browser tabs       | core functionality |
| `storage`   | - | store user settings |
| `menus`     | - | tab context menu    |
| `sessions`  | Access recently closed tabs | The sessions API [1] allows to store key/value pairs per tab.<br/>Recently closed tabs are currently (as of `v2.*`) not being accessed by this extension. |
| `cookies`   | ? | Cookie Container support |

More about addon permissions [here](https://support.mozilla.org/en-US/kb/permission-request-messages-firefox-extensions).
Also here: [MDN API permissions](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/manifest.json/permissions#API_permissions).

---

[1] https://developer.mozilla.org/en-US/Add-ons/WebExtensions/API/sessions