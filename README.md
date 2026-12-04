[README.md](https://github.com/user-attachments/files/35860200/README.md)
# Edge Bubbles

### A cleaner desktop — without moving your files.

Your desktop should give you quick access to the things you use, not become a crowded wall of icons. **Edge Bubbles gives your files and shortcuts a home at the edges of your screen.** Keep a small, expandable bubble for each part of your workflow, open it when you need something, and let it tuck away when you are done.

The idea is simple: **organize how you reach your files, not where your files live.**

![Edge Bubbles interaction](assets/demos/first_show.gif)
---

## What makes Edge Bubbles different?

### 1. Your desktop gets organized. Your files stay put.

Most desktop organizers create a new place for your files, move them into folders, or ask you to change the way your files are stored💢. Edge Bubbles takes a different approach💚.

- Add desktop items to a bubble and Edge Bubbles hides their desktop icons instead of moving the original files elsewhere.
- Add items from other locations and the bubble keeps a reference to them. Their original folders remain untouched.
- Drag items between bubbles to reorganize your shortcuts without rearranging your disk.
- Removing an item from a bubble, or restoring everything, brings managed desktop items back using their recorded original Windows visibility attributes.
![Edge Bubbles interaction](assets/demos/show_02.gif)
**No moving. No renaming. No deleting your original files.** Edge Bubbles changes how you access and see desktop items, not their contents or storage locations.

### 2. Your launcher lives on the edge — not in the way.

Instead of taking up space with a permanent dock or another large window, each bubble can sit as a slim tab on the left, right, top, or bottom edge of the screen. Click it to open its collection of files and shortcuts; when closed, it returns to a compact edge tab.

Create separate bubbles for work, projects, everyday tools, documents, or anything else. Give each one its own name and color, arrange it where it feels natural, and keep the desktop itself clear.

![Edge Bubbles interaction](assets/demos/show_03.gif)
### 3. You choose how desktop items are hidden.

Windows offers more than one way to control desktop visibility, so Edge Bubbles provides three approaches:

| Mode | How it works | What to know |
|---|---|---|
| **Standard** | Uses the Windows `Hidden` attribute on managed desktop items. | Windows' “Show hidden files” option must be off for the icons to stay hidden. |
| **Enhanced** | Uses both `Hidden` and `System` attributes. | Can remain effective when hidden files are shown, as long as Windows' protected system-file hiding remains enabled. |
| **Hide desktop icons** | Uses Windows' desktop-icon visibility setting instead of changing each item's attributes. | This hides desktop icons as a whole, not just the items assigned to a bubble. |

Edge Bubbles checks relevant Windows Explorer settings and warns you when a setting conflicts with the selected method. You can change methods without moving your files.

### 4. Recovery is part of the design — not an afterthought.

A desktop organizer should never leave you wondering where your icons went. Edge Bubbles keeps a record of the original `Hidden` and `System` attributes for managed desktop items and uses those values when restoring them.

It also includes several recovery layers:

- Two copies of the hidden-items recovery record, stored separately in your user AppData locations.
- A small, standalone **Restore Hidden Items** utility copied outside the main program folder, so it can still be used if the main application is unavailable or removed.
- A **Restore all hidden items** command in the application and system-tray menu.
- An uninstall routine that attempts to restore managed items before removing the application.

The main application runs as your normal Windows user. Items on the **Public Desktop** may require administrator permission; that permission is requested only for the operation that needs it, through a limited helper, rather than running the whole application as administrator.

> **A realistic safety note:** Edge Bubbles is designed to avoid changing file contents or locations, but no application that changes Windows visibility settings can honestly promise zero risk. Keep backups of important data as usual. If normal recovery cannot complete, the rescue utility can offer a clearly explained last-resort option; that option may also reveal items you had hidden manually.

---

## More than a collection of shortcuts

### See the real size behind an item

A shortcut may be only a few bytes, while the file or folder it points to may be several gigabytes. Edge Bubbles' **Files & Sizes** view is designed to show the thing you actually care about:

- Resolve a Windows `.lnk` shortcut to its target instead of measuring the shortcut file itself.
- Calculate the full size of a target folder, including its contents.
- Show the original path and drive, and provide a button to jump to the real item in File Explorer.
- Scan one bubble or all bubbles, sort the results, and see totals overall and by drive.
- Start the scan only when you ask, watch its progress, and cancel it at any time. The scan runs in a background thread so the interface stays responsive.

The size scanner does not follow symbolic links or directory junctions, helping it avoid loops and duplicate counting through linked folders.

### A few useful touches

- **Drag-and-drop organization:** add items from File Explorer and move references between bubbles. Edge Bubbles does not accept a Move operation from Explorer.
- **Desktop bubble:** keep an at-a-glance view of desktop items that have not been assigned to another bubble.
- **Flexible visibility:** choose how bubbles behave around normal windows and full-screen applications.
- **Personalization:** rename bubbles, choose their colors and opacity, position them on different screen edges, and adjust how their contents are displayed.
- **Language support:** English and Arabic interfaces, with right-to-left layout support for Arabic.
- **Convenience:** system-tray controls, optional start-with-Windows behavior, and update checks through GitHub Releases. When an update is requested, the downloaded installer is checked against its published SHA-256 checksum before it is launched.

---

## Game shortcuts: Steam and Epic Games

Edge Bubbles also understands supported **Steam** and **Epic Games** shortcuts. A game shortcut is more than a tiny link file: it represents a full installation that may occupy tens or hundreds of gigabytes.

For supported game shortcuts, Edge Bubbles can:

- Find the actual game installation folder from the launcher's local information.
- Open that installation folder directly from the shortcut, without first opening the launcher.
- Use the real game folder in the **Files & Sizes** scan, so the displayed size reflects the installed game rather than the shortcut itself.
- Work from local launcher metadata; resolving the location does not require Edge Bubbles to launch Steam or Epic Games, or to search the web.

Steam lookup uses its local library and app-manifest files; Epic Games lookup uses its local installation manifests. The current implementation focuses on standard installed-game shortcuts. Manually added non-Steam games and other launchers are not supported by this resolver yet.

**Would you like support for another launcher, or have an idea that could make Edge Bubbles better?** Suggestions and feature requests are welcome — share them in [GitHub Issues](https://github.com/General-AKO/edgebubbles/issues).

---

## Download

Get the latest Windows installer from [**GitHub Releases**](https://github.com/General-AKO/edgebubbles/releases).

## Report a problem

Found a bug or something that does not behave as expected? Please [open an issue](https://github.com/General-AKO/edgebubbles/issues) and include the steps to reproduce it, your Windows version, and any relevant screenshots or log details.

---

*Edge Bubbles is a Windows desktop utility by G.AKO.*
