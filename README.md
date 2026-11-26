# Gesture Hoops

A small basketball game that lives on your desktop. Summon it for a quick work break, take a few shots, and get back to work.

<p>
  <a href="https://github.com/ljzhou-11/gesture-hoops-releases/releases/latest/download/Gesture-Hoops-Setup.exe"><b>⬇ Download for Windows</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/ljzhou-11/gesture-hoops-releases/releases/latest/download/Gesture-Hoops-Mac.dmg"><b>⬇ Download for Mac</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/ljzhou-11/gesture-hoops-releases/releases">All versions</a>
</p>

- **Windows**: Windows 10 / 11, 64-bit.
- **Mac**: Apple silicon (M1 or later), macOS 11 or later. On macOS 26, the frame uses the system's Liquid Glass.

## Installing on Windows

1. Download `Gesture-Hoops-Setup.exe` and open it.
2. Windows may show **"Windows protected your PC"**. The installer isn't code-signed yet, so Windows doesn't recognize it. Click **More info**, then **Run anyway**.
3. The game appears on your screen, and its icon sits in the system tray.

The Windows app updates itself. When a new version is ready, it installs quietly while you aren't playing. You can also install it right away from the update item in the tray menu.

## Installing on Mac

1. Download `Gesture-Hoops-Mac.dmg`, open it, and drag **Gesture Hoops** into **Applications**.
2. Open it from Applications. The app isn't notarized by Apple yet, so the first time macOS says it can't verify the app. Click **Done**.
3. Open **System Settings → Privacy & Security**, scroll down, and click **Open Anyway** next to Gesture Hoops. Confirm with your password. You only do this once.
4. The game appears on your screen, and a basketball icon sits in the menu bar.

If macOS says the app **"is damaged and can't be opened"**, open Terminal, run the line below, then open the app again:

```
xattr -cr "/Applications/Gesture Hoops.app"
```

The Mac app doesn't update itself yet. Download the new version from this page when one comes out.

---

## 中文说明

一个放在桌面上的投篮小游戏，工作间隙叫出来投几个球。

[**⬇ 下载 Windows 版**](https://github.com/ljzhou-11/gesture-hoops-releases/releases/latest/download/Gesture-Hoops-Setup.exe)　　[**⬇ 下载 Mac 版**](https://github.com/ljzhou-11/gesture-hoops-releases/releases/latest/download/Gesture-Hoops-Mac.dmg)

**Windows**：如果弹出「Windows 已保护你的电脑」，点「更多信息」，再点「仍要运行」。装好以后，app 会自己更新。

**Mac**（需要 M1 或更新的苹果芯片）：
1. 打开 dmg，把 Gesture Hoops 拖进「应用程序」。
2. 第一次打开时，Mac 会提示无法验证这个 app，点「完成」。
3. 到「系统设置 → 隐私与安全性」，往下翻，在 Gesture Hoops 旁边点「仍要打开」，输入开机密码确认。只需要做这一次。

Mac 版暂时不会自己更新，有新版本时要回这里重新下载。

---

This repository only hosts the installers. The game's source code is private.
