---
url: /mod/termux/say.md
---
# x termux say

调用系统语音引擎朗读指定文本。

## 例子

朗读输入的文本内容

```sh
x termux say <read content>
```

使用2倍速朗读输入的文本内容

```sh
x termux say -r 2 <read content>
```

指定使用媒体音频流输出朗读声音

```sh
x termux say -s MUSIC <read content>
```

## 使用

```sh
x termux say
```