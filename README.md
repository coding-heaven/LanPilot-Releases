# LanPilot

局域网远程控制 + 传文件。没有服务器，没有账号。控制和传文件只走内网；只有自动更新会连 GitHub 查新版，可以关掉。

**[下载最新版](../../releases/latest)**

| 文件 | 用途 |
|---|---|
| `LanPilot.exe` | Windows 10/11，一个文件，全部在内 |
| `LanPilot-*.dmg` | Mac（苹果芯片和 Intel，macOS 12.3 以上） |
| `update.json`、`update.sig` | 自动更新用，不用下载 |

![LanPilot](cloud.png)

Windows 可能提示“未知发布者”，因为程序没有买签名证书。Mac 第一次打开会被拦下，到“系统设置 → 隐私与安全性”点“仍要打开”。

## 自动更新

Windows 上的 LanPilot 每天查一次新版。更新文件要通过数字签名和 SHA-256 核对，才会换上。有人在控制、或你正在用窗口时不会更新。Mac 只提醒，不自动换。

## 里面带的其他软件

| 软件 | 许可 | 源码 |
|---|---|---|
| [LocalSend CLI](https://github.com/localsend/localsend) 1.19.1 | Apache-2.0 | https://github.com/localsend/localsend/tree/v1.19.1 |
| [usbipd-win](https://github.com/dorssel/usbipd-win) 5.3.0（原安装包，未改动） | GPL-3.0 | https://github.com/dorssel/usbipd-win/tree/v5.3.0 |
| [usbip-win2](https://github.com/vadimgrn/usbip-win2) 0.9.8.1 | BSD-2-Clause | https://github.com/vadimgrn/usbip-win2 |
| [OpenH264](https://github.com/cisco/openh264) | BSD-2-Clause | https://github.com/cisco/openh264 |

许可全文在 [licenses](licenses)。
