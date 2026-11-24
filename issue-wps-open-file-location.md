# "Open folders in Arke" breaks WPS Office's "Open file location": empty `DelegateExecute` makes shell activation fail

## Summary

With **Open folders in Arke** enabled, WPS Office's tab context menu item **"Open file location"** (`打开文件位置`) fails with a Windows error box:

> Windows cannot access the specified device, path, or file. You may not have the appropriate permissions to access the item.
> (Windows 无法访问指定设备、路径或文件。你可能没有适当的权限访问该项目。)

The folder is neither opened nor selected, and Arke is never launched. The message is misleading: nothing is wrong with permissions or with the path. The failure is a COM activation failure caused by the **empty-but-present `DelegateExecute` value** that Arke writes next to its folder handler.

Disabling "Open folders in Arke" (or deleting the two `DelegateExecute` values) makes the WPS command work again.

## Environment

| | |
|---|---|
| Arke | 0.7.3 (`main`, commit `58d4898`) |
| Windows | Windows 10 IoT Enterprise LTSC 2024, 24H2, build 26100 |
| WPS Office | 12.1.0.29670 (`E:\SOFT\WPS Office\12.1.0.29670\office6\wps.exe`) |
| Settings | `%APPDATA%\Arke\settings.json`: `"open_folders_in_arke": true`, `"keep_running": true` |

## Steps to reproduce

1. Enable **Open folders in Arke** and let Arke write the handler. Verify the registry:
   ```
   HKCU\Software\Classes\Folder\shell\open\command
       (Default)        REG_SZ  "E:\SOFT\Arke\arke.exe" "%1"
       DelegateExecute  REG_SZ  <empty string>
   HKCU\Software\Classes\Folder\shell\explore\command
       (Default)        REG_SZ  "E:\SOFT\Arke\arke.exe" "%1"
       DelegateExecute  REG_SZ  <empty string>
   ```
2. In WPS Office, open any document, e.g. `E:\Users\Je\Documents\...\2026-11\依据.docx`.
3. Right-click the document's **tab** and choose **打开文件位置** ("Open file location").

## Expected

