<p align="center"><img src="images/banner.png" alt="Pawtam: a little pet that follows your mouse"></p>

<p align="center">
  <a href="https://github.com/iamDarwiin/pawtam/releases/latest"><img src="https://img.shields.io/github/v/release/iamDarwiin/pawtam?label=version&color=7b5bd0" alt="Latest version"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3d7fc1" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/macOS-beta%2C%20Apple%20chip-5c5a72" alt="macOS beta for Apple chips">
  <img src="https://img.shields.io/badge/price-free-2f9e6e" alt="Free">
</p>

<p align="center"><b>English</b> · <a href="#ภาษาไทย">ภาษาไทย</a> · <a href="#中文">中文</a></p>

Pawtam is a small pet that lives on your desktop. It runs after your mouse, plays with its toy, naps when you rest, and cries louder when you turn up the volume. The name comes from *paw* and the Thai word *tam* (ตาม), "to follow".

<p align="center"><img src="images/demo.png" width="760" alt="A Maine Coon runs after the pointer, cries as the volume rises, pushes a ball of yarn and rolls over"></p>

## Download

| | Latest version | File | Works on |
|---|---|---|---|
| **Windows** | <img src="https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fgithub.com%2FiamDarwiin%2Fpawtam%2Freleases%2Flatest%2Fdownload%2FPawtam.txt&search=version%3D(%5B0-9.%5D%2B)&replace=%241&label=version&color=7b5bd0" alt="Latest version for Windows"> | **[Pawtam.exe](https://github.com/iamDarwiin/pawtam/releases/latest/download/Pawtam.exe)** (3 MB) | Windows 10 and 11 |
| **Mac (beta)** | <img src="https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fgithub.com%2FiamDarwiin%2Fpawtam%2Freleases%2Flatest%2Fdownload%2FPawtam-mac.txt&search=version%3D(%5B0-9.%5D%2B)&replace=%241&label=version&color=7b5bd0" alt="Latest version for Mac"> | **[Pawtam-mac.tar.gz](https://github.com/iamDarwiin/pawtam/releases/latest/download/Pawtam-mac.tar.gz)** (47 MB) | Apple chip (M1 or later), macOS 14 or later |

[What is new in each version](https://github.com/iamDarwiin/pawtam/releases)

<details><summary><b>Start it on Windows</b></summary>

1. Open the downloaded `Pawtam.exe` and choose **Install**. It goes into `Program Files`, or a folder you choose, and puts a shortcut on the desktop and in the Start menu. Windows asks for permission once. You can also run it without installing; then it keeps its settings next to itself.
2. Windows may say that it does not know the publisher, because the program carries no paid certificate. If you trust this page, choose **More info**, then **Run anyway**.

</details>
<details><summary><b>Start it on a Mac (beta)</b></summary>

The Mac version is not checked by Apple yet, so macOS refuses to open it at first. Only go on if you trust this page.

1. Download the file, but do not double-click it. ** Check file name should be " Pawtam-mac.tar.gz " **
2. Open **Terminal** and paste this line. It unpacks the app into the Applications folder of your user folder and removes the "downloaded from the internet" mark from Pawtam only:

```sh
mkdir -p ~/Applications; tar -xf "$(ls -t ~/Downloads/Pawtam-mac*.tar* | head -1)" -C ~/Applications && xattr -dr com.apple.quarantine ~/Applications/Pawtam.app; open ~/Applications/Pawtam.app
```

Your pet has an icon in the menu bar. There is no paw pointer on a Mac, because macOS does not let programs change the pointer everywhere.

</details>

## Nine pets

<p align="center"><img src="images/pets.png" width="760" alt="Mali, Mek, Shelby, Suea, Mochi, Long, Somtam, Somo and Tawan"></p>

Each one has its own voice and toy, several sets of colors, and you can pick any color for every part.

## What it does

<p align="center"><img src="images/moves.png" width="760" alt="Walks, plays, rolls, cries, gets dizzy, grooms, naps, stretches, can be picked up, swats"></p>

- **Follows you.** It walks, runs, skids to a stop, and steps aside when it covers what you point at.
- **Plays along.** Click, drag, scroll or shake the mouse and see what happens.
- **Can be picked up.** Put it down anywhere; after ten seconds it comes back to you.
- **Stays out of the way.** It shrinks and moves aside for menus, and hides below the screen edge while a film or game is in full screen. It fades while you type, and in full screen any key makes it vanish.
- **Hears the volume.** Its cry grows from a small white bubble to a large red one, and you can type what it says.
- **Speaks three languages:** English, Thai and Chinese.
- **Updates itself.** Every update is signed, and one that does not start is undone.

| Shortcut | Windows | Mac |
|---|---|---|
| Hide completely, or come back | <kbd>Ctrl</kbd> <kbd>Alt</kbd> <kbd>H</kbd> | <kbd>Control</kbd> <kbd>Option</kbd> <kbd>H</kbd> |
| Stay here, or follow | <kbd>Ctrl</kbd> <kbd>Alt</kbd> <kbd>J</kbd> | <kbd>Control</kbd> <kbd>Option</kbd> <kbd>J</kbd> |
| Open the settings | <kbd>Ctrl</kbd> <kbd>Alt</kbd> <kbd>K</kbd> | <kbd>Control</kbd> <kbd>Option</kbd> <kbd>K</kbd> |

All of them can be changed.

<p align="center"><img src="images/window-windows.png" width="720" alt="The settings window with the pet on its stage"></p>

## Privacy

Pawtam reads where your mouse is and what its buttons do, the system volume, and where windows and menus are. It notices that a key was pressed, so that it can get out of the way, but not which one: it does not read what you type or what is inside a window. It has no accounts, ads or statistics.

It goes online for two things only: to ask GitHub for a new version when it starts and once a day (this can be turned off), and, on Windows, to send a report if you write one yourself. The details are in the program under **About**.

## Questions and problems

On Windows, use **About > Report a problem or idea**. On either system you can also [open an issue](https://github.com/iamDarwiin/pawtam/issues).

<details><summary><b>How do I remove it?</b></summary>

On Windows open **Settings > Apps > Installed apps**, find Pawtam and choose **Uninstall**. If you ran it without installing, turn off opening at start-up, quit it and delete its folder. On a Mac turn off opening at login, quit it and delete `~/Applications/Pawtam.app` and `~/Library/Application Support/Pawtam`.

</details>
<details><summary><b>Is my download the right one?</b></summary>

`Pawtam.txt` and `Pawtam-mac.txt` in each [release](https://github.com/iamDarwiin/pawtam/releases/latest) hold the SHA-256 checksum. Compare it with `Get-FileHash Pawtam.exe` on Windows or `shasum -a 256 Pawtam-mac.tar.gz` on a Mac.

</details>

---

## ภาษาไทย

Pawtam คือสัตว์เลี้ยงตัวเล็กบนหน้าจอ วิ่งตามเมาส์ เล่นของเล่น งีบตอนคุณพัก และร้องดังขึ้นเมื่อคุณเพิ่มเสียง ชื่อมาจาก *paw* (อุ้งเท้า) กับคำว่า *ตาม*

**รุ่นล่าสุด:** <img src="https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fgithub.com%2FiamDarwiin%2Fpawtam%2Freleases%2Flatest%2Fdownload%2FPawtam.txt&search=version%3D(%5B0-9.%5D%2B)&replace=%241&label=Windows&color=7b5bd0" alt="รุ่นล่าสุดของ Windows"> <img src="https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fgithub.com%2FiamDarwiin%2Fpawtam%2Freleases%2Flatest%2Fdownload%2FPawtam-mac.txt&search=version%3D(%5B0-9.%5D%2B)&replace=%241&label=Mac&color=7b5bd0" alt="รุ่นล่าสุดของ Mac"> · [มีอะไรใหม่](https://github.com/iamDarwiin/pawtam/releases)

**โหลด:** [Windows 10 และ 11](https://github.com/iamDarwiin/pawtam/releases/latest/download/Pawtam.exe) · [Mac ชิป Apple, macOS 14 ขึ้นไป (เบต้า)](https://github.com/iamDarwiin/pawtam/releases/latest/download/Pawtam-mac.tar.gz)

- **Windows:** เปิด `Pawtam.exe` แล้วกด **ติดตั้ง** (ลงที่ `Program Files` หรือเลือกโฟลเดอร์เองได้ Windows จะถามสิทธิ์หนึ่งครั้ง) จะมี Shortcut บน Desktop และในเมนู Start ถอนได้ที่ Settings > Apps ถ้า Windows เตือนว่าไม่รู้จักผู้เผยแพร่ และคุณเชื่อถือหน้านี้ ให้กด **More info > Run anyway**
- **Mac:** ยังไม่ผ่านการรับรองของ Apple จึงต้องเปิดครั้งแรกผ่าน Terminal ตามคำสั่งในหัวข้อ *Start it on a Mac* ด้านบน
- มีสัตว์ 9 ตัว: แมว 4 หมา 3 แพนด้าแดง และลูกช้าง เลือกสีเองได้ทุกส่วน
- คลิก ลาก เลื่อนล้อ หรือเขย่าเมาส์เพื่อเล่นด้วยกัน หยิบไปวางที่ไหนก็ได้
- หลบให้เองเมื่อเปิดเมนูหรือดูวิดีโอเต็มจอ และซ่อนทั้งตัวได้ด้วย <kbd>Ctrl</kbd> <kbd>Alt</kbd> <kbd>H</kbd>
- จางหายตอนคุณพิมพ์ และหายไปเมื่อกดแป้นตอนจอเต็ม (ปิดได้)
- พิมพ์คำที่อยากให้ร้องได้เอง แยกกันได้แต่ละตัว
- รู้แค่ว่ามีการกดแป้น แต่ไม่รู้ว่าปุ่มไหน และไม่อ่านสิ่งที่คุณพิมพ์ ไม่มีบัญชี โฆษณา หรือการเก็บสถิติ
- แจ้งปัญหาได้ที่หน้า **เกี่ยวกับ** ในโปรแกรม (Windows) หรือที่ [Issues](https://github.com/iamDarwiin/pawtam/issues)

## 中文

Pawtam 是住在桌面上的小宠物：追着鼠标跑，玩自己的玩具，在您休息时打盹，音量调大时叫得更响。名字来自英语 *paw*（爪子）和泰语 *tam*（跟随）。

**最新版本：** <img src="https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fgithub.com%2FiamDarwiin%2Fpawtam%2Freleases%2Flatest%2Fdownload%2FPawtam.txt&search=version%3D(%5B0-9.%5D%2B)&replace=%241&label=Windows&color=7b5bd0" alt="Windows 最新版本"> <img src="https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fgithub.com%2FiamDarwiin%2Fpawtam%2Freleases%2Flatest%2Fdownload%2FPawtam-mac.txt&search=version%3D(%5B0-9.%5D%2B)&replace=%241&label=Mac&color=7b5bd0" alt="Mac 最新版本"> · [更新内容](https://github.com/iamDarwiin/pawtam/releases)

**下载：** [Windows 10 / 11](https://github.com/iamDarwiin/pawtam/releases/latest/download/Pawtam.exe) · [Mac（Apple 芯片，macOS 14 或更高，测试版）](https://github.com/iamDarwiin/pawtam/releases/latest/download/Pawtam-mac.tar.gz)

- **Windows：** 打开 `Pawtam.exe` 并点击**安装**（默认安装到 `Program Files`，也可自选文件夹，Windows 会请求一次权限），桌面和开始菜单中会出现快捷方式，可在 设置 > 应用 中卸载。若 Windows 提示未知发布者，而您信任本页面，请选择 **更多信息 > 仍要运行**。
- **Mac：** 尚未经过 Apple 公证，首次打开请使用上方 *Start it on a Mac* 中的终端命令。
- 九只宠物：四只猫、三只狗、一只小熊猫和一头小象，每个部位都可自选颜色。
- 打开菜单或全屏观看时会自动让开。它不会读取您输入的内容，也没有账号、广告或统计。

---

Made by Arwin. Free to use at home and at work; see [LICENSE.txt](LICENSE.txt). All sounds are CC0; see [CREDITS.txt](CREDITS.txt). Windows is a trademark of Microsoft; Mac and macOS are trademarks of Apple Inc. Pawtam is not affiliated with either.
