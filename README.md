# Swash

A small basketball game that lives on your desktop. Summon it for a quick work break, take a few shots, and get back to work. Put it away and it waits as a little glass capsule at the edge of your screen.

*Swash used to be called Gesture Hoops. Installed copies update themselves to the new name.*

<p>
  <a href="https://github.com/ljzhou-11/gesture-hoops-releases/releases/latest/download/Gesture-Hoops-Setup.exe"><b>⬇ Download for Windows</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/ljzhou-11/gesture-hoops-releases/releases/latest/download/Gesture-Hoops-Mac.dmg"><b>⬇ Download for Mac</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/ljzhou-11/gesture-hoops-releases/releases">All versions</a>
</p>

- **Windows**: Windows 10 / 11, 64-bit.
- **Mac**: Apple silicon or Intel, macOS 11 or later. On macOS 26, the frame uses the system's Liquid Glass.

## Installing on Windows

1. Download `Gesture-Hoops-Setup.exe` and open it. (The download keeps its old name so existing links still work. It installs Swash.)
2. Windows may show **"Windows protected your PC"**. The installer isn't code-signed yet, so Windows doesn't recognize it. Click **More info**, then **Run anyway**.
3. The game appears on your screen, and its icon sits in the system tray.

## Installing on Mac

1. Download `Gesture-Hoops-Mac.dmg`, open it, and drag **Swash** into **Applications**.
2. Open it from Applications. The app isn't notarized by Apple yet, so the first time macOS says it can't verify the app. Click **Done**.
3. Open **System Settings → Privacy & Security**, scroll down, and click **Open Anyway** next to Swash. Confirm with your password. You only do this once.
4. The game appears on your screen, and its icon sits in the menu bar.

If macOS says the app **"is damaged and can't be opened"**, open Terminal, run the line below, then open the app again:

```
xattr -cr /Applications/Swash.app
```

## Updates

Both the Windows and the Mac app update themselves. When a new version is ready, it installs quietly while you aren't playing. You can also install it right away from the update item in the tray or menu bar menu.

On a Mac that had Gesture Hoops, the update keeps the old name in Applications (Gesture Hoops.app). Install Swash from the download above if you'd like the new name there too.

---

## 中文说明

Swash（原来叫 Gesture Hoops）是一个放在桌面上的投篮小游戏，工作间隙叫出来投几个球。收起来以后，它会变成屏幕边上的一个小玻璃胶囊，等你下次再点开。

[**⬇ 下载 Windows 版**](https://github.com/ljzhou-11/gesture-hoops-releases/releases/latest/download/Gesture-Hoops-Setup.exe)　　[**⬇ 下载 Mac 版**](https://github.com/ljzhou-11/gesture-hoops-releases/releases/latest/download/Gesture-Hoops-Mac.dmg)

下载的文件名还叫 Gesture-Hoops，这样以前的链接都能用，装上的就是 Swash。

**Windows**：如果弹出「Windows 已保护你的电脑」，点「更多信息」，再点「仍要运行」。

**Mac**（苹果芯片和 Intel 都可以，需要 macOS 11 或更新）：
1. 打开 dmg，把 Swash 拖进「应用程序」。
2. 第一次打开时，Mac 会提示无法验证这个 app，点「完成」。
3. 到「系统设置 → 隐私与安全性」，往下翻，在 Swash 旁边点「仍要打开」，输入开机密码确认。只需要做这一次。

**更新**：Windows 版和 Mac 版装好以后都会自己更新，等你不玩的时候悄悄装上；也可以在托盘或菜单栏的菜单里马上更新。已经装了 Gesture Hoops 的 Mac，更新后「应用程序」里的名字还是 Gesture Hoops.app，想换成新名字就从上面重新下载安装一次。

---

This repository only hosts the installers. The game's source code is private.
