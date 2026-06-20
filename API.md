# 123Pan 项目 API 文档

>[!IMPORTANT]  
>注意：**此文档由AI生成**

---

## 目录

1. [架构概览](#1-架构概览)
2. [数据模型 (`app.api.model`)](#2-数据模型-appapimodel)
3. [HTTP 会话层 (`app.api.session`)](#3-http-会话层-appapisession)
4. [业务 API 层 (`app.common.api`)](#4-业务-api-层-appcommonapi)
5. [配置管理 (`app.common.config`)](#5-配置管理-appcommonconfig)
6. [日志模块 (`app.common.log`)](#6-日志模块-appcommonlog)
7. [常量定义 (`app.common.const`)](#7-常量定义-appcommonconst)

---

## 1. 架构概览

```
┌─────────────────────────────────────────────────┐
│                  UI 层 (view/)                    │
│   MainWindow / FileInterface / CloudInterface    │
├─────────────────────────────────────────────────┤
│              业务 API 层 (app.common.api)         │
│   Pan123 - 向后兼容的业务封装                      │
│   TransferTaskManager / FileDataManager          │
├─────────────────────────────────────────────────┤
│            HTTP 会话层 (app.api.session)           │
│   NetSession - 原始 HTTP 请求封装                  │
│   - http: 业务请求 Session（带鉴权头）              │
│   - transfer: 传输 Session（下载/上传，不带鉴权）    │
├─────────────────────────────────────────────────┤
│              数据模型 (app.api.model)              │
│   ApiReturnModel / DeviceModel / UserInfoModel   │
│   FileItemModel / FileListResponse               │
├─────────────────────────────────────────────────┤
│         基础设施 (app.common.config/log/const)     │
│   ConfigManager / get_logger / 常量定义            │
└─────────────────────────────────────────────────┘
```

**核心设计理念**：
- `NetSession` 负责所有原始 HTTP 请求，管理 Session 和请求头
- `Pan123` 是向后兼容的业务封装层，内部委托给 `NetSession`
- 数据模型使用 `@dataclass` 定义，自带 `from_dict()` / `to_json()` 序列化方法

---

## 2. 数据模型 (`app.api.model`)

### 2.1 ApiCode（枚举）

```python
class ApiCode(Enum):
    success  # 操作成功
    fail     # 操作失败
```

### 2.2 ApiReturnModel（API 返回模型）

统一的 API 返回结构，所有 `NetSession` 方法均返回此类型。

| 字段 | 类型 | 说明 |
|------|------|------|
| `code` | `int` | 业务状态码（0/200=成功，-1=网络异常，2=token过期） |
| `api_code` | `int` | HTTP 状态码或业务码 |
| `api_code_enum` | `ApiCode` | 成功/失败枚举 |
| `msg` | `str` | 错误消息 |
| `data` | `Any` | 响应数据（类型取决于具体方法） |

**使用示例**：

```python
result = session.login("user", "pass")
if result.api_code_enum == ApiCode.success:
    token = result.data["authorization"]
else:
    print(f"登录失败: {result.msg}")
```

### 2.3 DeviceModel（设备信息）

| 字段 | 类型 | 说明 |
|------|------|------|
| `os` | `str` | 伪装的操作系统版本号（如 "Android 13"） |
| `type` | `str` | 伪装的设备型号（如 "MI-ONE PLUS"） |

### 2.4 UserInfoModel（用户信息）

| 字段 | 类型 | 说明 |
|------|------|------|
| `user_name` | `str` | 用户名 |
| `password` | `str` | 密码 |
| `uuid` | `str` | 设备 UUID |
| `authorization` | `str` | Bearer 授权令牌 |
| `device` | `DeviceModel` | 设备信息 |

### 2.5 FileItemModel（文件/文件夹项）

| 字段 | 类型 | 说明 |
|------|------|------|
| `file_id` | `int` | 文件 ID |
| `file_name` | `str` | 文件名 |
| `_type` | `int` | 类型：0=文件，1=文件夹 |
| `size` | `int` | 文件大小（字节） |
| `create_at` | `datetime` | 创建时间 |
| `update_at` | `datetime` | 更新时间 |
| `hidden` | `bool` | 是否隐藏 |
| `etag` | `str` | 文件 ETag（用于下载） |
| `s3key_flag` | `str` | S3 Key 标识 |
| `content_type` | `str` | 内容类型 |
| `parent_file_id` | `int` | 父文件夹 ID |
| `pin_yin` | `str` | 拼音 |
| `starred_status` | `bool` | 是否星标 |

**关键方法**：

| 方法 | 返回 | 说明 |
|------|------|------|
| `is_dir()` | `bool` | 是否为文件夹（`_type == 1`） |
| `to_json()` | `dict` | 转换为旧格式 dict（键名为 PascalCase） |
| `from_dict(json)` | `FileItemModel` | 从 dict 构造（兼容 PascalCase 和 camelCase 键名） |

### 2.6 FileListData（文件列表数据）

| 字段 | 类型 | 说明 |
|------|------|------|
| `next` | `str` | 下一页游标 |
| `len` | `int` | 本次返回数量 |
| `total` | `int` | 总文件数 |
| `is_first` | `bool` | 是否首页 |
| `info_list` | `list[FileItemModel]` | 文件列表 |

### 2.7 FileListResponse（文件列表响应）

| 字段 | 类型 | 说明 |
|------|------|------|
| `code` | `int` | 状态码 |
| `message` | `str` | 消息 |
| `data` | `FileListData` | 文件列表数据 |

---

## 3. HTTP 会话层 (`app.api.session`)

### 3.1 NetSession

负责所有 123 云盘 HTTP API 请求的核心类。

#### 属性

| 属性 | 类型 | 说明 |
|------|------|------|
| `http` | `requests.Session` | 业务请求 Session，携带鉴权头和设备伪装头 |
| `transfer` | `requests.Session` | 传输专用 Session（下载 CDN + 上传 S3），不携带鉴权头，连接池 16/32 |
| `user_info` | `UserInfoModel \| None` | 当前用户信息 |
| `authorization` | `str` | 当前授权令牌 |
| `headers` | `dict` | 当前完整请求头（只读副本） |

#### set_user_info(user_info: UserInfoModel)

设置用户信息并刷新请求头。

#### 请求头伪装机制

`NetSession` 自动管理两组请求头：

1. **静态请求头**（在 `__init__` 中设置，不会变化）：
   - `accept-encoding`: gzip
   - `content-type`: application/json
   - `platform`: android
   - `devicename`: Xiaomi
   - `host`: www.123pan.com
   - `app-version`: 61
   - `x-app-version`: 2.4.0

2. **动态请求头**（根据 `UserInfoModel` 动态生成）：
   - `user-agent`: `123pan/v2.4.0({os};Xiaomi)`
   - `osversion`: 设备 OS 版本
   - `devicetype`: 设备型号
   - `loginuuid`: 设备 UUID
   - `authorization`: Bearer 令牌

---

### 3.2 API 方法

#### login(user_name, password) → ApiReturnModel

登录 123 云盘账户。

| 参数 | 类型 | 说明 |
|------|------|------|
| `user_name` | `str` | 用户名 |
| `password` | `str` | 密码 |

**返回值 `data`**：

```python
{
    "cookies": dict,        # 从 Set-Cookie 解析的 cookies
    "token": str,           # 原始 token
    "authorization": str,   # "Bearer {token}" 格式的授权头
}
```

**副作用**：更新内部 `_user_info` 并刷新请求头。

**API 端点**：`POST /b/api/user/sign_in`

---

#### get_file_list(file_id=0, reverse=False, trashed=False, page=1, limit=100, retry_login=True) → ApiReturnModel

获取文件列表。

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `file_id` | `int` | `0` | 文件夹 ID（0 为根目录） |
| `reverse` | `bool` | `False` | 是否升序排列（默认降序） |
| `trashed` | `bool` | `False` | 是否获取回收站 |
| `page` | `int` | `1` | 页码 |
| `limit` | `int` | `100` | 每页数量 |
| `retry_login` | `bool` | `True` | token 过期时是否标记为需要重登 |

**返回值 `data`**：`FileListResponse` 对象

**特殊状态码**：`code=2` 表示 token 过期，需重新登录。

**API 端点**：`GET /api/file/list/new`

---

#### get_trash_list(file_id=0) → ApiReturnModel

获取回收站文件列表。等同于 `get_file_list(file_id, trashed=True)`。

---

#### create_dir(dir_name, parent_file_id) → ApiReturnModel

创建文件夹。

| 参数 | 类型 | 说明 |
|------|------|------|
| `dir_name` | `str` | 文件夹名称 |
| `parent_file_id` | `int` | 父文件夹 ID |

**API 端点**：`POST /a/api/file/upload_request`（`type=1`）

---

#### trash_file(file_info, operation=True) → ApiReturnModel

删除或恢复文件。

| 参数 | 类型 | 说明 |
|------|------|------|
| `file_info` | `dict \| FileItemModel` | 文件信息 |
| `operation` | `bool` | `True`=删除，`False`=恢复 |

**API 端点**：`POST /a/api/file/trash`

---

#### restore_file(file_info) → ApiReturnModel

恢复回收站文件。等同于 `trash_file(file_info, operation=False)`。

---

#### get_file_link(file_info) → ApiReturnModel

获取文件下载链接（已解析 302 重定向）。

| 参数 | 类型 | 说明 |
|------|------|------|
| `file_info` | `dict \| FileItemModel` | 文件信息 |

**返回值 `data`**：`str` — 真实下载 URL

**逻辑**：
- 文件（`Type=0`）：调用 `POST /a/api/file/download_info`
- 文件夹（`Type=1`）：调用 `POST /a/api/file/batch_download_info`
- 通过 `_resolve_download_url()` 解析 302 重定向获取最终 CDN 地址

---

#### rename_file(file_id, new_name) → ApiReturnModel

重命名文件或文件夹。

| 参数 | 类型 | 说明 |
|------|------|------|
| `file_id` | `int` | 文件/文件夹 ID |
| `new_name` | `str` | 新名称 |

**API 端点**：`POST /a/api/file/rename`

---

## 4. 业务 API 层 (`app.common.api`)

### 4.1 Pan123

123 云盘业务逻辑封装类，向后兼容旧版代码。**内部委托给 `NetSession`**。

#### 构造方法

```python
Pan123(readfile=True, user_name="", password="", authorization="", input_pwd=False)
```

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `readfile` | `bool` | `True` | 是否从配置文件读取账号信息 |
| `user_name` | `str` | `""` | 用户名（指定账户名时使用） |
| `password` | `str` | `""` | 密码 |
| `authorization` | `str` | `""` | 授权令牌 |
| `input_pwd` | `bool` | `False` | 是否已由用户输入密码 |

**初始化流程**：

1. 随机选择设备型号（`all_device_type`）和系统版本（`all_os_versions`）
2. 生成设备 UUID
3. 若 `readfile=True`，调用 `read_ini()` 从配置文件读取账户信息
4. 同步到 `NetSession`（设置请求头）
5. 调用 `get_dir()` 获取根目录文件列表
6. 若获取失败（token 过期），自动 `login()` 后重试

#### 账户相关

##### login() → int

登录账户。内部调用 `NetSession.login()`。

**返回值**：`200` 成功，其他值表示错误码。

##### save_file()

将当前账户信息保存到配置文件。使用 `ConfigManager.save_account()` 保存到 `accounts` 区块。

##### read_ini(user_name, password, input_pwd, authorization="")

从配置文件读取账户信息。

**读取优先级**：
1. 若指定 `user_name`，查找 `accounts[user_name]`
2. 否则使用 `currentAccount` 指向的账户
3. 若都不存在，尝试旧版顶层字段（兼容迁移）

**恢复的字段**：`userName`、`passWord`、`authorization`、`deviceType`、`osVersion`、`loginuuid`

#### 文件浏览

##### get_dir(save=True) → (code, list)

获取当前目录文件列表，等价于 `get_dir_by_id(self.parent_file_id, save)`。

##### get_dir_by_id(file_id, save=True, all=False, limit=100) → (code, list)

按文件夹 ID 获取文件列表（支持分页）。

| 参数 | 说明 |
|------|------|
| `file_id` | 文件夹 ID |
| `save` | 是否追加到 `self.list`（默认 `True`） |
| `all` | 是否强制获取所有页（默认 `False`，取 3 页） |
| `limit` | 每页数量（默认 100） |

**返回值**：`(状态码, [文件dict列表])`

**分页状态**：
- `self.list`：累计文件列表
- `self.total`：文件总数
- `self.file_page`：下次获取的起始页偏移
- `self.all_file`：是否已获取全部文件

##### cd(dir_num)

按编号进入文件夹。更新 `parent_file_list` 和 `parent_file_id`。

##### cdById(file_id)

按 ID 进入文件夹。

#### 文件操作

##### delete_file(file, by_num=True, operation=True)

删除或恢复文件。内部调用 `NetSession.trash_file()`。

##### rename_file(file_id, new_name) → bool

重命名文件。内部调用 `NetSession.rename_file()`。

##### mkdir(dirname, remakedir=False) → int | None

创建文件夹。内部调用 `NetSession.create_dir()`。

**返回值**：新文件夹的 `FileId`，失败返回 `None`。

#### 下载

##### link_by_fileDetail(file_detail, showlink=True) → str | int

获取文件下载链接。内部调用 `NetSession.get_file_link()`。

##### download_from_url(url, file_name, download_path)

从 URL 下载文件到本地路径。

##### stream_download_by_number(file_number, download_dir, task_id=None, signals=None, task=None) → Path | str

流式下载文件（支持多线程分片）。

**特性**：
- 自动检测 `Accept-Ranges`，大于 2MB 时启用多线程分片下载
- 线程数自动计算（受 `maxDownloadThreads` 设置限制，最大 16）
- 分片先下载到 `.part{N}` 临时文件，完成后合并
- 支持暂停/取消（通过 `task._pause_event`）
- 通过 `signals.progress` 发送进度信号（0-100）

##### download_dir(file_detail, download_path_root)

递归下载整个文件夹。

#### 上传

##### up_load(file_path) → int

上传文件（旧版方法）。支持 5MB 分块上传。

##### upload_file_stream(file_path, dup_choice=1, task_id=None, signals=None, task=None) → str | int

流式上传文件（新版方法）。

**特性**：
- 支持进度回调（`signals.progress`）
- 支持取消（`task.is_cancelled`）
- `dup_choice`：重复文件处理策略（0=覆盖，1=跳过，2=重命名）

#### 分享

##### share(file_id_list, share_pwd="") → str

创建文件分享链接。返回格式：`https://www.123pan.com/s/{ShareKey}`。

#### 回收站

##### recycle()

获取回收站列表，结果存入 `self.recycle_list`。

### 4.2 工具函数

#### format_file_size(size: int) → str

格式化文件大小为可读字符串。

```python
format_file_size(1073741824)  # "1.0 GB"
format_file_size(1048576)     # "1.0 MB"
format_file_size(1024)        # "1.0 KB"
format_file_size(512)         # "512 B"
```

### 4.3 TransferTask（传输任务模型）

| 属性 | 类型 | 说明 |
|------|------|------|
| `id` | `int` | 任务 ID |
| `type` | `str` | 任务类型（"下载"/"上传"） |
| `name` | `str` | 文件名 |
| `size` | `int` | 文件大小（字节） |
| `progress` | `int` | 进度 0-100 |
| `status` | `str` | 状态（"等待中"/"下载中"/"上传中"/"已完成"/"已暂停"/"已取消"/"失败"） |
| `is_paused` | `bool` | 是否暂停 |

### 4.4 TransferTaskManager（传输任务管理器）

线程安全的传输任务管理器。

| 方法 | 说明 |
|------|------|
| `create_task(type, name, size) → int` | 创建任务，返回 task_id |
| `get_task(task_id) → TransferTask` | 获取任务 |
| `update_task(task_id, progress, status)` | 更新进度和/或状态 |
| `cancel_task(task_id) → bool` | 取消任务 |
| `pause_task(task_id) → bool` | 暂停任务 |
| `resume_task(task_id) → bool` | 恢复任务 |
| `remove_task(task_id) → bool` | 移除任务 |
| `get_all_tasks() → list[TransferTask]` | 获取所有任务 |
| `clear_completed_tasks()` | 清除已完成/取消/失败的任务 |

---

## 5. 配置管理 (`app.common.config`)

### 5.1 配置文件位置

| 平台 | 路径 |
|------|------|
| Windows | `%APPDATA%/123pan/config.json` |
| Linux/macOS | `~/.config/123pan/config.json` |

### 5.2 配置文件结构

```json
{
    "currentAccount": "user1",
    "accounts": {
        "user1": {
            "userName": "user1",
            "passWord": "encrypted_password",
            "authorization": "Bearer xxx",
            "deviceType": "MI-ONE PLUS",
            "osVersion": "Android 13",
            "loginuuid": "abc123def456"
        }
    },
    "settings": {
        "defaultDownloadPath": "/home/user/Downloads",
        "askDownloadLocation": true,
        "maxDownloadThreads": 8
    }
}
```

### 5.3 ConfigManager API

#### load_config() → dict

加载配置。自动处理以下情况：
- 配置文件不存在 → 返回默认配置
- 旧版配置（顶层字段） → 自动迁移到 `accounts` 区块
- 配置文件损坏 → 重置为默认配置

#### save_config(config) → bool

保存配置到文件。

#### get_current_account_name() → str

获取当前活跃账户名。

#### get_account(user_name=None) → dict

获取账户信息。不指定 `user_name` 时获取当前账户。

#### get_account_names() → list[str]

获取所有已保存的账户名列表。

#### save_account(user_name, account_info, set_current=True) → bool

保存账户信息。`set_current=True` 时同时设为当前账户。

#### set_current_account(user_name) → bool

切换当前活跃账户。

#### get_setting(key, default=None) → Any

获取设置项。优先从 `settings` 区块读取，对于账户相关字段（`userName`、`passWord`、`authorization` 等）也会从当前账户信息中读取（向后兼容）。

---

## 6. 日志模块 (`app.common.log`)

### 6.1 日志文件位置

| 平台 | 路径 |
|------|------|
| Windows | `%APPDATA%/123pan/123pan.log` |
| Linux/macOS | `~/.config/123pan/123pan.log` |

### 6.2 API

#### get_logger(name="123pan") → Logger

获取 logger 实例。自动配置：
- 日志级别：`DEBUG`
- 输出目标：文件（`123pan.log`）+ 控制台
- 格式：`时间 - 模块名 - 级别 - 消息`
- 防重复添加 handler

**使用示例**：

```python
from app.common.log import get_logger
logger = get_logger(__name__)
logger.info("操作成功")
logger.error(f"操作失败: {e}")
```

#### open_log_file()

用系统默认程序打开日志文件。

---

## 7. 常量定义 (`app.common.const`)

| 常量 | 值 | 说明 |
|------|-----|------|
| `YEAR` | `2026` | 年份 |
| `VERSION` | `"3.0.10"` | 应用版本 |
| `ABOUT_URL` | GitHub 仓库 URL | 关于页面链接 |
| `MAX_STORAGE_CAPACITY` | `10 * 1024⁴` (10TB) | 云盘最大容量 |
| `all_device_type` | `list[str]` | 伪装设备型号列表（500+ 小米设备型号） |
| `all_os_versions` | `list[str]` | 伪装系统版本列表 |

---

## 附录：多账户切换流程

```mermaid
sequenceDiagram
    participant UI as MainWindow
    participant Login as LoginDialog
    participant Pan as Pan123
    participant Session as NetSession
    participant Config as ConfigManager

    UI->>Config: get_current_account_name()
    UI->>Config: get_account(name)
    alt 有保存的账户
        UI->>Pan: Pan123(readfile=True)
        Pan->>Config: load_config() → read_ini()
        Pan->>Session: _sync_to_session()
        Pan->>Session: get_file_list(0)
    else 无账户或 token 过期
        UI->>Login: LoginDialog.exec()
        Login->>Config: get_account_names()
        Login->>Config: get_account(selected)
        Login->>Pan: Pan123(readfile=True, user_name, password)
        Pan->>Session: login(user, pwd)
        Session-->>Pan: ApiReturnModel(authorization)
        Pan->>Config: save_account(name, info)
    end
    UI->>UI: cloud_interface.set_pan(pan)
```

### 账户切换关键点

1. **配置存储**：每个账户独立存储在 `accounts` 区块，`currentAccount` 指向当前活跃账户
2. **设备信息持久化**：每次登录的 `deviceType`、`osVersion`、`loginuuid` 会被保存，下次同账户登录时复用，避免频繁创建新设备
3. **旧版兼容**：首次运行时自动将旧版顶层字段迁移到 `accounts` 区块
4. **用户名恢复**：`read_ini()` 从账户配置中恢复 `userName`，确保 `cloud_interface` 能正确显示用户信息
