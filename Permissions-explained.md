| Permission  | Browser description | Reason |
| ----------  | ------------------- | ------ |
| `bookmarks` | Read and modify bookmarks | core functionality |
| `tabs`      | Access browser tabs       | core functionality |
| `storage`   | - | store user settings |
| `menus`     | - | tab context menu    |
| `sessions`  | Access recently closed tabs | The sessions API [1] allows to store key/value pairs per tab.<br/>Recently closed tabs are currently not being accessed by this extension. |
| `cookies`   | - | Enables the extension to restore tabs in their respective cookie container. |

More information about addon permissions:
- [for users](https://support.mozilla.org/en-US/kb/permission-request-messages-firefox-extensions).
- [for developers](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/manifest.json/permissions#API_permissions).

---

[1] https://developer.mozilla.org/en-US/Add-ons/WebExtensions/API/sessions