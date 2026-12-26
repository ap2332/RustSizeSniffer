<h1><img src="assets/logo.svg" alt="RustSizeSniffer" width="500"></h1>

**English** · [繁體中文（台灣）](README.zh-TW.md) · [简体中文（中国）](README.zh-CN.md) · [Español](README.es.md) · [Deutsch](README.de.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Português (Brasil)](README.pt-BR.md) · [Русский](README.ru.md) · [Italiano](README.it.md) · [العربية](README.ar.md) · [Bahasa Indonesia](README.id.md) · [Tiếng Việt](README.vi.md) · [Türkçe](README.tr.md)

RustSizeSniffer is a lightweight, portable Windows application. It shows the contents of a drive or folder in interactive charts. You do not need to install it.

[**Download RustSizeSniffer 1.1.7 (Windows x64)**](https://github.com/ap2332/RustSizeSniffer/releases/download/v1.1.7/RustSizeSniffer-1.1.7.exe)

## ⚠️ If Windows SmartScreen prevents the app from opening

> [!WARNING]
> **Security reminder:** Before you run the application, make sure that the file is from the [official GitHub Releases page](https://github.com/ap2332/RustSizeSniffer/releases/latest).
>
> Select **More info**.
> Select **Run anyway**.
>
> The application has no digital signature. I cannot pay the annual code-signing fee of approximately US$300. Thank you for your support.

| Treemap | Sunburst |
| :---: | :---: |
| [![Treemap](assets/treemap.png)](assets/treemap.png) | [![Sunburst](assets/sunburst.png)](assets/sunburst.png) |

If the application has sufficient access, a full NTFS drive scan uses the Master File Table (MFT). Other scans use directory traversal automatically.

> [!TIP]
> A scan with administrator permissions can save approximately 3 seconds.

In [separate tests on the same drive](BENCHMARK.md), RustSizeSniffer finished an MFT scan as administrator in 2.151 s. With standard permissions, SpaceSniffer reported an error after about 230.6 s without finishing. The time before the error was **at least 100×** the MFT scan time.

## Quick start

Use the first menu on the toolbar to switch between 15 languages. If the application supports your Windows display language, it uses that language at startup. It saves your language selection.

1. Open `RustSizeSniffer-1.1.7.exe`.
2. Click **Select scan location…** on the toolbar.
3. Select a drive or folder.
4. Click **Scan**.

## Reading the charts

Rectangles in warm colors show folders. Blue rectangles show files. The larger the rectangle, the larger the logical size of the item.

Choose **Sunburst** to see each folder level as a ring. The angle shows its share of the displayed total. Move the pointer over a sector to see its details. Double-click a folder to move its sector to the center. The sector keeps its color while the surrounding rings show the contents of the folder. Click the center to go back.

The path menu shows one folder name per level, from the scan root to the current folder. Select a level to go back.

**Root** returns to the scan location. When the filter is active, it hides free and unread space. **Square root** scales rectangle areas and sector angles by the square root of each item’s size. This makes smaller items easier to see. The sizes and percentages do not change.

| Action | Result |
| --- | --- |
| Single-click a folder | Selects the folder immediately. Expands it in place after 0.3 seconds. The previously expanded branch collapses when you switch to another branch. |
| Double-click a folder | Zooms into the folder. Use **Up** or the path menu to go back. |
| **−** / **+** | Adjusts the depth shown across the whole treemap. The default is level 3. |
| Filter by name | Filters the items at the current level. |
| Right-click an item | You can locate the item in File Explorer or copy its full path. You can also confirm a move to the Recycle Bin. |

Use **Show free space** to show or hide free and unread space. In the sunburst, these sectors stop at the global depth even if you expand a branch farther. Select **Filter** to open a full-width second row. Press Enter to close the filter row. Click × to clear the filter. **About & licenses** is at the bottom right. When unread space reaches the display threshold, the application shows its estimated size. The scan itself is read-only.

## Build from source

On Windows, install **Rust 1.85.1 or later**.

Install the matching Windows x64 toolchain.

Run these commands in the repository root:

```powershell
cargo build --locked --release
cargo test --locked --release
```

The build creates the executable at `target/release/rustsizesniffer.exe`. For a GNU target, also install a compatible MinGW-w64 assembler.

## About the project

SpaceSniffer and TDP x-Ray Lite were the sources of inspiration for the interface. AI generated most of the code.

[Full user guide](使用說明.txt) · [MIT-0](LICENSE-mit-0.md) OR [0BSD](LICENSE-0bsd.md) · [Third-party notices](THIRD-PARTY-NOTICES.txt) · [BBH Bartle, Google Sans & Noto Sans (OFL)](fonts/README.md)

The original project material is licensed under your choice of [MIT-0](LICENSE-mit-0.md) OR [0BSD](LICENSE-0bsd.md).

This dual license applies only to original material that https://github.com/ap2332 has the right to license. Third-party code, data, assets, and notices retain their existing terms.