The containing folder opens in Arke with the document selected (what happens with every other "Show in folder" entry point, e.g. Chrome's "Show in folder", which uses `SHOpenFolderAndSelectItems` and works fine).

## Actual

A modal Windows error box appears:

> Windows 无法访问指定设备、路径或文件。你可能没有适当的权限访问该项目。

and nothing opens. `%LOCALAPPDATA%\Arke\arke.log` gets **no new lines at all** — Arke is never started, so this is not an Arke argument-parsing problem.

## Root cause

`crates/core/src/folder_handler.rs:238-275` (`fn specs`) writes, for each of `Folder\shell\open\command` and `Folder\shell\explore\command` (and for the Win+E class), a `DelegateExecute` value that is **present but an empty string**:

```rust
// crates/core/src/folder_handler.rs:249-255
// Empty on purpose: the shell then runs the default value instead of the stock handler.
out.push(Spec {
    key,
    value: "DelegateExecute",
    data: String::new(),
    pattern: Pattern::Literal(String::new()),
});
```

The stock handler in `HKLM\Software\Classes\Folder\shell\open\command` has `DelegateExecute = {11dbb47c-a525-400b-9e80-a54615a090c0}` (Explorer). Because HKCU shadows HKLM, the effective value for these verbs becomes `""`.

Different callers treat that differently:

* **`SHOpenFolderAndSelectItems` / plain `ShellExecuteEx`** tolerate it: they fall back to running the `(Default)` command line, so Arke is launched correctly. This is why the feature looks healthy in most tests (browsers, VS Code, etc.).
* **Callers that activate the verb through COM** (obtain the `IContextMenu`/`IExecuteCommand` for the verb and `CoCreateInstance` the `DelegateExecute` CLSID) get a hard failure: an empty string is not a CLSID, activation returns an error, `CreateProcess` never happens, and the shell surfaces it to the user as the generic "Windows cannot access the specified device, path, or file" box.

WPS Office does the latter. Its tab context menu is implemented in `office6\qingnse64.dll` / `office6\kshell.dll` (both import `ShellExecuteExW`, `SHOpenFolderAndSelectItems`, and perform shell verb activation), and it reports the activation failure instead of silently falling back.

## Evidence

Controlled bisection: the same real mouse click on WPS's tab menu item, only the registry changed between runs.

| `Folder\shell\{open,explore}\command` | DelegateExecute | Result |
|---|---|---|
| key absent (Explorer default) | — | folder opens, file selected, no error |
| `"…\arke.exe" "%1"` | **empty string** | **error box, Arke never starts** (no log lines) |
| `"…\arke.exe" "%1"` | value deleted | no error, Arke opens and selects the file (via `win_takeover` catching an Explorer window) |
| `"…\arke.exe" "%1"` | `{11dbb47c-a525-400b-9e80-a54615a090c0}` (stock) | no error, same takeover path |
| `"…\arke.exe" "%1"` | `{11111111-2222-3333-4444-555555555555}` (bogus) | **error box as well** — any non-resolvable value breaks it |
| `cmd.exe /c echo %1 >> log` | empty string | **error box, and the marker log is never written** → the command line is not executed at all; the failure is in the delegate activation, not in Arke and not in permissions |
| `"…\notepad.exe" "%1"` | empty string | error box |
| `"…\notepad.exe" "%1"` | value deleted | no error |

Direct API probes from a 64-bit third-party process against the *same* registry state never reproduce the dialog — `ShellExecuteExW` (verbs none/open/explore; masks `0x0`, `0x4` `SEE_MASK_IDLIST`, `0xC` `INVOKEIDLIST`, `0x44C`, `0x10C`; `lpFile` or `lpIDList`; with and without `lpClass="Folder"`), `SHOpenFolderAndSelectItems` (0/1/2 pidls), and `Shell.Application` `NameSpace(...).Self.InvokeVerb()` all return `ok=True`, `GetLastError()==0`, no dialog. Only the COM-delegating path fails, which is what WPS uses.

The behavioral consequence of simply dropping the value (registering no delegate) is also measurable, so it is not a free fix:

* `DelegateExecute` **empty** + `ShellExecuteEx(folder)` → log: `opened with ["D:\\Downloads"]` + `shell window registered for D:\Downloads` — Arke is launched by the shell directly.
* `DelegateExecute` **absent** + `ShellExecuteEx(folder)` → log: `takeover: Explorer window visible 3 ms before hiding, Arke opened in 16 ms, 322 ms from the window appearing to closing it` — the stock delegate starts `explorer.exe` and `win_takeover` has to hide the window afterwards. There is an Explorer flash (3–400 ms measured) and the result depends on the watcher being alive.

## Suggested fixes

1. **Register a real COM delegate (recommended).** Put `DelegateExecute` to an Arke-owned CLSID and register that CLSID per-user:
   ```
   HKCU\Software\Classes\CLSID\{<arke-guid>}\(Default)               = "Arke shell delegate"
   HKCU\Software\Classes\CLSID\{<arke-guid>}\LocalServer32\(Default) = "E:\SOFT\Arke\arke.exe"
   HKCU\Software\Classes\Folder\shell\open\command\DelegateExecute  = {<arke-guid>}
   ```
   and implement `IExecuteCommand` (`SetKeyState`, `SetParameters`, `SetPosition`, `SetShowWindow`, `SetNoShowUI`, `Execute`) plus `IObjectWithSelection` for the selection. This is the documented mechanism for `DelegateExecute`: no empty value, no `CreateProcess` fallback, no reliance on the `win_takeover` Explorer-window trick, and every caller (WPS, browsers, `SHOpenFolderAndSelectItems`, third-party launchers) gets a resolvable activation. Requires a long-lived COM local server in `arke.exe`, which the project already has infrastructure for (`--shell-host`, `win_openinfolder`).
2. **Stop writing `DelegateExecute` at all.** Zero errors anywhere, but Arke is then no longer started by the command line — everything goes through the stock Explorer delegate and `win_takeover` hiding the window. Acceptable only if the flash and the watcher dependency are considered fine.
3. **Keep writing it, but only for the verbs you can validate.** Not viable: the broken value is exactly the mechanism that makes the command line run.

A cheap partial mitigation, whatever the long-term choice: after writing the handler, Arke could detect that `DelegateExecute` points at a CLSID it has not registered and fall back to option 2 instead of leaving a broken value behind.

## Workaround for users

Until this is fixed, either turn off **Open folders in Arke**, or delete the two values (Arke rewrites them on next start if the setting is still on):

```cmd
reg delete "HKCU\Software\Classes\Folder\shell\open\command" /v DelegateExecute /f
reg delete "HKCU\Software\Classes\Folder\shell\explore\command" /v DelegateExecute /f
```

## Bonus: a second, unrelated bug found while testing

With the handler in place, `SHOpenFolderAndSelectItems` on a **drive root** passes the folder to Arke as `D:\"` (a stray trailing quote). The log line reads `opened with ["D:\\""]`. `crates/app/src/main.rs:235` (`fn path_arg`) strips the closing quote before checking whether the argument is a quoted `"D:\"`, so the bare-root case ends up with the quote retained. Cosmetic, but it makes the root path unrecognizable; worth a separate fix.
