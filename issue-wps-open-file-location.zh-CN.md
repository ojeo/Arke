# 开启「在 Arke 中打开文件夹」后，WPS Office「打开文件位置」报「Windows 无法访问指定设备、路径或文件」

> 英文版（可直接贴到 GitHub）见同目录的 `issue-wps-open-file-location.md`，建议提交英文版。

## 现象

开启 **在 Arke 中打开文件夹** 后，在 WPS Office 里对已打开文档的**标签页右键 → 打开文件位置**，弹出错误框：

> Windows 无法访问指定设备、路径或文件。你可能没有适当的权限访问该项目。

文件夹既没有打开，文件也没有被选中，Arke 完全没有启动。这条提示是误导性的：路径和权限都没有问题，真实原因是 Arke 写入的 **`DelegateExecute` 值为空但存在**，导致 shell 的 COM 激活失败。

关闭「在 Arke 中打开文件夹」，或删除这两个 `DelegateExecute` 值后，WPS 该功能恢复正常。

## 环境

- Arke 0.7.3（`main`，commit `58d4898`）
- Windows 10 IoT Enterprise LTSC 2024，24H2，build 26100
- WPS Office 12.1.0.29670
- `%APPDATA%\Arke\settings.json`：`"open_folders_in_arke": true`

## 复现步骤

1. 开启「在 Arke 中打开文件夹」，确认注册表：

   ```
   HKCU\Software\Classes\Folder\shell\open\command
       (Default)        REG_SZ  "E:\SOFT\Arke\arke.exe" "%1"
       DelegateExecute  REG_SZ  <空字符串>
   HKCU\Software\Classes\Folder\shell\explore\command
       (Default)        REG_SZ  "E:\SOFT\Arke\arke.exe" "%1"
       DelegateExecute  REG_SZ  <空字符串>
   ```

2. 在 WPS 中打开任意文档。
3. 右键该文档的标签页 → **打开文件位置**。

**期望**：文件夹在 Arke 中打开并选中该文件（Chrome 的「在文件夹中显示」走 `SHOpenFolderAndSelectItems`，是正常的）。

**实际**：弹出上述错误框，什么都不打开；`%LOCALAPPDATA%\Arke\arke.log` **一行新日志都没有**，说明 Arke 根本没被启动，不是参数解析问题。

## 根因

`crates/core/src/folder_handler.rs:238-275`（`fn specs`）在写 `Folder\shell\open\command` 与 `Folder\shell\explore\command`（以及 Win+E 那一项）时，故意写入一个**存在但为空**的 `DelegateExecute`：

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

HKLM 下的原值是 `{11dbb47c-a525-400b-9e80-a54615a090c0}`（Explorer）。由于 HKCU 覆盖 HKLM，这两个 verb 的有效 `DelegateExecute` 变成 `""`。

不同调用方对这个值的处理不同：

- **`SHOpenFolderAndSelectItems` / 普通 `ShellExecuteEx`** 会容错：退回执行 `(Default)` 命令行，所以 Arke 被正常拉起。这也是为什么浏览器、VS Code 等入口看起来一切正常。
- **通过 COM 激活 verb 的调用方**（取 `IContextMenu`/`IExecuteCommand`，再 `CoCreateInstance` `DelegateExecute` 指向的 CLSID）会硬失败：空字符串不是合法 CLSID，激活返回错误，`CreateProcess` 从未发生，shell 把失败报成通用的「Windows 无法访问指定设备、路径或文件」。

WPS 走的是后者（`office6\qingnse64.dll`、`office6\kshell.dll` 都 import `ShellExecuteExW`、`SHOpenFolderAndSelectItems` 并做 shell verb 激活），它把激活失败直接报给用户，而不是静默回落。

## 证据（对照实验）

同样的真实鼠标点击 WPS 菜单项，每次只改注册表：

| `Folder\shell\{open,explore}\command` | DelegateExecute | 结果 |
|---|---|---|
| 键不存在（Explorer 默认） | — | 正常打开并选中，无报错 |
| `"…\arke.exe" "%1"` | **空字符串** | **报错框，Arke 完全没启动**（无日志） |
| `"…\arke.exe" "%1"` | 删除该值 | 无报错，Arke 打开并选中（经 `win_takeover` 拦截 Explorer 窗口） |
| `"…\arke.exe" "%1"` | `{11dbb47c-…}`（原版） | 无报错，同上 |
| `"…\arke.exe" "%1"` | `{11111111-…}`（假 GUID） | **同样报错** —— 任何无法解析的值都会破坏 |
| `cmd.exe /c echo %1 >> log` | 空字符串 | **报错，且标记日志没被写入** → 命令行根本没执行；失败在委托激活，与权限无关 |
| `"…\notepad.exe" "%1"` | 空字符串 | 报错 |
| `"…\notepad.exe" "%1"` | 删除该值 | 无报错 |

