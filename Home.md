>[!IMPORTANT]
>**此文档由AI编写！**

>[!TIP]  
>最后更新: 2026-07-30  
>版本: https://github.com/123panNextGen/123pan/commit/db13ecc41a7e67398ec892ab9ee842846894fce7

---

# 目录

1. [项目简介](#项目简介)
2. [技术栈](#技术栈)
3. [项目结构](#项目结构)
4. [系统架构](#系统架构)
5. [核心模块说明](#核心模块说明)
   - [入口模块 `123pan.py`](#入口模块-123panpy)
   - [API 层 — `NetSession`](#api-层--netsession)
   - [数据模型 — `model.py`](#数据模型---modelpy)
   - [门面层 — `Pan123`](#门面层--pan123)
   - [认证服务 — `AuthService`](#认证服务--authservice)
   - [文件服务 — `FileService`](#文件服务--fileservice)
   - [下载服务 — `DownloadService`](#下载服务--downloadservice)
   - [上传服务 — `UploadService`](#上传服务--uploadservice)
   - [分享服务 — `ShareService`](#分享服务--shareservice)
   - [凭据加密 — `credential.py`](#凭据加密--credentialpy)
   - [速度限制器 — `speed_limiter.py`](#速度限制器--speed_limiterpy)
   - [配置管理 — `ConfigManager`](#配置管理--configmanager)
   - [日志系统 — `log.py`](#日志系统---logpy)
   - [文件列表缓存 — `file_list_db.py`](#文件列表缓存---file_list_dbpy)
   - [国际化 — `i18n.py`](#国际化---i18npy)
   - [工具函数 — `utils.py`](#工具函数---utilspy)
   - [设备伪装数据 — `devices.py`](#设备伪装数据---devicespy)
   - [后台任务 — `file_tasks.py` / `transfer_tasks.py` / `signals.py`](#后台任务--file_taskspy--transfer_taskspy--signalspy)
   - [视图层](#视图层)
     - [主窗口 — `MainWindow`](#主窗口--mainwindow)
     - [登录窗口 — `LoginDialog`](#登录窗口--logindialog)
     - [文件浏览界面 — `FileInterface`](#文件浏览界面--fileinterface)
     - [传输管理界面 — `TransferInterface`](#传输管理界面--transferinterface)
     - [云盘界面 — `CloudInterface`](#云盘界面--cloudinterface)
     - [设置界面 — `SettingInterface`](#设置界面--settinginterface)
     - [分享管理界面 — `ShareInterface`](#分享管理界面--shareinterface)
     - [回收站界面 — `TrashInterface`](#回收站界面--trashinterface)
     - [文件预览系统 — `preview/`](#文件预览系统--preview)
6. [核心业务流程](#核心业务流程)
   - [启动与自动登录流程](#启动与自动登录流程)
   - [文件下载流程](#文件下载流程)
   - [文件上传流程](#文件上传流程)
   - [文件浏览流程](#文件浏览流程)
7. [API 文档](#api-文档)
8. [数据模型](#数据模型)
9. [配置说明](#配置说明)
10. [本地开发环境搭建](#本地开发环境搭建)
11. [构建与发布](#构建与发布)
12. [测试指南](#测试指南)
13. [调试指南](#调试指南)
14. [开发规范](#开发规范)
15. [常见问题 FAQ](#常见问题-faq)
16. [性能与安全](#性能与安全)
17. [未来改进方向](#未来改进方向)
18. [附录](#附录)

---

# 项目简介

## 项目背景

123 云盘官方 PC 客户端对非会员用户实施每日 1GB 自用流量限制。123pan 项目通过**模拟安卓客户端协议**，伪装设备指纹和请求头，绕过服务端对 PC 端的流量限制，实现无限制的文件下载。

## 项目目标

- 提供不受流量限制的 123 云盘文件管理客户端
- 支持多线程分片下载，最大化带宽利用率
- 提供与官方客户端一致甚至更好的用户体验
- 跨平台支持（Windows / Linux）

## 核心功能

| 功能 | 说明 |
|------|------|
| 文件浏览 | 文件夹树、文件列表、面包屑导航、排序、搜索过滤、拖拽上传 |
| 文件管理 | 新建文件夹、重命名、删除、恢复、批量删除 |
| 上传/下载 | 多线程分片下载、流式上传、暂停/恢复/取消、并发控制 |
| 传输管理 | 上传/下载任务队列、速度限制、进度条 |
| 分享管理 | 免费/付费分享列表、复制链接/密码、删除分享 |
| 回收站 | 查看、恢复、永久删除 |
| 文件预览 | 图片/视频/音频/文本/PDF 在线预览 |
| 多账号 | 多账户保存与切换 |
| 安全存储 | AES-256-GCM 加密存储密码 |
| 速度限制 | 令牌桶算法实现下载/上传限速 |
| 代理支持 | HTTP / SOCKS5 代理 |
| 主题切换 | 亮色/暗色主题自动跟随系统 |
| 国际化 | 中文/英文界面切换 |

## 主要特点

- **绕过流量限制**：下载 URL 通过 web-pro2 代理重写，绕过流量检测
- **多线程下载**：支持 4-16 线程分片下载，自动检测服务器 Range 支持
- **连接韧性**：单线程/多线程下载均支持自动重试，处理 JSON 重定向、CDN 连接中断
- **传输控制**：上传/下载任务支持暂停、恢复、取消操作，支持并发数控制
- **本地缓存**：文件列表本地 SQLite 缓存，30 分钟 TTL，大幅减少 API 请求
- **设备指纹伪装**：内置大量真实 Android 设备型号和系统版本，随机选取
- **零配置**：首次运行自动创建配置目录 `~/.config/123pan/`
- **国际化**：支持中文/英文界面切换

---

# 技术栈

| 类型 | 技术 | 用途 |
|------|------|------|
| 编程语言 | Python ≥3.12 | 核心语言 |
| GUI 框架 | PyQt6 ≥6.10 | 桌面界面 |
| UI 组件库 | PyQt6-Fluent-Widgets ≥1.11 | Fluent Design 风格组件 |
| HTTP 客户端 | Requests ≥2.32 | HTTP 通信 |
| 加密 | Cryptography ≥49.0 | AES-256-GCM 凭据加密 |
| 压缩 | Zstandard ≥0.25 | zstd 解压支持 |
| SQL 缓存 | JSON | 文件列表本地缓存 |
| 构建工具 | Nuitka ≥4.1 | 打包为独立可执行文件 |
| 包管理 | uv | 依赖管理与虚拟环境 |
| 测试 | Pytest ≥8.0 | 单元测试和集成测试 |
| Mock | responses ≥0.25 | HTTP Mock |
| 代码检查 | Pylint ≥4.0, Mypy ≥1.19 | 静态分析 |
| 格式化 | Black | 代码格式化 |

---

# 项目结构

```text
123pan/
├── pyproject.toml              # 项目元数据与依赖声明
├── README.md                   # 项目介绍
├── AGENTS.md                   # AI 编码规范
├── CONTRIBUTING.md             # 贡献指南
├── CODE_OF_CONDUCT.md          # 行为准则
├── SECURITY.md                 # 安全策略
├── LICENSE                     # Apache 2.0
├── TODO.md                     # 待办事项
├── WIKI.md                     # 本文档
├── doc/                        # 文档资源（截图等）
├── script/                     # 构建&检查脚本
│   ├── build.sh                # Nuitka 打包脚本
│   ├── lint.sh                 # Pylint 检查脚本
│   └── mypy.sh                 # Mypy 类型检查脚本
├── src/                        # 源代码
│   ├── 123pan.py               # 应用入口
│   ├── 123pan.pro              # Qt 资源项目文件
│   └── app/
│       ├── __init__.py
│       ├── api/                 # HTTP API 层
│       │   ├── session.py      # NetSession — HTTP 会话
│       │   └── model.py        # 数据模型（dataclass）
│       ├── common/             # 公共基础设施
│       │   ├── api.py          # Pan123 — 门面类
│       │   ├── config.py       # ConfigManager — 配置管理
│       │   ├── credential.py   # AES-256-GCM 凭据加密
│       │   ├── speed_limiter.py # 令牌桶速度限制器
│       │   ├── const.py        # 常量定义
│       │   ├── log.py          # 日志系统
│       │   ├── resource.py     # Qt 资源编译文件
│       │   ├── style_sheet.py  # QSS 样式表管理
│       │   ├── i18n.py         # 国际化翻译管理器
│       │   ├── utils.py        # 工具函数
│       │   └── file_list_db.py # 文件列表本地 SQLite 缓存
│       ├── data/               # 静态数据
│       │   └── devices.py      # 设备伪装数据
│       ├── preview/            # 文件预览系统
│       │   ├── preview_manager.py  # 预览器映射工厂
│       │   ├── preview_dialog.py   # 预览对话框（下载→预览）
│       │   ├── image_preview.py    # 图片预览
│       │   ├── video_preview.py    # 视频预览
│       │   ├── audio_preview.py    # 音频预览
│       │   ├── text_preview.py     # 文本预览
│       │   └── pdf_preview.py      # PDF 预览
│       ├── resource/           # Qt 静态资源
│       │   ├── resource.qrc    # 资源描述文件
│       │   ├── i18n/
│       │   │   ├── zh_CN.json  # 中文翻译
│       │   │   └── en_US.json  # 英文翻译
│       │   └── qss/
│       │       ├── dark/       # 暗色主题 QSS
│       │       └── light/      # 亮色主题 QSS
│       ├── service/            # 业务逻辑层
│       │   ├── auth_service.py      # 认证服务
│       │   ├── file_service.py      # 文件操作服务
│       │   ├── download_service.py  # 下载服务
│       │   ├── upload_service.py    # 上传服务
│       │   └── share_service.py     # 分享管理服务
│       ├── tasks/              # 后台任务
│       │   ├── file_tasks.py   # QRunnable 文件操作任务
│       │   ├── transfer_tasks.py # QThread 传输任务（上传/下载线程）
│       │   └── signals.py      # Qt 信号定义
│       └── view/               # 视图层
│           ├── main_window.py       # 主窗口
│           ├── login_window.py      # 登录对话框
│           ├── file_interface.py    # 文件浏览界面
│           ├── transfer_interface.py # 传输管理界面
│           ├── cloud_interface.py   # 云盘/账户信息界面
│           ├── setting_interface.py # 设置界面
│           ├── share_interface.py   # 分享管理界面
│           ├── trash_interface.py   # 回收站界面
│           └── dialogs.py           # 通用输入对话框
└── tests/                      # 测试
    ├── conftest.py             # Pytest fixtures
    ├── unit/                   # 单元测试
    │   ├── test_api_utils.py
    │   ├── test_config.py
    │   ├── test_credential.py
    │   ├── test_model.py
    │   └── test_speed_limiter.py
    └── integration/            # 集成测试
        └── test_session.py
```

### 各目录职责说明

| 目录 | 职责 | 关键约束 |
|------|------|----------|
| `api/` | HTTP 请求封装与数据模型定义。**无业务逻辑** | 不依赖 Qt 模块 |
| `common/` | 跨模块共享的基础设施：门面、配置、加密、日志、限速器、国际化、缓存等 | `Pan123` 仅做转发，不含业务逻辑 |
| `service/` | 业务逻辑编排层，处理文件操作、认证、下载/上传/分享流程 | **不 import Qt 模块** |
| `tasks/` | `QRunnable` 后台任务类 + `QThread` 传输线程 + Qt 信号定义 | 所有耗时操作通过此层异步执行 |
| `view/` | PyQt6 界面组件 | **禁止直接访问 `NetSession`**，必须通过 `Pan123` 或 Service |
| `preview/` | 文件预览系统（图片/视频/音频/文本/PDF） | 独立于主界面，通过 PreviewDialog 调用 |
| `data/` | 静态参考数据（设备伪装列表） | 只读数据 |
| `resource/` | Qt 静态资源（QSS 样式表、i18n 翻译文件） | |

---

# 系统架构

## 架构图

```mermaid
graph TD
    subgraph "View Layer (PyQt6 + qfluentwidgets)"
        MW[MainWindow 主窗口]
        LI[LoginDialog 登录]
        FI[FileInterface 文件浏览]
        TI[TransferInterface 传输管理]
        SI[SettingInterface 设置]
        CI[CloudInterface 云盘信息]
        SHI[ShareInterface 分享管理]
        TRI[TrashInterface 回收站]
        PD[PreviewDialog 文件预览]
    end

    subgraph "Tasks Layer (QRunnable + QThread)"
        LT[LoadListTask]
        CFT[CreateFolderTask]
        DFT[DeleteFileTask]
        RFT[RenameFileTask]
        BDT[BatchDeleteTask]
        UT[UploadThread]
        DT[DownloadThread]
    end

    subgraph "Facade Layer"
        P123[Pan123 门面类]
    end

    subgraph "Service Layer"
        AS[AuthService 认证]
        FS[FileService 文件操作]
        DS[DownloadService 下载]
        US[UploadService 上传]
        SS[ShareService 分享]
    end

    subgraph "Infrastructure"
        NS[NetSession HTTP 会话]
        CM[ConfigManager 配置]
        CR[Credential AES-256-GCM]
        SL[SpeedLimiter 令牌桶]
        LG[Log 日志系统]
        DB[FileListDB SQLite 缓存]
        I18N[TranslationManager 国际化]
    end

    subgraph "External"
        API[123pan API Server]
        CDN[CDN / S3 存储]
    end

    MW --> FI
    MW --> TI
    MW --> SI
    MW --> CI
    MW --> SHI
    MW --> TRI
    MW --> LI

    FI --> LT
    FI --> CFT
    FI --> DFT
    FI --> RFT
    FI --> BDT
    FI --> PD
    TI --> UT
    TI --> DT

    FI --> P123
    TI --> P123
    SHI --> P123
    TRI --> P123

    P123 --> AS
    P123 --> FS
    P123 --> DS
    P123 --> US
    P123 --> SS

    AS --> NS
    FS --> NS
    FS --> DB
    DS --> NS
    US --> NS
    SS --> NS

    NS --> API
    NS --> CDN

    P123 --> CM
    AS --> CM
    CM --> CR
    CM --> DB

    DS --> SL
    US --> SL
```

## 请求生命周期

```mermaid
sequenceDiagram
    participant User
    participant View as View (FileInterface)
    participant Task as Task (QRunnable)
    participant Facade as Pan123
    participant Service as FileService
    participant Session as NetSession
    participant Server as 123pan API

    User->>View: 双击文件夹
    View->>Task: 提交 LoadListTask
    Task->>Facade: get_dir_by_id(dir_id)
    Facade->>Service: get_dir_by_id(dir_id)
    Service->>Session: get_file_list(file_id)
    Session->>Server: GET /api/file/list/new?parentFileId=...
    Server-->>Session: JSON Response
    Session-->>Service: ApiReturnModel{data: FileListResponse}
    Service-->>Facade: (code, items, total, ...)
    Facade-->>Task: items
    Task->>Task: signals.finished.emit(items)
    Task-->>View: __onLoadListFinished
    View->>View: 更新 TableWidget
```

## 数据流

```
用户操作 → View 发出信号 → QRunnable/QThread 在后台执行
  → Pan123 门面转发 → Service 业务逻辑 → NetSession HTTP 请求
  → 解析响应 → 数据返回 → signals 通知 UI 线程 → 更新界面
```

---

# 核心模块说明

## 入口模块 `123pan.py`

### 作用
应用入口，负责初始化 Qt 应用、配置主题、创建主窗口。

### 文件位置
`src/123pan.py`

### 核心职责
1. 从配置文件读取日志等级并初始化日志系统
2. 创建 `QApplication`，设置高 DPI 缩放策略
3. 安装 Fluent 翻译器，设置自动主题切换
4. 创建 `MainWindow` 并进入事件循环

### 启动流程
```
main() → 设置日志等级 → 创建 QApplication → 安装翻译器
  → 设置主题 AUTO → 启动系统主题监听 → 创建 MainWindow
  → MainWindow 内部触发自动登录流程
```

---

## API 层 — `NetSession`

### 作用
封装所有与 123 云盘 API 的 HTTP 通信，包括请求头伪装、JSON 解析、下载链接重写等。

### 文件位置
`src/app/api/session.py`

### 核心职责
1. **双会话设计**：
   - `self._http`：携带鉴权头的默认会话，用于 API 请求
   - `self._transfer`：不携带鉴权头的传输会话，用于 CDN/S3 下载上传，连接池更大（pool_connections=16, pool_maxsize=32）
2. **设备伪装**：每次请求自动附加设备指纹头（`user-agent`、`osversion`、`devicetype`、`loginuuid`）
3. **下载 URL 重写**：`_rewrite_download_url()` 将下载链接重定向到 `web-pro2.123952.com` 代理，绕过流量限制
4. **多线程分片下载**：`download_file_multithread()` 支持自动检测 Range 支持，分片线程池下载并合并

### 主要接口

| 方法 | 说明 |
|------|------|
| `login(user_name, password)` | POST `/b/api/user/sign_in` 登录 |
| `get_file_list(file_id, ...)` | GET `/api/file/list/new` 获取文件列表 |
| `create_dir(dir_name, parent_id)` | POST `/a/api/file/upload_request` 创建文件夹 |
| `trash_file(file_info, operation)` | POST `/a/api/file/trash` 删除/恢复文件 |
| `rename_file(file_id, new_name)` | POST `/a/api/file/rename` 重命名 |
| `get_file_link(file_info)` | POST `/a/api/file/download_info` 获取下载链接 |
| `get_user_info()` | GET `/a/api/user/info` 获取云盘用户信息 |
| `get_device_list()` | 获取已登录设备列表 |
| `permanent_delete_files(file_id_list)` | POST `/a/api/file/delete` 从回收站永久删除 |
| `download_file_multithread(url, ...)` | 多线程分片下载并合并 |
| `set_proxy(proxy_url)` | 设置 HTTP/SOCKS5 代理 |
| `set_proxy_auth(proxy_type, host, port, username, password)` | 参数化设置代理 |
| `set_multi_thread(enabled, num)` | 配置多线程下载参数 |
| `set_speed_limiter(limiter, is_upload)` | 注入速度限制器 |
| `set_progress_callback(callback)` | 设置下载进度回调 |

### 下载 URL 重写逻辑（核心）

```text
原始下载 URL
  ↓
_rewrite_download_url()
  ├─ 已是 web-pro 域名 → 解码 base64 params → 添加 auto_redirect=0 → 重新编码
  └─ 非 web-pro 域名 → 重写为 web-pro2.123952.com/download-v2/?params=<base64(原始URL+auto_redirect=0)>&is_s3=0
  ↓
_resolve_download_url()
  ├─ 检查 Location 头（3xx 重定向）
  ├─ 检查 HTML body 中的 href 链接
  └─ 兜底：直接解码 download-v2 params 中的 base64
  ↓
真实 CDN 下载链接
```

### 关键设计
- 下载流量限制错误码（5113/5114）不阻断流程，继续走 URL 重写绕过
- 单线程下载支持最多 3 次连接中断自动重试
- 分片写入独立 `.partN` 临时文件，按序合并，避免内存爆炸
- JSON 重定向自动跟随（CDN 可能返回含 `redirect_url` 的 JSON 而非文件内容）

---

## 数据模型 — `model.py`

### 作用
定义项目中使用的所有数据结构，使用 Python `dataclass`。

### 文件位置
`src/app/api/model.py`

### 核心模型

| 模型 | 字段 | 说明 |
|------|------|------|
| `ApiCode` | Enum: success/fail | API 返回码枚举 |
| `ApiReturnModel` | code, api_code, api_code_enum, msg, data | 统一 API 返回包装 |
| `DeviceModel` | os, type | 设备信息（系统版本、型号） |
| `UserInfoModel` | user_name, password, uuid, authorization, device | 用户凭证 |
| `FileItemModel` | file_id, file_name, _type, size, create_at, update_at, etag, s3key_flag, content_type, parent_file_id, pin_yin, starred_status | 文件/文件夹元信息 |
| `FileListData` | next, len, total, is_first, info_list | 文件列表分页数据 |
| `FileListResponse` | code, message, data | 文件列表 API 响应 |
| `CloudUserInfoModel` | uid, nickname, space_used, space_total, space_temp, vip_level, vip_name, vip_expire_at, file_count, direct_traffic, share_traffic | 云盘用户信息 + 格式化方法 |
| `ShareItemModel` | share_id, share_key, file_name, download_count, view_count, save_count, created_at, expired_at, status, traffic_used, traffic_limit 等 22 字段 | 分享条目 |
| `ShareListData` | next, len, total, info_list | 分享列表分页数据 |
| `ShareListResponse` | code, message, data | 分享列表 API 响应 |

### 设计特点
- `FileItemModel.from_dict()` 同时兼容**帕斯卡命名**（`FileId`）和**驼峰命名**（`fileId`），因为不同 API 端点返回的字段名不一致
- `_parse_timestamp()` 兼容 Unix 时间戳（int/float/str）和 ISO 8601 字符串
- `is_dir()` 方法：`_type == 1` 为文件夹

---

## 门面层 — `Pan123`

### 作用
向后兼容的外观类（Facade），将所有 API 调用转发到对应的 Service 层。

### 文件位置
`src/app/common/api.py`

### 核心职责
1. 创建 `NetSession` 并注入各 Service
2. 管理目录浏览状态（`list`、`total`、`file_page`、`parent_file_id`）
3. 协调认证流程（读配置 → 自动登录 → 失败则手动登录）
4. 暴露公开方法给 View 层使用

### 主要接口
```python
pan = Pan123(readfile=True)         # 从配置读取账号信息
pan.login()                          # 登录
pan.get_dir()                        # 获取当前目录文件列表
pan.get_dir_by_id(file_id)          # 按 ID 获取文件列表
pan.link_by_fileDetail(detail)       # 获取下载链接
pan.delete_file(index)               # 删除文件
pan.rename_file(file_id, name)       # 重命名
pan.mkdir(name)                      # 创建文件夹
pan.up_load(path)                    # 上传文件
pan.download_file(url, path, size)   # 下载文件
pan.get_user_info()                  # 获取云盘用户信息
pan.get_device_list()                # 获取登录设备列表
pan.get_free_share_list()            # 获取免费分享列表
pan.get_pay_share_list()             # 获取付费分享列表
pan.delete_share(share_id)           # 删除分享
pan.permanent_delete_files(file_ids) # 永久删除文件
pan.set_download_proxy(...)          # 设置下载代理
pan.clear_download_proxy()           # 清除下载代理
pan.set_download_speed_limit(kbps)   # 设置下载限速
pan.set_upload_speed_limit(kbps)     # 设置上传限速
pan.set_download_multi_thread(enabled) # 多线程下载开关
```

### 关键约束
- **禁止包含业务逻辑**，仅做参数转发
- 管理 `parent_file_id` 状态以支持目录浏览

---

## 认证服务 — `AuthService`

### 作用
管理用户登录、注销、账户信息持久化、设备指纹生成。

### 文件位置
`src/app/service/auth_service.py`

### 核心流程
```
read_ini() → 从 ConfigManager 加载已保存账户
  → 还原 devicetype, osversion, loginuuid
  → sync_to_session() → 构建 UserInfoModel → set_user_info()
  → http headers 更新为设备伪装头
```

### 主要方法
| 方法 | 说明 |
|------|------|
| `login()` | 执行登录，成功后保存 authorization 到配置文件 |
| `save_file()` | 保存当前账户信息（含设备指纹）到 ConfigManager |
| `read_ini(...)` | 从配置文件读取账户，支持无用户名时加载首个账户 |
| `sync_to_session()` | 构建 DeviceModel + UserInfoModel 并同步到 NetSession |
| `get_user_info()` | 获取云盘用户信息（VIP 状态、空间用量、文件数量等） |
| `get_device_list()` | 获取当前账户的已登录设备列表 |

### 设备指纹
每次启动时从 `devices.py` 中随机选取设备型号和系统版本：
```python
self.devicetype = random.choice(all_device_type)   # Xiaomi 等
self.osversion = random.choice(all_os_versions)    # Android_7 ~ Android_13
self.loginuuid = uuid.uuid4().hex                  # 随机 UUID
```

---

## 文件服务 — `FileService`

### 作用
处理文件列表获取、导航、创建、删除、重命名、回收站、分享等操作。

### 文件位置
`src/app/service/file_service.py`

### 核心方法

| 方法 | 说明 |
|------|------|
| `get_dir_by_id(file_id, page, limit, force_refresh)` | 分页获取目录文件列表，优先使用本地缓存，支持 `all=True` 全量加载 |
| `mkdir(dirname, file_list, parent_id)` | 创建文件夹（先检查重名） |
| `create_folder(dirname, parent_file_id)` | 创建文件夹（简化版） |
| `delete_file(file_list, file, by_num, operation, parent_file_id)` | 删除/恢复文件（`operation=True` 删除，`False` 恢复） |
| `delete_file_by_id(file_id, parent_file_id)` | 按文件 ID 删除（先获取全量列表再匹配） |
| `rename_file(file_id, new_name, parent_file_id)` | 重命名，标记缓存失效 |
| `recycle()` | 获取回收站列表 |
| `share(file_id_list, share_pwd)` | 创建分享链接 |
| `permanent_delete_files(file_id_list)` | 从回收站永久删除 |
| `get_all_things(file_id, dir_ids, list, dict)` | 递归获取文件夹内所有子文件 |

### 设计要点
- `get_dir_by_id()` 优先使用 `FileListDB` 本地缓存（30 分钟 TTL），缓存未命中时才请求服务器
- 分页：每页 100 条，每次最多加载 3 页（300 条），避免大量文件时卡顿
- 文件中转过多时（每 5 页）会暂停 3 秒防止服务器限流
- `all=True` 参数可强制加载全部文件
- `force_refresh=True` 强制跳过缓存重新拉取
- token 过期（code=2）返回特定错误码，由调用方（`Pan123`）处理重新登录
- 所有写操作自动调用 `mark_dirty(parent_file_id)` 标记缓存失效

---

## 下载服务 — `DownloadService`

### 作用
管理下载链接获取、单线程/多线程下载、速度限制和代理配置。

### 文件位置
`src/app/service/download_service.py`

### 核心方法

| 方法 | 说明 |
|------|------|
| `link_by_fileDetail(file_detail)` | 获取下载链接（自动处理文件夹 zip） |
| `download_file(url, path, size, callback)` | 多线程分片下载（委托 `NetSession`） |
| `download_from_url(url, file_name, download_path)` | 简单单线程下载（含 JSON 重定向处理） |
| `set_multi_thread(enabled)` | 开关多线程 |
| `set_download_speed_limit(kbps)` | 设置下载限速（令牌桶） |
| `set_proxy(type, host, port, ...)` | 设置代理 |
| `clear_proxy()` | 清除代理 |

---

## 上传服务 — `UploadService`

### 作用
处理文件上传流程，包括 MD5 计算、S3 分片上传、进度回调。

### 文件位置
`src/app/service/upload_service.py`

### 上传流程（S3 分片上传）

```mermaid
sequenceDiagram
    participant Client
    participant API as 123pan API
    participant S3 as S3 Storage

    Client->>Client: 计算文件 MD5
    Client->>API: POST /b/api/file/upload_request
    API-->>Client: {Bucket, Key, UploadId, FileId}

    alt 文件已存在（Reuse=true）
        API-->>Client: 直接返回 FileId
    else 新上传
        Client->>API: POST /b/api/file/s3_list_upload_parts
        API-->>Client: {presignedUrls}

        loop 每个分片（5MB）
            Client->>S3: PUT presignedUrl (分片数据)
        end

        Client->>API: POST .../s3_complete_multipart_upload
        Client->>API: POST .../upload_complete
    end
```

### 关键参数
- 分片大小：`block_size = 5242880`（5MB）
- 大文件（>64MB）完成后额外等待 3 秒确保服务端处理完毕

---

## 分享服务 — `ShareService`

### 作用
管理分享链接的获取、删除等操作。

### 文件位置
`src/app/service/share_service.py`

### 核心方法

| 方法 | 说明 |
|------|------|
| `get_free_share_list(page, limit)` | 获取免费分享列表，返回 `ApiReturnModel[ShareListResponse]` |
| `get_pay_share_list(page, limit)` | 获取付费分享列表 |
| `delete_share(share_id, drive_id)` | 删除指定分享链接 |

### API 说明
- 分享 API 基地址：`https://api.123278.com`
- 分享列表数据通过 `ShareListResponse` → `ShareListData` → `ShareItemModel` 解析

---

## 凭据加密 — `credential.py`

### 作用
使用 AES-256-GCM 加密存储用户密码，密钥基于机器标识派生。

### 文件位置
`src/app/common/credential.py`

### 加密方案

```
machine_id = platform.node() + platform.machine() + platform.processor() + home_dir
    ↓
PBKDF2-HMAC-SHA256 (iterations=600,000) → derived_key
    ↓
随机生成 256-bit key
    ↓
AES-256-GCM 加密 → nonce(12B) + ciphertext
    ↓
存储在 ~/.config/123pan/.keyfile (权限 600)
```

### 密钥生命周期
1. 首次使用：生成随机 key → 用机器标识派生密钥加密 → 写入 keyfile
2. 后续使用：从 keyfile 读取 → 用机器标识派生密钥解密 → 得到原始 key
3. 加密密码：`enc:` + base64(nonce + AES-GCM ciphertext)
4. 解密密码：检测 `enc:` 前缀 → 解码 → AES-GCM 解密

### API
```python
encrypt_credential("password")        # → "enc:AbCdEf..."
decrypt_credential("enc:AbCdEf...")   # → "password"
encrypt_account_passwords(account)    # 加密账户信息中的密码
decrypt_account_passwords(account)    # 解密
```

---

## 速度限制器 — `speed_limiter.py`

### 作用
基于令牌桶算法实现线程安全的下载/上传速度控制。

### 文件位置
`src/app/common/speed_limiter.py`

### 算法

```
桶容量 = limit_kbps × 2 (KB)
补充速率 = limit_kbps (KB/s)

consume(bytes_count):
  补充令牌（按时间差）
  if tokens >= 需要量:
    tokens -= 需要量
    return 0  # 无需等待
  else:
    等待时间 = (需要量 - tokens) / limit
    tokens = 0
    return 等待时间 (秒)
```

### 关键参数
- `limit_kbps=0` 表示不限制速度
- 桶容量为 2 秒的流量，允许短暂突发
- `time.monotonic()` 用于计时，不受系统时间调整影响

---

## 配置管理 — `ConfigManager`

### 作用
配置文件读写、多账号管理、设置项存取。

### 文件位置
`src/app/common/config.py`

### 配置文件位置
- Windows: `%APPDATA%/123pan/config.json`
- Linux: `~/.config/123pan/config.json`

### 配置结构
```json
{
  "currentAccount": "当前账号",
  "accounts": {
    "账号": {
      "userName": "...",
      "passWord": "enc:...",
      "authorization": "Bearer ...",
      "deviceType": "Xiaomi",
      "osVersion": "Android_12",
      "loginuuid": "..."
    }
  },
  "settings": {
    "defaultDownloadPath": "~/Downloads",
    "askDownloadLocation": true,
    "multiThreadDownload": true,
    "downloadSpeedLimit": 0,
    "uploadSpeedLimit": 0,
    "maxConcurrentUploads": 3,
    "maxConcurrentDownloads": 3,
    "proxyEnabled": false,
    "proxyType": "http",
    "proxyHost": "",
    "proxyPort": 0,
    "proxyUsername": "",
    "proxyPassword": "",
    "logLevel": "DEBUG",
    "language": "zh_CN"
  }
}
```

### 主要方法
```python
ConfigManager.load_config()                    # 加载配置（自动迁移旧格式）
ConfigManager.save_config(config)              # 保存配置
ConfigManager.get_current_account_name()       # 获取当前账号名
ConfigManager.get_account(user_name)           # 获取指定账号（自动解密密码）
ConfigManager.save_account(name, info)         # 保存账号（自动加密密码）
ConfigManager.set_current_account(name)        # 切换当前账号
ConfigManager.get_setting(key, default)        # 读取设置项
ConfigManager.set_setting(key, value)          # 写入设置项
```

### 兼容性
- 支持从旧版本配置格式**自动迁移**（顶层字段 → accounts 区块）
- 缺失的设置项自动补全默认值

---

## 日志系统 — `log.py`

### 作用
提供统一的日志记录，支持文件和控制台双输出、日志等级动态调整、旧日志自动清理。

### 文件位置
`src/app/common/log.py`

### 日志等级
`DEBUG` < `INFO` < `WARNING` < `ERROR` < `CRITICAL`

### 日志文件
```
~/.config/123pan/logs/log_2026-07-14_12-30-00.log
```
保留最近 7 天的日志（`LOG_RETENTION_DAYS = 7`），旧日志自动删除。

### API
```python
get_logger(name)           # 获取 logger
set_log_level("INFO")      # 动态调整等级
get_level_names()          # 获取所有可用等级名称
```

---

## 文件列表缓存 — `file_list_db.py`

### 作用
使用本地 JSON 文件作为文件列表的缓存层，减少 API 请求。

### 文件位置
`src/app/common/file_list_db.py`

### 存储结构
- **文件位置**：`~/.config/123pan/file_list_db.json`
- **数据结构**：`{"version": 1, "dirs": {"<dir_id>": {"files": [...], "total": N, "all_loaded": bool, "updated_at": ISO timestamp}}}`
- **单例模式**

### 主要方法
```python
FileListDB().get_dir(dir_id)          # → (files, total, all_loaded) 或 None
FileListDB().save_dir(dir_id, files, total, all_loaded)  # 保存目录缓存
FileListDB().mark_dirty(dir_id)       # 标记缓存失效
FileListDB().is_dirty(dir_id)         # 检查是否已失效
FileListDB().is_stale(dir_id)         # 检查是否过期（30 分钟 TTL）
FileListDB().delete_db()              # 删除整个缓存文件
```

### 关键设计
- 原子写入（`mkstemp` + `os.replace`）
- `FileService` 在所有写操作后调用 `mark_dirty()` 标记缓存失效
- `get_dir_by_id()` 优先检查缓存，未命中或已标记脏时才请求服务器

---

## 国际化 — `i18n.py`

### 作用
提供中文/英文界面翻译，运行时切换语言。

### 文件位置
`src/app/common/i18n.py`

### 翻译文件
- `src/app/resource/i18n/zh_CN.json`：中文翻译
- `src/app/resource/i18n/en_US.json`：英文翻译

### 核心类
- `TranslationManager(QObject)`：单例，`language_changed` 信号
- `load_language(lang_code)`：从 JSON 文件加载翻译
- `tr(key, default)`：获取翻译文本
- `switch_language(lang_code)`：切换语言并发射 `language_changed` 信号

### 便捷函数
```python
init_i18n()            # 初始化翻译管理器
tr("key", "默认值")     # 获取翻译文本
current_language()      # 获取当前语言代码
```

---

## 工具函数 — `utils.py`

### 作用
提供通用工具函数。

### 文件位置
`src/app/common/utils.py`

### 公开函数
```python
format_file_size(size)  # 字节转可读格式（B/KB/MB/GB/TB/PB），B 级为整数，其他保留小数
```

---

## 设备伪装数据 — `devices.py`

### 作用
提供大量真实 Android 设备型号和系统版本，用于随机设备指纹伪装。

### 文件位置
`src/app/data/devices.py`

### 数据量
- `all_device_type`：约 200+ 个 Xiaomi/Redmi/POCO 设备型号（MI-ONE 到 Xiaomi 15 系列）
- `all_os_versions`：Android 4.1.1 ~ Android 15，共 15 个版本

---

## 后台任务 — `file_tasks.py` / `transfer_tasks.py` / `signals.py`

### 作用
将耗时操作放入后台线程执行（`QRunnable` 线程池 + `QThread`），通过 Qt 信号通知 UI 线程。

### 文件位置
- `src/app/tasks/file_tasks.py`
- `src/app/tasks/transfer_tasks.py`
- `src/app/tasks/signals.py`

### QRunnable 任务类

| 类 | 用途 | 信号 |
|------|------|------|
| `LoadListTask` | 异步加载文件列表 | `_LoadListSignals.finished(items, error)` |
| `CreateFolderTask` | 异步创建文件夹 | `_OpFinishedSignals.finished(success, name, ...)` |
| `DeleteFileTask` | 异步删除文件 | 同上 |
| `RenameFileTask` | 异步重命名文件 | 同上 |
| `BatchDeleteTask` | 批量删除文件（全量列表→逐个删除→统计成败） | 同上 |

### QThread 传输线程

| 类 | 用途 | 信号 |
|------|------|------|
| `UploadThread` | 上传文件 | `progress_updated`, `status_updated`, `finished`, `error` |
| `DownloadThread` | 下载文件 | 同上 |

### 传输任务数据类

| 类 | 用途 |
|------|------|
| `TransferTask` | 基类：`file_name`, `file_size`, `progress`, `status` |
| `UploadTask(TransferTask)` | 上传任务：`local_path`, `target_dir_id` |
| `DownloadTask(TransferTask)` | 下载任务：`file_id`, `save_path`, `current_dir_id` |

### 传输线程特性
- **暂停/恢复/取消**：通过 `threading.Event` 实现，上传和下载均支持
- **下载线程**：先通过 `link_by_fileDetail` 获取下载链接，再调用 `pan.download_file()`，进度回调中检查暂停状态
- **上传线程**：应用上传限速，调用 `pan.up_load()`，支持取消检测

### 信号类
- `_LoadListSignals`：`finished = pyqtSignal(list, str)` — (文件列表, 错误信息)
- `_OpFinishedSignals`：`finished = pyqtSignal(bool, str, str, str, list, list)` — (成功, 旧名, 新名, 错误, items, folders)

### 设计模式
```
View 创建 Task → 提交到 QThreadPool.globalInstance()
  → Task.run() 在后台线程执行
  → signals.finished.emit() 回到主线程
  → View 的回调方法更新 UI
```

---

## 视图层

### 主窗口 — `MainWindow`

**文件**：`src/app/view/main_window.py`

**核心功能**：
- Fluent Design 风格导航（左栏）
- 6 个子页面：文件、传输、回收站、分享、云盘、设置
- 启动登录流程：自动登录 → 失败则弹出登录对话框

**子页面初始化**：
```python
self.file_interface = FileInterface(self)
self.transfer_interface = TransferInterface(self)
self.trash_interface = TrashInterface(self)
self.share_interface = ShareInterface(self)
self.setting_interface = SettingInterface(self)
self.cloud_interface = CloudInterface(self)
```

**关键方法**：
- `_startup_login_flow()`：启动时自动尝试登录
- `handle_logout()`：退出登录 → 弹出新登录对话框
- `handle_switch_account()`：切换账号 → 重新初始化全部子页面

**信号连接**：
- CloudInterface 的 `logoutRequested` → `handle_logout()`
- CloudInterface 的 `switchAccountRequested` → `handle_switch_account()`

---

### 登录窗口 — `LoginDialog`

**文件**：`src/app/view/login_window.py`

**核心功能**：
- 账户下拉选择框（从配置文件加载已保存账号）
- 密码输入框（切换账号时自动填充已保存密码）
- 「登录」按钮：创建 `Pan123` 实例并登录
- 「取消」按钮：关闭对话框

**登录流程**：
```
选择/输入账号 → 检查是否有已保存账号
  ├─ 有 → Pan123(readfile=True, user_name, password)
  └─ 无 → Pan123(readfile=False, user_name, password)
  ↓
pan.login() → 成功 → pan.save_file() → accept()
```

---

### 文件浏览界面 — `FileInterface`

**文件**：`src/app/view/file_interface.py`

**核心组件**：
- 左侧：文件夹树（`TreeWidget`）+ 云盘空间卡片
- 右侧：文件表格（`TableWidget`，3 列：名称/类型/大小）
- 顶部：返回按钮 + 面包屑导航 + 操作按钮

**文件夹树**：
- 懒加载：展开时才异步加载子目录
- 使用 `UserRole` 存储 `dir_id`，`UserRole+1` 存储加载状态
- 占位符机制：未加载的节点显示空子项以显示展开箭头

**文件表格**：
- 支持按名称/大小排序（点击列头）
- 右键菜单（下载 / 预览 / 分享 / 删除 / 重命名 / 复制链接 / 多选下载）
- 双击文件夹进入子目录
- 双击文件打开预览对话框
- 搜索框：300ms 防抖搜索过滤，内存中实时过滤表格行
- 拖拽上传支持

**关键方法**：
- `__loadCurrentList()`：异步加载文件列表（支持 `force_refresh` 强制刷新）
- `__fetchDirList(dir_id)`：获取目录内容
- `__sortFileList(items)`：排序（文件夹在前）
- `__downloadFile()` / `__uploadFile()`：委托给 `TransferInterface`
- `__deleteFile()`：删除选中文件（确认后 `DeleteFileTask`）
- `__createNewFolder()`：`InputDialog` 输入名称 → `CreateFolderTask`
- `__renameFile()`：`InputDialog` → `RenameFileTask`
- `__onSearchTextChanged()`：300ms 防抖搜索过滤
- `__applySearchFilter()`：内存中过滤 fileTable 行
- `dragEnterEvent / dropEvent`：拖拽上传支持
- `_reload_dir_data()`：重新加载目录数据（供 Task 回调使用）

---

### 传输管理界面 — `TransferInterface`

**文件**：`src/app/view/transfer_interface.py`

**核心功能**：
- 上传/下载标签页切换（`SegmentedWidget`）
- 任务表格（文件名、大小、进度条、百分比、状态、操作按钮）
- 暂停/恢复/取消操作
- 完成/失败状态区分，支持清除已完成任务
- 并发控制：最多同时 3 个上传 + 3 个下载（可配置）
- 后台线程：`UploadThread` / `DownloadThread`（继承 `QThread`）

**任务数据类**：
```python
class UploadTask(TransferTask):
    local_path        # 本地文件路径
    target_dir_id     # 目标目录 ID

class DownloadTask(TransferTask):
    file_id           # 云端文件 ID
    save_path         # 保存路径
    current_dir_id    # 当前浏览目录 ID
```

**任务控制**：
- `add_upload_task()` / `add_download_task()`：添加任务（并发控制）
- `__pause_task()` / `__resume_task()` / `__cancel_task()`：暂停/恢复/取消
- `__clearCompletedTasks()`：清除已完成任务

**下载线程** (`DownloadThread`)：
```
读取配置（多线程/限速） → 查找文件信息（多数据源回退）
  → 获取下载链接 → 创建保存目录 → pan.download_file()
  → 进度回调 → 完成/失败信号
```

---

### 云盘界面 — `CloudInterface`

**文件**：`src/app/view/cloud_interface.py`

**核心功能**：
- 显示当前登录账户（手机号中间 4 位脱敏）
- 切换账号 / 退出登录按钮
- 通过 `pyqtSignal` 向 `MainWindow` 发送事件

**信息展示**：
- **账户信息组**：UID、VIP 状态（含到期日期）、切换账号/退出登录按钮
- **存储信息组**：空间用量（含百分比进度条）、文件数量、直链流量、分享流量
- **登录设备组**：动态创建设备卡片
- 异步获取：`_fetch_user_info()` → `CloudUserInfoModel`，`_fetch_device_list()` → 设备列表

---

### 设置界面 — `SettingInterface`

**文件**：`src/app/view/setting_interface.py`

**设置分组**：

| 分组 | 设置项 |
|------|--------|
| 下载设置 | 下载目录、每次询问位置、多线程开关、下载限速、上传限速 |
| 并发设置 | 最大并发上传数、最大并发下载数（1-10） |
| 网络代理 | 代理开关、类型(HTTP/SOCKS5)、主机、端口、用户名、密码 |
| 常规设置 | 语言切换（zh_CN/en_US）、日志等级、清除缓存、打开日志文件 |
| 关于 | 版本号、检查更新、GitHub 链接 |

**自定义设置卡片**：
- `_SpinBoxCard`：通用数值输入
- `_SpeedLimitCard`：速度限制（0=不限）
- `_ProxyHostCard`：文本输入
- `_ComboCard`：下拉选择

---

### 分享管理界面 — `ShareInterface`

**文件**：`src/app/view/share_interface.py`

**核心功能**：
- 双标签页（免费分享 / 付费分享）
- 操作按钮：刷新、复制链接、复制密码、删除分享
- 表格列：分享名、下载次数、预览次数、保存次数、创建时间、过期时间、状态
- 数据来源：`pan.get_free_share_list()` / `pan.get_pay_share_list()`

---

### 回收站界面 — `TrashInterface`

**文件**：`src/app/view/trash_interface.py`

**核心功能**：
- 操作：刷新、恢复、永久删除
- 表格列：名称、类型、大小
- 支持多选（`ExtendedSelection`）

---

### 文件预览系统 — `preview/`

**文件**：`src/app/preview/`

**核心组件**：
- `preview_manager.py`：预览器映射工厂，懒加载构建扩展名→预览器映射表
- `preview_dialog.py`：`PreviewDialog`，先通过 `_DownloadPreviewThread` 下载到临时目录，再切换到预览内容

**支持格式**：
| 类型 | 扩展名 |
|------|--------|
| 图片 | png, jpg, jpeg, webp, gif, bmp, svg, ico, tiff, tif |
| 视频 | mp4, mkv, webm, avi, mov, flv, wmv, m4v, 3gp |
| 音频 | mp3, wav, flac, ogg, aac, wma, m4a, opus, ape |
| 文本 | txt, log, py, json, xml, md, csv, ini, cfg, yml, yaml, toml, sh, bat, ps1, sql, html, css, js, ts, c, cpp, h, hpp, java, kt, rs, go, rb, php, lua, r, swift, scala, conf, env |
| PDF | pdf |

**公开函数**：`get_previewer_for_file(filename)`, `is_preview_supported(filename)`, `create_preview_widget(file_path, mime_type)`, `get_supported_extensions()`

---

# 核心业务流程

## 启动与自动登录流程

```mermaid
flowchart TD
    A["main()"] --> B[QApplication 初始化]
    B --> C[创建 MainWindow]
    C --> D{_startup_login_flow}
    D --> E[读取 ConfigManager 获取当前账号]
    E --> F{账号密码存在?}
    F -->|是| G[Pan123 readfile=True]
    G --> H{get_dir 返回 code=0?}
    H -->|是| I[自动登录成功]
    H -->|否| J[显示 LoginDialog]
    F -->|否| J
    J --> K{用户点击登录?}
    K -->|是| L[Pan123 login]
    L --> M[登录成功 → accept]
    K -->|否| N[关闭程序]
    I --> O[初始化所有子界面]
    M --> O
    O --> P[显示主窗口]
```

## 文件下载流程

```mermaid
flowchart TD
    A[用户点击下载] --> B[读取: 是否询问位置?]
    B -->|是| C[弹出保存文件对话框]
    B -->|否| D[使用默认下载路径]
    C --> E{用户选择路径?}
    E -->|否| Z[取消]
    E -->|是| F[创建 DownloadTask]
    D --> F
    F --> G[TransferInterface.add_download_task]
    G --> H[创建 DownloadThread]
    H --> I[读取配置: 多线程/限速]
    I --> J[查找文件信息]
    J --> K[pan.link_by_fileDetail]
    K --> L{获取下载链接成功?}
    L -->|否| M[错误处理]
    L -->|是| N[pan.download_file]
    N --> O{文件大小 > 5MB 且多线程开启?}
    O -->|否| P[单线程流式下载]
    O -->|是| Q[HEAD 检查 Range 支持]
    Q -->|不支持| P
    Q -->|支持| R[多线程分片下载]
    R --> S[各线程下载 .partN]
    S --> T[合并分片 → 重命名]
    P --> U[流式写入 .tmp]
    U --> V[重命名 → 完成]
    T --> W[进度回调 → 100%]
    V --> W
```

## 文件上传流程

```mermaid
flowchart TD
    A[用户选择文件] --> B[计算文件 MD5]
    B --> C[POST /upload_request]
    C --> D{Reuse=true?}
    D -->|是| E[直接返回 FileId，无需上传]
    D -->|否| F[获取 S3 分片上传信息]
    F --> G[循环: 读取 5MB 分片]
    G --> H[POST /s3_repare_upload_parts_batch]
    H --> I[获取 presignedUrl]
    I --> J[PUT presignedUrl 上传分片]
    J --> K{还有数据?}
    K -->|是| G
    K -->|否| L[POST /s3_complete_multipart_upload]
    L --> M[POST /upload_complete]
    M --> N[上传完成]
```

## 文件浏览流程

```mermaid
sequenceDiagram
    participant User
    participant Tree as FolderTree
    participant Table as FileTable
    participant Pool as QThreadPool
    participant DB as FileListDB
    participant API as NetSession

    User->>Tree: 点击文件夹节点
    Tree->>Tree: __onTreeItemClicked → __ensureTreeChildrenLoaded
    Tree->>Pool: 提交 LoadListTask(子目录)
    Tree->>Tree: 更新 path_stack, current_dir_id
    Tree->>Pool: 提交 LoadListTask(文件列表)
    Pool->>DB: 检查缓存（30min TTL）
    alt 缓存命中
        DB-->>Pool: 返回缓存数据
    else 缓存未命中
        Pool->>API: get_file_list(file_id)
        API-->>Pool: FileListResponse
        Pool->>DB: 写入缓存
    end
    Pool-->>Table: signals.finished.emit(items)
    Table->>Table: __onLoadListFinished → 排序 → __updateFileListUI
```

---

# API 文档

## 内部 API（NetSession 方法）

### 登录

**方法**：`NetSession.login(user_name, password)`

**HTTP**：`POST https://www.123pan.cn/b/api/user/sign_in`

**请求体**：
```json
{"type": 1, "passport": "手机号", "password": "密码"}
```

**返回**：`ApiReturnModel`
- code=200: 成功，`data.token`, `data.authorization`
- code≠200: 失败，`msg` 含错误信息

---

### 获取文件列表

**方法**：`NetSession.get_file_list(file_id, page, limit, trashed)`

**HTTP**：`GET https://www.123pan.cn/api/file/list/new`

**参数**：
| 参数 | 类型 | 默认 | 说明 |
|------|------|------|------|
| `driveId` | int | 0 | 驱动器 ID |
| `limit` | int | 100 | 每页条数 |
| `parentFileId` | str | "0" | 父目录 ID |
| `orderBy` | str | "file_id" | 排序字段 |
| `orderDirection` | str | "desc" | 排序方向 |
| `Page` | str | "1" | 页码 |
| `trashed` | str | "false" | 是否回收站 |

**返回**：`ApiReturnModel{data: FileListResponse}`
- code=0: 成功
- code=2: token 过期，需重新登录

---

### 获取下载链接

**方法**：`NetSession.get_file_link(file_info)`

**HTTP**：
- 文件：`POST /a/api/file/download_info`
- 文件夹：`POST /a/api/file/batch_download_info`（压缩包）

**请求体（文件）**：
```json
{
  "driveId": 0,
  "etag": "...",
  "fileId": 123456,
  "s3keyFlag": "...",
  "type": 0,
  "fileName": "example.mp4",
  "size": 1048576
}
```

**返回**：`ApiReturnModel{data: "https://..."}` — 已重写并解析的真实 CDN 下载链接

---

### 创建文件夹

**方法**：`NetSession.create_dir(dir_name, parent_file_id)`

**HTTP**：`POST /a/api/file/upload_request`

**请求体**：
```json
{
  "driveId": 0, "etag": "", "fileName": "新文件夹",
  "parentFileId": 0, "size": 0, "type": 1, "duplicate": 1,
  "NotReuse": true, "event": "newCreateFolder", "operateType": 1
}
```

---

### 删除/恢复文件

**方法**：`NetSession.trash_file(file_info, operation=True)`

**HTTP**：`POST /a/api/file/trash`

- `operation=True`：删除
- `operation=False`：恢复

---

### 重命名

**方法**：`NetSession.rename_file(file_id, new_name)`

**HTTP**：`POST /a/api/file/rename`

---

## CLI 接口

项目不提供独立的 CLI 命令，所有功能通过 GUI 操作。

---

## SDK 接口

`Pan123` 类是对外的主要编程接口，详见[门面层](#门面层--pan123)章节。

---

# 数据模型

## 配置文件数据模型

```text
config.json
├── currentAccount: str           # 当前活跃账号名
├── accounts: {                   # 多账号映射
│     "account_name": {
│       userName: str             # 用户名（手机号）
│       passWord: str             # 密码（enc: 前缀表示已加密）
│       authorization: str        # Bearer token
│       deviceType: str           # 模拟设备型号
│       osVersion: str            # 模拟系统版本
│       loginuuid: str            # 登录 UUID
│     }
│   }
└── settings: {
      defaultDownloadPath: str    # 默认下载路径
      askDownloadLocation: bool   # 每次询问下载位置
      multiThreadDownload: bool   # 多线程下载开关
      downloadSpeedLimit: int     # 下载限速 KB/s (0=不限)
      uploadSpeedLimit: int       # 上传限速 KB/s
      maxConcurrentUploads: int   # 最大并发上传数
      maxConcurrentDownloads: int # 最大并发下载数
      proxyEnabled: bool          # 代理开关
      proxyType: str              # http / socks5
      proxyHost: str              # 代理主机
      proxyPort: int              # 代理端口
      proxyUsername: str          # 代理用户名
      proxyPassword: str          # 代理密码
      logLevel: str               # 日志等级
      language: str               # 界面语言（zh_CN / en_US）
    }
```

## 凭据密钥文件

```
~/.config/123pan/.keyfile (权限 600)
├── salt: 16 bytes               # PBKDF2 盐值
└── encrypted_key: 12+32 bytes   # nonce + AES-GCM 密文
```

## 运行时状态

`Pan123` 实例维护的目录浏览状态：
- `list: list[dict]` — 当前目录的文件列表
- `total: int` — 文件总数
- `all_file: bool` — 是否已全部加载
- `file_page: int` — 当前页码
- `parent_file_id: int` — 当前目录 ID

---

# 配置说明

## 配置文件

| 配置项 | 默认值 | 必须 | 影响范围 |
|--------|--------|------|----------|
| `currentAccount` | `""` | 是 | 启动时自动使用的账号 |
| `accounts.*.userName` | `""` | 是 | 登录凭证 |
| `accounts.*.passWord` | `""` | 是 | 密码（自动加密存储） |
| `accounts.*.authorization` | `""` | 是 | Bearer token |
| `accounts.*.deviceType` | `""` | 否 | 覆盖随机设备型号 |
| `accounts.*.osVersion` | `""` | 否 | 覆盖随机系统版本 |
| `settings.defaultDownloadPath` | `~/Downloads` | 否 | 默认保存位置 |
| `settings.askDownloadLocation` | `true` | 否 | 每次弹出保存对话框 |
| `settings.multiThreadDownload` | `true` | 否 | 多线程分片下载 |
| `settings.downloadSpeedLimit` | `0` | 否 | 下载限速（0=不限） |
| `settings.uploadSpeedLimit` | `0` | 否 | 上传限速（0=不限） |
| `settings.maxConcurrentUploads` | `3` | 否 | 最大并发上传数（1-10） |
| `settings.maxConcurrentDownloads` | `3` | 否 | 最大并发下载数（1-10） |
| `settings.proxyEnabled` | `false` | 否 | 启用代理 |
| `settings.proxyType` | `"http"` | 否 | `http` 或 `socks5` |
| `settings.proxyHost` | `""` | 否 | 代理地址 |
| `settings.proxyPort` | `0` | 否 | 代理端口 |
| `settings.logLevel` | `"DEBUG"` | 否 | 日志等级 |
| `settings.language` | `"zh_CN"` | 否 | 界面语言（`zh_CN` / `en_US`） |

## 环境变量

| 变量 | 说明 |
|------|------|
| `BUILD_ARCH` | Nuitka 构建时指定架构（`x64`/`arm64`） |
| `APPDATA` | Windows 下配置目录的父路径 |

---

# 本地开发环境搭建

## 环境要求

| 项目 | 最低版本 |
|------|----------|
| 操作系统 | Windows 10+ / Linux (主流发行版) |
| Python | ≥3.12 |
| uv | 最新版 |

## 安装步骤

### 1. 安装 Python 3.12+

```bash
# Ubuntu/Debian
sudo apt install python3.12 python3.12-venv

# macOS
brew install python@3.12

# Windows
# 从 https://www.python.org/downloads/ 下载安装
```

### 2. 安装 uv

```bash
# Linux/macOS
curl -LsSf https://astral.sh/uv/install.sh | sh

# Windows
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
```

### 3. 克隆仓库

```bash
git clone https://github.com/123panNextGen/123pan.git
cd 123pan/
```

### 4. 同步依赖

```bash
# 运行时依赖
uv sync

# + 测试依赖
uv sync --group test

# + 代码检查依赖
uv sync --group lint

# + 构建依赖（Nuitka 打包）
uv sync --group build
```

注意：PyPI 镜像配置为阿里云（`pyproject.toml` 中 `tool.uv.index`），如遇网络问题可修改或删除。

## 启动项目

### 开发模式

```bash
uv run src/123pan.py
```

### 调试模式

日志等级可在设置界面切换，或直接在 `config.json` 中设置 `"logLevel": "DEBUG"`。

---

# 构建与发布

## Nuitka 打包

使用 Nuitka 将 Python 源码编译为独立可执行文件：

```bash
bash script/build.sh
```

### 构建参数说明

| 参数 | 说明 |
|------|------|
| `--lto=yes` | 启用链接时优化 |
| `--onefile` | 单文件输出 |
| `--standalone` | 独立运行（不依赖系统 Python） |
| `--enable-plugin=pyqt6` | PyQt6 插件支持 |
| `--nofollow-import-to` | 排除不需要的库（减少体积） |
| `--python-flag=no_docstrings` | 移除 docstring |
| `--python-flag=no_asserts` | 移除 assert |
| `--python-flag=no_site` | 不加载 site-packages |

### 排除的模块
构建时排除以下不需要的库以减小体积：
- 测试框架：pytest, pylint, mypy, unittest
- 科学计算：numpy, pandas, matplotlib, scipy
- Web 框架：http.server, wsgiref
- GUI 工具包：tkinter

### 平台差异

| 平台 | 输出文件名 | 编译器 |
|------|-----------|--------|
| Linux | `123pan` | Clang |
| Windows | `123pan.exe` | MSVC (latest) |

### CI

项目当前未包含 GitHub Actions / CI 配置文件（需要进一步确认）。

## 发布流程

1. 在 `pyproject.toml` 中更新版本号
2. 更新 `src/app/common/const.py` 中的 `VERSION` 和 `YEAR`
3. 运行完整测试：`uv run pytest`
4. 运行构建脚本生成可执行文件
5. 创建 Git tag 并推送
6. 在 GitHub Releases 页面发布

---

# 测试指南

## 测试框架
- **Pytest** ≥8.0：测试运行器
- **pytest-mock**：Mock 支持
- **responses**：HTTP Mock（拦截 requests 库的 HTTP 请求）
- **coverage**：代码覆盖率

## 测试目录结构

```text
tests/
├── conftest.py              # 共享 fixtures（如 tmp_config_dir）
├── unit/                    # 单元测试（纯逻辑，无外部依赖）
│   ├── test_api_utils.py    # 工具函数测试
│   ├── test_config.py       # ConfigManager 测试
│   ├── test_credential.py   # 凭据加密解密测试
│   ├── test_model.py        # 数据模型测试
│   └── test_speed_limiter.py # 令牌桶算法测试
└── integration/             # 集成测试（mock HTTP）
    └── test_session.py      # NetSession 测试
```

## 运行测试

```bash
# 全部测试
uv run pytest

# 详细输出
uv run pytest -v

# 覆盖率报告
uv run pytest --cov

# 仅单元测试
uv run pytest tests/unit/

# 按名称过滤
uv run pytest -k "test_login"

# 按文件运行
uv run pytest tests/unit/test_config.py
```

## 测试策略

| 层级 | 范围 | Mock 方式 |
|------|------|-----------|
| **Unit** | 纯函数测试 | Mock 时间 (`time.monotonic`)、Mock 文件系统 (`tmp_path`) |
| **Integration** | HTTP 交互 | `responses` 库 mock HTTP，不发起真实请求 |

## 添加新测试

1. 在 `tests/unit/` 或 `tests/integration/` 下创建 `test_xxx.py`
2. 使用 `tmp_path` fixture 隔离文件操作
3. 对于 ConfigManager 测试，直接修改模块级 `CONFIG_DIR` 变量指向临时目录
4. 集成测试使用 `@responses.activate` 装饰器

---

# 调试指南

## 日志系统

### 查看日志

日志文件位于 `~/.config/123pan/logs/` 目录，格式为 `log_YYYY-MM-DD_HH-MM-SS.log`。

也可以在设置界面点击「打开日志文件」直接打开。

### 日志格式

```
2026-07-14 12:30:00,123 - 123pan - INFO - 123pan 启动
2026-07-14 12:30:00,456 - app.api.session - DEBUG - 获取文件列表 (0.23s): file_id=0, page=1, code=0, total=42
```

### 动态调整日志等级

设置界面 → 调试 → 日志等级（DEBUG / INFO / WARNING / ERROR / CRITICAL）

## 常见调试入口

| 调试目标 | 关键文件 | 关键方法 |
|----------|----------|----------|
| 登录问题 | `auth_service.py` | `login()`, `read_ini()` |
| 文件列表加载 | `file_service.py` | `get_dir_by_id()` |
| 下载问题 | `session.py` | `download_file_multithread()`, `_download_single()` |
| 下载链接获取 | `session.py` | `get_file_link()`, `_rewrite_download_url()` |
| 上传问题 | `upload_service.py` | `up_load()` |
| 配置问题 | `config.py` | `load_config()`, `save_config()` |
| 速度限制 | `speed_limiter.py` | `consume()` |

## 性能分析

- 下载速度：日志会输出 `(XX MB / X.Xs / X.X MB/s)`
- 文件列表加载：日志记录耗时和各页统计
- 线程池：`QThreadPool.globalInstance()` 默认使用 `maxThreadCount()` 线程

---

# 开发规范

## 代码风格

| 规范 | 说明 |
|------|------|
| 类型注解 | **不使用 type hints**（项目风格） |
| 文件名 | 蛇形命名 `file_interface.py` |
| 类名 | 帕斯卡命名 `FileInterface` |
| 私有方法 | 双下划线 `__loadCurrentList` |
| UI 方法 | `__` 开头表示私有 |
| 信号类 | `_` 开头 `_LoadListSignals` |
| 注释 | 按情况提交 |

## 文件组织规范

- 每个模块位于 `src/app/` 下的对应子目录
- `__init__.py` 文件存在但通常为空
- 新功能优先考虑在现有模块内扩展，而非创建新文件

## Git 提交规范

```
type: 简短描述

- 要点 1
- 要点 2
```

| type | 含义 |
|------|------|
| `feat:` | 新功能 |
| `fix:` | 修复 |
| `refactor:` | 重构（不改变行为） |
| `test:` | 测试 |
| `docs:` | 文档 |
| `chore:` | 基础设施（依赖、配置等） |

## 分支策略

```
fluent-dev  ← 合并目标
  feature/xxx  — 新功能
  fix/xxx      — 修复
  refactor/xxx — 重构
```

## 开发步骤

1. 从 `fluent-dev` 新建分支 `feature/xxx` 或 `refactor/xxx`
2. 每做一小步提交一次
3. 每步提交后自行 review 潜在问题
4. 阶段完成后合并到 `fluent-dev`
5. 不确定时询问，不擅自行动

## Review 要求

- 提交前自查：是否引入新 bug、是否破坏兼容性、日志是否充分
- 代码遵循分层约束（View 不直接访问 NetSession，Service 不 import Qt）

---

# 常见问题 FAQ

## 安装问题

**Q: `uv sync` 报错找不到包？**

A: `pyproject.toml` 中配置了阿里云 PyPI 镜像。如遇问题，删除 `[[tool.uv.index]]` 段落使用官方源。

**Q: 提示 Python 版本不够？**

A: 项目要求 Python ≥3.12。检查 `python --version`。

## 运行问题

**Q: 启动后闪退？**

A: 检查 `~/.config/123pan/logs/` 下的日志文件，查找错误信息。

**Q: 登录失败？**

A: 可能的原因为：1) 账号密码错误 2) 网络问题 3) 123 云盘 API 变更。查看日志中 `AuthService.login` 的输出。

**Q: 下载速度慢？**

A: 在设置中开启「多线程下载」并检查是否设置了速度限制。

**Q: 下载失败？**

A: 下载支持暂停/恢复/取消，链接获取有 3 次自动重试。查看日志中 `_download_single` 或 `_download_chunked` 的错误信息。

**Q: 如何切换语言？**

A: 设置界面 → 常规设置 → 语言下拉框，支持中文和英文。

**Q: 如何暂停/恢复下载？**

A: 在传输管理界面，点击任务行的暂停/恢复按钮。

**Q: 为什么文件列表加载很快？**

A: 项目使用本地 SQLite 缓存（30 分钟 TTL），已浏览的目录再次访问时直接从缓存读取。

## 部署问题

**Q: Linux 下 Nuitka 打包失败？**

A: 确保安装了 Clang：`sudo apt install clang`。

## 开发问题

**Q: 如何添加新的 API 端点？**

A: 在 `session.py` 的 `NetSession` 类中添加方法，然后在对应的 Service 中调用，最后在 `Pan123` 中暴露公开方法（如需要）。

**Q: 为什么 View 层不能直接调用 NetSession？**

A: 这是分层架构约束，确保 UI 与网络层解耦，便于测试和维护。

---

# 性能与安全

## 性能优化点

1. **多线程分片下载**：可配置 4-16 线程，充分利用带宽
2. **连接池复用**：`_transfer` Session 使用 `pool_connections=16, pool_maxsize=32`，避免频繁 TCP/TLS 握手
3. **分片直接写盘**：每个分片写入独立 `.partN` 文件，避免大数据量占用内存
4. **文件列表本地缓存**：`FileListDB` JSON 缓存（30 分钟 TTL），大幅减少 API 请求
5. **文件列表分页**：每页 100 条，最多一次加载 3 页，防止界面卡顿
6. **文件夹树懒加载**：仅在展开节点时加载子目录
7. **传输并发控制**：上传/下载各最多 3 个并发，可配置

## 潜在瓶颈

1. 单线程下载时的 `iter_content(chunk_size=8192)` 较保守
2. 分片合并为串行操作，大文件（>1GB）合并时间可能较长
3. 文件列表全量加载（`all=True`）在文件数极大时可能很慢

## 安全措施

1. **密码加密存储**：AES-256-GCM，密钥基于机器标识 PBKDF2 派生
2. **密钥文件权限**：`.keyfile` 设置为 600（仅用户可读写）
3. **日志不记录密码**：日志中密码字段始终以 `has_pwd=True/False` 表示
4. **Token 安全**：authorization token 在配置文件中明文字段存储，依赖文件系统权限保护

## 已知风险

1. 密钥文件损坏或机器标识变化将导致已保存密码无法解密
2. `.keyfile` 删除后，所有已加密密码将永久丢失
3. 模拟安卓协议可能在未来被 123 云盘服务端检测并封禁
4. 使用代理时，代理服务器可获取 authorization token 等敏感信息

---

# 未来改进方向

## 可优化点

- [ ] 文件搜索功能（服务端搜索 API）
- [ ] 断点续传
- [ ] 下载/上传队列优先级管理
- [x] 批量文件操作（批量删除） ✅
- [x] 拖拽上传 ✅
- [x] 传输任务暂停/恢复 ✅
- [x] 文件预览（图片/视频/音频/文本/PDF） ✅
- [x] 国际化支持（中文/英文） ✅

## 技术债务

- [ ] 移除 `Pan123` 门面类中残留的目录浏览状态管理，统一到 Service 层
- [ ] `UploadThread` 和 `DownloadThread` 可提取共同逻辑为 `TransferThread` 基类
- [ ] 考虑使用 `asyncio` + `aiohttp` 替代 `requests` 以提升并发性能（需确认与 PyQt6 事件循环的兼容性）
- [ ] View 层部分代码较长（`file_interface.py` 超过 800 行），可拆分为更小的组件
- [ ] `Pan123` 中的 `list`/`total`/`file_page` 等状态应由专门的 `NavigationState` 类管理

## 架构改进建议

- [ ] 引入依赖注入容器，替代直接 `import` 和手动传递引用
- [ ] 添加 CI/CD（GitHub Actions）自动化测试和构建
- [ ] 考虑使用 `pydantic` 替代手写 `dataclass` + `from_dict`，实现更严格的类型校验

---

# 附录

## 重要链接

| 链接 | 说明 |
|------|------|
| [GitHub 仓库](https://github.com/123panNextGen/123pan) | 源代码 |
| [GitHub Releases](https://github.com/123panNextGen/123pan/releases) | 已构建版本下载 |
| [WIKI — API 文档](https://github.com/123panNextGen/123pan/wiki/API) | 123 云盘 API 逆向文档 |
| [项目官网](https://www.123panng.top) | 下载页面（CloudFlare CDN） |
| [123 云盘官方](https://www.123pan.cn) | 123 云盘官网 |

## 术语解释

| 术语 | 说明 |
|------|------|
| **令牌桶** | 一种流量整形算法，通过控制令牌发放速率来限制传输速度 |
| **web-pro2** | 123 云盘的下载代理域名，用于 CDN 分发 |
| **设备指纹** | 由设备型号、系统版本、UUID 等组成的唯一标识，用于服务端识别客户端类型 |
| **QRunnable** | PyQt6 的线程任务接口，配合 `QThreadPool` 实现后台任务 |
| **Nuitka** | Python 到 C 的编译器，可将 Python 代码编译为独立可执行文件 |
| **S3 Key** | AWS S3 兼容存储的对象标识符，123 云盘使用 S3 存储用户文件 |

## 参考资料

- [PyQt6 官方文档](https://www.riverbankcomputing.com/static/Docs/PyQt6/)
- [PyQt-Fluent-Widgets 文档](https://pyqt-fluent-widgets.readthedocs.io/)
- [Nuitka 用户手册](https://nuitka.net/doc/user-manual.html)
- [Requests 文档](https://docs.python-requests.org/)
- [Cryptography 文档](https://cryptography.io/en/latest/)
- [uv 文档](https://docs.astral.sh/uv/)

