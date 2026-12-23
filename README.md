# Spencer for Raycast

**Restore Workspace** lists the workspaces saved in Spencer. Search for a workspace and press Enter to restore it. The action panel (`⌘K`) also lets you refresh the list and create hotkey commands for one or all workspaces.

## Install locally

Use Raycast 2.18.1 or later and a copy of Spencer that ships with `SpencerCLI` (verified with Spencer 1.8.2). The integration looks in `/Applications` and `~/Applications` and opens Spencer in the background if needed.

```sh
npm ci
npm run dev
```

Once Raycast loads the extension, search for **Restore Workspace**. You can stop the development process and continue using the installed command.

## Assign a workspace hotkey

1. In **Restore Workspace**, select a workspace, press `⌘K`, and choose **Create Hotkey Command**. Use **Create All Hotkey Commands** to create a separate command for every workspace in the list.
2. In **Raycast Settings → Script Commands**, choose **Add Script Directory** and select `~/sandboxes/spencer-raycast/script-commands`. You only need to add the folder once. If you set **Shortcut Commands Folder** in the extension preferences, add that folder instead.
3. Search in Raycast for **Restore <workspace name>**, open `⌘K`, and select **Configure Command → Record Hotkey**. The hotkey runs the workspace’s restore command directly.

You can also generate commands for all saved workspaces from this project with `npm run sync-shortcuts`. Pass a directory with `npm run sync-shortcuts -- /path/to/folder` if you use a different folder. Regenerating a workspace command keeps the same filename so Raycast can keep its hotkey. After renaming a workspace in Spencer, generate its new command and assign a hotkey to it. You can disable the previous command in Raycast.

[Raycast local extension setup](https://developers.raycast.com/basics/create-your-first-extension) · [Raycast Script Commands and hotkeys](https://manual.raycast.com/script-commands)
