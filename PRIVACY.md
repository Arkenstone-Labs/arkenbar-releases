# Privacy policy for Sidebar

_Last updated: 18 December 2026_

Sidebar is a Chrome extension by Arkenstone Labs that shows your bookmarks and open tabs in
Chrome's side panel. Sidebar Helper is an optional Mac app that adds spaces to it. This policy
covers both.

## Summary

Sidebar and Sidebar Helper do not collect, send or sell any data. They make no network requests,
and contain no analytics, advertising or tracking code. Everything they use stays on your
computer.

## What Sidebar reads and changes

- **Bookmarks.** Sidebar shows your Chrome bookmarks. When you create, rename, move or delete a
  link or folder in the sidebar, it makes that change to your Chrome bookmarks.
- **Tabs.** Sidebar lists your open tabs, including their titles, addresses and icons. It opens,
  switches to, moves and closes tabs when you ask it to.
- **Favicons.** Sidebar shows site icons from Chrome's own favicon cache.

This data is used only to show the sidebar and act on your clicks. It is never sent anywhere.

## What Sidebar stores

In Chrome's extension storage on your computer, Sidebar keeps:

- which open tab belongs to which saved link;
- which folders are expanded;
- the space's name, icon and colour;
- the name of the Chrome profile folder you linked the space to.

Chrome deletes this data when you remove the extension.

## Sidebar Helper

Switching between spaces uses Sidebar Helper, a Mac app you install yourself. Chrome starts it on
your computer and the two communicate locally through Chrome's native messaging.

- The helper reads the list of your Chrome profiles (folder and display name) from Chrome's own
  settings file, so it can offer them as spaces.
- It keeps one file, `spaces.json`, in `~/Library/Application Support/SidebarSpaces`. The file
  lists each space's name, icon, colour and Chrome profile folder.
- It makes no network requests.

Dragging Sidebar Helper to the Trash removes the app but keeps that file, so reinstalling brings
your spaces back. To delete the file too, delete that folder.

## Sharing

Sidebar and Sidebar Helper share no data with anyone, including Arkenstone Labs.

## Changes to this policy

If this policy changes, the new version will be published at this address with a new date.

## Contact

Questions about this policy: open an issue at
https://github.com/Arkenstone-Labs/sidebar-releases/issues.
