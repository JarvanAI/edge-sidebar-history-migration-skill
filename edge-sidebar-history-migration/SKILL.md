---
name: edge-sidebar-history-migration
description: Recover Microsoft Edge Sidebar/App Tower links and convert them into a Side Shortcuts Popout import backup. Use when a user needs to migrate old Edge sidebar shortcuts, export links from an Edge profile Preferences file, convert an exported JSON or Markdown link list, or recover after Edge 149 removed the built-in sidebar app list.
---

# Edge Sidebar History Migration

Use this skill to move Microsoft Edge Sidebar/App Tower links into Side Shortcuts Popout.

The bundled CLI is in `scripts/edge-sidebar-migrate.ps1`. It does not modify browser storage. It writes a normal Side Shortcuts Popout backup JSON that the user imports from Options -> Import -> Merge.

## Choose Input Mode

Use one of two modes:

1. Direct Edge profile export:
   Use when the user still has an Edge profile directory or a copied `Preferences` file.

   ```powershell
   powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\edge-sidebar-migrate.ps1 export-edge `
     -EdgeProfilePath "$env:LOCALAPPDATA\Microsoft\Edge\User Data\Default" `
     -OutputPath .\Side-Shortcuts-Popout-edge-sidebar-backup.json `
     -ShortcutListOutputPath .\edge-sidebar-link-list.json
   ```

2. Already exported list conversion:
   Use when the user already has a JSON array, Side Shortcuts Popout backup JSON, single `{title,url}` object, or Markdown URL list.

   ```powershell
   powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\edge-sidebar-migrate.ps1 convert `
     -InputPath .\edge-sidebar-link-list.json `
     -OutputPath .\Side-Shortcuts-Popout-edge-sidebar-backup.json
   ```

## Output

The backup JSON contains:

```json
{
  "version": 1,
  "app": "side-shortcuts-popout",
  "source": "edge-sidebar-migrate",
  "shortcuts": []
}
```

Each shortcut has `id`, `title`, `url`, and `mobile`. IDs are deterministic from URL, so repeated Side Shortcuts Popout merge imports update the same URL instead of creating duplicates.

## Edge 149 Boundary

Edge 149 removes the built-in sidebar app list UI. Direct export still works when the old sidebar URL records remain in the profile `Preferences` file. If Edge has already cleaned URL records and only sidebar titles remain, the CLI reports that condition and asks for a pre-cleanup `Preferences` backup or an already exported URL list.

Do not infer missing URLs from titles unless the user explicitly asks for best-effort reconstruction.

## Direct Extension Storage Repair

Prefer the CLI backup import path. If the installed Side Shortcuts Popout extension must be repaired through `chrome.storage` directly, write the same shortcut array to both `chrome.storage.local.shortcuts` and `chrome.storage.sync.shortcuts`, then remove `chrome.storage.local.shortcutsLocalSeed`.

Verify both storage areas have the same shortcut count after writing. A stale first-install seed marker can let an empty or default sync list hide or clear restored local shortcuts in older extension builds.

## Verification

Run the bundled black-box tests after changing scripts:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\test-edge-sidebar-migrate.ps1
```

For a real Edge profile, verify both counts:

```powershell
$backup = '.\Side-Shortcuts-Popout-edge-sidebar-backup.json'
$list = '.\edge-sidebar-link-list.json'
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\edge-sidebar-migrate.ps1 export-edge `
  -EdgeProfilePath "$env:LOCALAPPDATA\Microsoft\Edge\User Data\Default" `
  -OutputPath $backup `
  -ShortcutListOutputPath $list
(Get-Content $backup -Raw | ConvertFrom-Json).shortcuts.Count
(Get-Content $list -Raw | ConvertFrom-Json).Count
```
