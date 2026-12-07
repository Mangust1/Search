# Userscripts

The fork's own userscripts (`userscripts/` in the data folder, `@space`,
`@include`, the `GM_` helpers) are gone since the merge of Search 1.0.26:
upstream has the feature now, and the fork uses that.

- Folder: `Scripts/` in the data folder
  (`~/Library/Application Support/Search (fork)/Scripts/`).
- Switch: Settings › Browsing › Pages › Advanced › Capture, Hide Elements
  and page scripts › Run your own page scripts. Off unless turned on.
- Header: `@name`, `@description`, `@match`, `@exclude`, `@exclude-match`,
  `@run-at`, `@noframes`, `@inject-into page`. A script runs in a world of
  its own unless it asks for the page's.
- After editing a file: Reload in the same place in Settings.

Not there: `@space`, `@include`, `GM_*`.
