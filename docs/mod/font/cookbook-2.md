---
url: /mod/font/cookbook-2.md
---

# 字体安装后的关键一步：配置终端模拟器和编辑器

**重要提示：** 仅仅将字体安装到你的系统（例如通过 `x font install` 命令），并不意味着你的终端模拟器或代码编辑器会自动使用它！你还需要手动配置这些应用程序，告诉它们使用你新安装的字体，特别是 Nerd Font 这种包含特殊符号的字体。

以下是常见终端模拟器和代码编辑器的配置方法示例：

## VS Code 集成终端

1.  在左下角进入 <ruby>设置<rt>Settings</rt></ruby>。
2.  在搜索框中输入 `terminal.integrated.fontFamily`。
3.  将其值设置为你安装的 Nerd Font 名称，例如 `"FriaCode Nerd Font"`。
4.  接着搜索 `terminal.integrated.fontLigatures`，勾选此选项以启用字体连字（如果字体支持）。

或者，添加一项 JSON 配置：

```json{2}
{
  "terminal.integrated.fontFamily": "FiraCode Nerd Font"
}
```

## Windows Terminal (Windows)

1.  打开终端设置，快捷键 <kbd>ctrl</kbd> + <kbd>,</kbd>
2.  选择“默认值” --> 点击修改“外观” --> 在字样栏目选择你想使用的字体 --> 点击“保存”。
    ![terminal_font.win](/image/start/terminal_font.win.1.webp)
2.  在左侧导航栏中，选择你想要配置的 `Profile` (如 `PowerShell`, `CMD`, `WSL`)。
3.  或在左下角进入编辑 `settings.json` 文件（通过 `Settings` 界面左下角的 "Open JSON File" 按钮）：
    ```json{4-6}
    {
      "profiles": {
        "defaults": {
          "font": {
            "face": "FiraCode Nerd Font Mono"
          }
        }
      }
    }
    ```

## iTerm2 (macOS)

1.  打开终端设置，快捷键 <kbd>⌘</kbd> + <kbd>,</kbd>
2.  导航到 `Profiles` -> `Text`
3.  在 `Font` 部分，搜索并选择字体
4.  从列表中选择你安装的 Nerd Font，例如 `Fira Code Nerd Font`
5.  如果字体支持连字（如 Fira Code），勾选 `Use ligatures` 以启用。

![iTerm2-SetupFont](/image/mod/font.2_1.webp)

## Terminal.app (macOS)

1.  打开终端设置，快捷键 <kbd>⌘</kbd> + <kbd>,</kbd>
2.  选择 “描述文件” --> 点击 “更改...” 字体 --> 在字样栏目选择你想使用的字体。
    ![Terminal.app-SetupFont](/image/start/terminal_font.darwin.1.webp)

## Warp (跨平台)

1. 点击右上角头像 -> 选择 “Settings”
2. 搜索配置 “font” -> 选择对应字体

![Warp-SetupFont](/image/mod/font.2_2.webp)

## Alacritty (跨平台)

1.  编辑你的 `alacritty.yml` 配置文件（通常位于 `~/.config/alacritty/alacritty.yml`）。
2.  找到 `font` 部分，修改 `normal`、`bold`、`italic` 的 `family` 为你安装的 Nerd Font 名称。
    ```yaml
    font:
      normal:
        family: FriaCode Nerd Font # 替换为你安装的字体名称
        style: Regular
      bold:
        family: FriaCode Nerd Font
        style: Bold
      italic:
        family: FriaCode Nerd Font
        style: Italic
      size: 14.0 # 字体大小，可根据需要调整
    ```

## Kitty (跨平台)

1.  编辑你的 `kitty.conf` 配置文件（通常位于 `~/.config/kitty/kitty.conf`）。
2.  添加或修改以下行：

    ```properties
    font_family         FriaCode Nerd Font # 替换为你安装的字体名称
    bold_font           auto
    italic_font         auto
    font_size           14.0 # 字体大小，可根据需要调整
    disable_ligatures   never # 启用连字
    ```

## Ghostty (跨平台)

编辑你的 `config` 配置文件（通常位于 `~/.config/ghostty/config`）

```properties{1}
font-family = FriaCode Nerd Font
font-style = Medium
font-size = 18
```

## GNOME Terminal (Linux)

1.  打开 `GNOME Terminal` -> 右键或在导航中选择 -> `Preferences` (或 `首选项`)。
2.  选择你想要配置的 `Profile` (或 `配置文件`)。
3.  在 `Text` (或 `文本`) 选项卡下，勾选 `Custom font` (或 `自定义字体`)。
4.  点击字体选择按钮，然后选择你安装的 Nerd Font。

## Konsole (Linux)

1. 在导航栏中选择 "Settings"，进入设置
2. 在 `Profiles` 中点击 "New" 或 "Edit" 目标配置的 `Profile`
3. 进入配置后选择 "Appearance" -> 点击 Font "Choose..."，然后选择你安装的 Nerd Font。

## Termux (Android)

1. 选择目标字体文件重命名并移动到 `~/.termux/font.ttf`
2. 运行 `termux-reload-settings` 命令进行应用

:::tip
使用 `font` 模块下载字体资源后会检测是否为 Termux 环境进入单选字体交互模式，在 <kbd>Enter</kbd> 完成选择后将自动执行上述操作完成字体启用

```sh
x font
```
:::

## 验证字体是否生效

配置完成后，请务必**重启**你的终端模拟器或代码编辑器。然后，你可以尝试以下方法来验证字体是否正确显示：

*   **显示 Powerline/Oh My Posh/Starship 符号：** 如果你使用了这些工具，观察你的提示符（prompt）是否显示了正确的箭头、分支、锁等特殊符号。这是验证 Nerd Font 图标字符集是否生效的最直接方式。
*   **显示文件类型图标：** 使用 `x yazi` 或 `x eza -l --icons` 命令。如果你的文件管理器或主题（如 `lsd` 或 `eza` 配合 Nerd Font）支持，会显示文件和文件夹的图标。
*   **显示 Emoji：** 尝试在终端中输入一些 Emoji 表情（例如 `😀🚀✨`），看它们是否能正常显示彩色版本。
*   **代码连字：** 如果你安装了支持连字的字体（如 Fira Code），在终端或 VS Code 中输入 `->`、`=>`、`!=`、`===` 等，看它们是否合并成一个更美观的符号。

如果以上验证步骤都成功，恭喜你，你的新字体已经成功在终端和编辑器中生效了！
