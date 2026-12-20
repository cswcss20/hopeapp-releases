![Hope 總覽 / 总览](screenshots/overview.png)

# Hope

[繁體中文](#繁體中文) | [简体中文](#简体中文)

## 繁體中文

**跨平台插件化內容客戶端 — 一個應用看影視、追短劇、讀漫畫與小說、看圖片與直播**

Hope 支援 Windows、Android、iOS 與 macOS，可透過模組擴展內容來源，收藏、追劇與播放記錄可跨設備同步。

本倉庫是 Hope 的**安裝包發布頁**：僅存放各平台安裝包、使用說明、宣傳圖與更新記錄，**不包含任何原始碼**。

> 所有宣傳圖均採用演示數據，僅作界面與功能示意。

### 一覽

| 核心特性 | 亮點 |
| --- | --- |
| **多平台播放** | AVPlayer / ExoPlayer / mpv 多內核，失敗自動切換；支援 AirPlay 投放與畫中畫 |
| **模組擴展** | 模組商店一鍵安裝與更新，分類、篩選、搜尋與同名查找 |
| **追劇同步** | 收藏、追劇、歷史與設定跨設備同步，換設備也能接著看 |
| **漫畫與圖片** | 漫畫閱讀器與圖片查看器，支援縮放、縮略圖與連續閱讀 |
| **多類型內容** | 影視、短劇、動漫、漫畫、小說、圖片與直播 |

![Hope 核心功能](screenshots/features.png)

### 核心亮點

#### 1. 多內核播放與投放

iOS 與 macOS 使用 AVPlayer、Android 使用 ExoPlayer，並保留 mpv 作為後備內核；播放失敗時自動切換。支援 AirPlay 投放到 Apple TV 與畫中畫播放。

#### 2. 模組商店

在應用內瀏覽模組商店，一鍵安裝與更新模組，按分類與篩選查找內容，也可跨模組查找同名作品。

![Hope 模組與同步](screenshots/modules-sync.png)

#### 3. 跨設備同步

登入後，收藏、追劇、播放記錄與設定可在手機、平板與電腦之間同步。

#### 4. 漫畫、小說與圖片

內置漫畫閱讀器、小說閱讀與圖片查看器，支援連續閱讀、縮放與縮略圖定位。

### 下載

前往 [Releases](https://github.com/cswcss20/hopeapp-releases/releases) 下載最新版本：

| 平台 | 檔案 |
| --- | --- |
| Windows | `hopeapp-<版本>-windows-x64-setup.exe`（安裝包）或 `hopeapp-<版本>-windows-x64.zip`（免安裝） |
| Android | `hopeapp-<版本>-arm64-v8a.apk`（多數手機）／`armeabi-v7a`（舊設備）／`x86_64`（模擬器） |
| iOS | `hopeapp-<版本>-ios-unsigned.ipa`（未簽名，需自簽安裝） |
| macOS | `hopeapp-<版本>-macos-universal.dmg` |

### 安裝與更新

- **Windows**：下載安裝包安裝覆蓋舊版，或解壓 zip 直接運行。
- **Android**：下載 APK 安裝覆蓋舊版。
- **iOS**：下載 IPA 後用 Sideloadly / AltStore / SideStore 以自己的 Apple ID 重簽安裝覆蓋舊版；也可以將更新源 `https://sync.happyav.eu.org/altstore.json` 加入 AltStore 或 SideStore，之後在其中直接更新。免費 Apple ID 簽名有效期為 7 天，到期需重新簽名。首次 AirPlay 投放請允許「本地網絡」權限。
- **macOS**：下載 DMG，拖入應用程式檔案夾覆蓋舊版。

### 本倉庫約定

- 只發布安裝包：git 樹僅包含 `README.md` 與 `screenshots/` 下的宣傳圖，各版本二進制全部位於 GitHub Releases 資產中，原始碼不公開。
- iOS 包為未簽名 IPA，不含真實團隊 ID、描述文件或設備 UDID。
- 宣傳圖採用演示數據，不含真實站點捆綁資源。
- 版本命名：tag 為 `v<版本>`，資產為 `hopeapp-<版本>-<平台>`。

### 反饋與交流

- Telegram 頻道：[@hopeapppost](https://t.me/hopeapppost)
- Telegram 群組：[@hopeallchat](https://t.me/hopeallchat)

---

## 简体中文

**跨平台插件化内容客户端 — 一个应用看影视、追短剧、读漫画与小说、看图片与直播**

Hope 支持 Windows、Android、iOS 与 macOS，可通过模组扩展内容来源，收藏、追剧与播放记录可跨设备同步。

本仓是 Hope 的**安装包发布页**：仅存放各平台安装包、使用说明、宣传图与更新记录，**不包含任何源码**。

> 所有宣传图均采用演示数据，仅作界面与功能示意。

### 一览

| 核心特性 | 亮点 |
| --- | --- |
| **多平台播放** | AVPlayer / ExoPlayer / mpv 多内核，失败自动切换；支持 AirPlay 投放与画中画 |
| **模组扩展** | 模组商店一键安装与更新，分类、筛选、搜索与同名查找 |
| **追剧同步** | 收藏、追剧、历史与设置跨设备同步，换设备也能接着看 |
| **漫画与图片** | 漫画阅读器与图片查看器，支持缩放、缩略图与连续阅读 |
| **多类型内容** | 影视、短剧、动漫、漫画、小说、图片与直播 |

![Hope 核心功能](screenshots/features.png)

### 核心亮点

#### 1. 多内核播放与投放

iOS 与 macOS 使用 AVPlayer、Android 使用 ExoPlayer，并保留 mpv 作为后备内核；播放失败时自动切换。支持 AirPlay 投放到 Apple TV 与画中画播放。

#### 2. 模组商店

在应用内浏览模组商店，一键安装与更新模组，按分类与筛选查找内容，也可跨模组查找同名作品。

![Hope 模组与同步](screenshots/modules-sync.png)

#### 3. 跨设备同步

登录后，收藏、追剧、播放记录与设置可在手机、平板与电脑之间同步。

#### 4. 漫画、小说与图片

内置漫画阅读器、小说阅读与图片查看器，支持连续阅读、缩放与缩略图定位。

### 下载

前往 [Releases](https://github.com/cswcss20/hopeapp-releases/releases) 下载最新版本：

| 平台 | 文件 |
| --- | --- |
| Windows | `hopeapp-<版本>-windows-x64-setup.exe`（安装包）或 `hopeapp-<版本>-windows-x64.zip`（免安装） |
| Android | `hopeapp-<版本>-arm64-v8a.apk`（多数手机）／`armeabi-v7a`（旧设备）／`x86_64`（模拟器） |
| iOS | `hopeapp-<版本>-ios-unsigned.ipa`（未签名，需自签安装） |
| macOS | `hopeapp-<版本>-macos-universal.dmg` |

### 安装与更新

- **Windows**：下载安装包安装覆盖旧版，或解压 zip 直接运行。
- **Android**：下载 APK 安装覆盖旧版。
- **iOS**：下载 IPA 后用 Sideloadly / AltStore / SideStore 以自己的 Apple ID 重签安装覆盖旧版；也可以将更新源 `https://sync.happyav.eu.org/altstore.json` 加入 AltStore 或 SideStore，之后在其中直接更新。免费 Apple ID 签名有效期为 7 天，到期需重新签名。首次 AirPlay 投放请允许「本地网络」权限。
- **macOS**：下载 DMG，拖入应用程序文件夹覆盖旧版。

### 本仓约定

- 只发布安装包：git 树仅包含 `README.md` 与 `screenshots/` 下的宣传图，各版本二进制全部位于 GitHub Releases 资产中，源码不公开。
- iOS 包为未签名 IPA，不含真实团队 ID、描述文件或设备 UDID。
- 宣传图采用演示数据，不含真实站点捆绑资源。
- 版本命名：tag 为 `v<版本>`，资产为 `hopeapp-<版本>-<平台>`。

### 反馈与交流

- Telegram 频道：[@hopeapppost](https://t.me/hopeapppost)
- Telegram 群组：[@hopeallchat](https://t.me/hopeallchat)
