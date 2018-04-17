## New features:
* active sessions (see below)
* browser action badge showing the number of active sessions
* [keyboard shortcuts](Keyboard-shortcuts) `Alt + Q` and `Shift + Alt + Q` (thank you @JordyScript for coming up with these)
* loading tab content only when tab is activated (this should improve performance, especially when restoring a lot of tabs)
* new sidebar layout
  - one click session renaming
  - sidebar context menus

## Other changes:
* [new Tabs aside icon](#new-tabs-aside-icon) (thanks to @Pinetrax)

## Active Sessions:

Restoring a session makes it an active session. Tabs Aside tracks active sessions and updates the session automatically for events such as 
 - closing a tab
 - navigating to a different page
 - opening a new tab from within a session

You can set aside active sessions from the sidebar, from the browser action menu or via the shortcut `Shift + Alt + Q`.

---

### New Tabs Aside icon

The new icon supports both light and dark themes, but for the latter has to be set manually in the addon options.
There is also an option to set this automatically (just like the native icons) but for that you have to [enable a specific browser flag](dynamic-icon). 

### Future development

See a list of planned features [here](Roadmap).

---

### What if I do not like these changes?

If you prefer to use the previous version of Tabs Aside (v1.17) you can use the [legacy version](https://github.com/tim-we/tabs-aside/releases/tag/v1.17.2).

### Why does this version require a new permission?

The addon permission are being explained [here](Permissions-explained).