从 64 位第三方进程直接调 API，在**同一注册表状态**下永远无法复现该对话框：`ShellExecuteExW`（verb 空/open/explore；mask `0x0`、`0x4`、`0xC`、`0x44C`、`0x10C`；`lpFile` 或 `lpIDList`；带不带 `lpClass="Folder"`）、`SHOpenFolderAndSelectItems`（0/1/2 个 pidl）、`Shell.Application` 的 `NameSpace(...).Self.InvokeVerb()` 全部返回 `ok=True`、`GetLastError()==0`、无对话框。只有走 COM 委托的那条路径失败，这正是 WPS 用的路径。

另外，「干脆不写 `DelegateExecute`」不是无代价的修法，实测：

- `DelegateExecute` **为空** + `ShellExecuteEx(folder)` → 日志 `opened with ["D:\\Downloads"]` + `shell window registered for D:\Downloads`：命令行被执行，Arke 被 shell 直接拉起。
- `DelegateExecute` **不存在** + `ShellExecuteEx(folder)` → 日志 `takeover: Explorer window visible 3 ms before hiding, Arke opened in 16 ms, 322 ms from the window appearing to closing it`：退回原版委托启动 `explorer.exe`，再由 `win_takeover` 隐藏窗口。会闪一下 Explorer（实测 3–400 ms），而且依赖 watcher 存活。

## 建议修法

1. **注册真正的 COM 委托（推荐）**：`DelegateExecute` 写 Arke 自己的 CLSID，并按用户注册该 CLSID：

   ```
   HKCU\Software\Classes\CLSID\{<arke-guid>}\(Default)               = "Arke shell delegate"
   HKCU\Software\Classes\CLSID\{<arke-guid>}\LocalServer32\(Default) = "E:\SOFT\Arke\arke.exe"
   HKCU\Software\Classes\Folder\shell\open\command\DelegateExecute  = {<arke-guid>}
   ```

   并实现 `IExecuteCommand`（`SetKeyState`、`SetParameters`、`SetPosition`、`SetShowWindow`、`SetNoShowUI`、`Execute`）以及用于选中项的 `IObjectWithSelection`。这是 `DelegateExecute` 的官方机制：没有空值、没有 `CreateProcess` 回落、不依赖 `win_takeover` 抢 Explorer 窗口；WPS、浏览器、`SHOpenFolderAndSelectItems`、第三方启动器都能正常激活。需要 `arke.exe` 内有常驻的 COM local server，项目已有 `--shell-host` / `win_openinfolder` 基础设施可复用。

2. **完全不再写 `DelegateExecute`**：任何地方都不再报错，但 Arke 不再由命令行启动，全部回落到原版 Explorer 委托 + `win_takeover` 隐藏窗口。只有在「闪烁 + 依赖 watcher」可接受时才选这条。

3. **仍然写，但只写能验证的值**：不可行 —— 空值正是让命令行生效的机制。

无论选哪条长期方案，都建议加一层自检：写完 handler 后如果发现 `DelegateExecute` 指向一个 Arke 没有注册的 CLSID，就退回到方案 2，而不是把一个坏值留在注册表里。

## 用户临时规避

关闭「在 Arke 中打开文件夹」，或删除这两个值（设置仍开启时，Arke 下次启动会重写）：

```cmd
reg delete "HKCU\Software\Classes\Folder\shell\open\command" /v DelegateExecute /f
reg delete "HKCU\Software\Classes\Folder\shell\explore\command" /v DelegateExecute /f
```

## 附：测试中发现的另一个无关小 bug

handler 生效时，对**盘符根目录**调 `SHOpenFolderAndSelectItems`，传给 Arke 的参数是 `D:\"`（多了一个尾部引号），日志为 `opened with ["D:\\""]`。`crates/app/src/main.rs:235`（`fn path_arg`）先剥右引号再判断是否为带引号的 `"D:\"`，导致裸根路径把引号留了下来。影响很小，但会让根路径无法识别，值得单独修。
