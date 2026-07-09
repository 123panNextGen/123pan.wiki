# 123Pan 项目 API 文档

>[!IMPORTANT]  
>注意：**此文档由AI生成**
>
> 版本：3.1.3 | 最后更新：2026-07-09

---

## 目录

1. [架构总览](#1-架构总览)
2. [数据模型（model.py）](#2-数据模型modelpy)
3. [HTTP 会话层（session.py）](#3-http-会话层sessionpy)
4. [门面类（api.py: Pan123）](#4-门面类apipy-pan123)
5. [服务层（Service）](#5-服务层service)
6. [配置管理（config.py）](#6-配置管理configpy)
7. [凭据加密（credential.py）](#7-凭据加密credentialpy)
8. [速度限制器（speed_limiter.py）](#8-速度限制器speed_limiterpy)
9. [任务与信号系统（tasks/）](#9-任务与信号系统tasks)
10. [常量与设备伪装](#10-常量与设备伪装)
11. [工具函数](#11-工具函数)
12. [测试](#12-测试)

---

## 1. 架构总览

```
┌─────────────────────────────────────────────┐
│                  View 层                     │
│  登录窗口 / 主窗口 / 文件界面 / 传输界面      │
│  禁止直接访问 NetSession，必须通过 Pan123    │
└──────────────────┬──────────────────────────┘
                   │
┌──────────────────▼──────────────────────────┐
│               Tasks 层                       │
│  LoadListTask / DeleteFileTask / ...         │
│  QRunnable 后台任务 + Qt 信号                 │
└──────────────────┬──────────────────────────┘
                   │
┌──────────────────▼──────────────────────────┐
│              Facade: Pan123                  │
│  向后兼容门面，仅做转发，不含业务逻辑          │
└──┬───────────┬───────────┬──────────────────┘
   │           │           │
┌──▼──┐  ┌────▼────┐ ┌───▼──────┐
│Auth │  │  File   │ │Download  │ Upload
│Svc  │  │  Svc    │ │  Svc     │  Svc
└──┬──┘  └────┬────┘ └───┬──────┘  ┌──┬──┘
   │          │          │          │
┌──▼──────────▼──────────▼──────────▼─────────┐
│             NetSession (HTTP 层)              │
│  登录 / 文件列表 / 创建目录 / 删除 / 重命名    │
│  下载链接 / 多线程下载 / URL 重写绕过         │
│  requests.Session + 设备伪装头                │
└─────────────────────────────────────────────┘
```

### 分层职责

| 层 | 目录 | 职责 |
|---|---|---|
| **API** | `api/` | HTTP 请求、数据模型。无业务逻辑 |
| **Service** | `service/` | 业务逻辑编排。无 UI 依赖，禁止 import Qt |
| **Facade** | `common/api.py:Pan123` | 向后兼容门面，仅做转发 |
| **Tasks** | `tasks/` | QRunnable 后台任务 + Qt 信号 |
| **View** | `view/` | PyQt6 界面。不直接访问 NetSession |

---

## 2. 数据模型（model.py）

### 2.1 枚举

```python
class ApiCode(Enum):
    success = auto()  # 成功
    fail = auto()     # 失败
```

### 2.2 ApiReturnModel — 统一返回模型

所有 NetSession 方法均返回此模型。

| 字段 | 类型 | 说明 |
|---|---|---|
| `code` | `int` | 业务状态码：`0`/`200`=成功，`-1`=网络错误，其他为服务端错误码 |
| `api_code` | `int` | HTTP 状态码（200/400/500 等） |
| `api_code_enum` | `ApiCode` | 枚举值 success/fail |
| `msg` | `str` | 错误/提示信息 |
| `data` | `Any` | 响应数据体（类型随 API 而异） |

### 2.3 DeviceModel — 设备信息

```python
@dataclass
class DeviceModel:
    os: str     # 操作系统版本，如 "Android 14"
    type: str   # 设备型号，如 "Xiaomi"
```

### 2.4 UserInfoModel — 用户信息

```python
@dataclass
class UserInfoModel:
    user_name: str       # 用户名/手机号
    password: str        # 密码（明文）
    uuid: str            # 设备唯一标识
    authorization: str   # Bearer token
    device: DeviceModel  # 设备信息
```

### 2.5 FileItemModel — 文件/目录条目

| 字段 | 类型 | JSON 键 | 说明 |
|---|---|---|---|
| `file_id` | `int` | `FileId` | 文件唯一 ID |
| `file_name` | `str` | `FileName` | 文件名 |
| `_type` | `int` | `Type` | 类型：`0`=文件，`1`=文件夹 |
| `size` | `int` | `Size` | 文件大小（字节） |
| `create_at` | `datetime` | `CreateAt` | 创建时间（Unix 时间戳） |
| `update_at` | `datetime` | `UpdateAt` | 更新时间 |
| `hidden` | `bool` | `Hidden` | 是否隐藏 |
| `etag` | `str` | `Etag` | 文件 MD5 标识 |
| `s3key_flag` | `str` | `S3KeyFlag` | S3 存储标记 |
| `content_type` | `str` | `ContentType` | MIME 类型 |
| `parent_file_id` | `int` | `ParentFileId` | 父目录 ID |
| `pin_yin` | `str` | `PinYin` | 拼音索引 |
| `starred_status` | `bool` | `StarredStatus` | 是否星标 |

**关键方法：**

```python
item.is_dir()                    # → bool: 是否为文件夹
item.from_json(json_dict)        # 从 JSON 填充（实例方法）
item.to_json()                   # → dict: 转为 JSON 字典
FileItemModel.from_dict(json)    # 类方法：从字典创建实例（兼容大小写字段名）
```

### 2.6 FileListData — 文件列表分页数据

| 字段 | 类型 | 说明 |
|---|---|---|
| `next` | `str` | 下一页游标（`"-1"` 表示最后一页） |
| `len` | `int` | 当前页条目数 |
| `total` | `int` | 总条目数 |
| `is_first` | `bool` | 是否为首页 |
| `info_list` | `list[FileItemModel]` | 文件条目列表 |

**类方法：** `FileListData.from_dict(json) → FileListData`

### 2.7 FileListResponse — 文件列表完整响应

| 字段 | 类型 | 说明 |
|---|---|---|
| `code` | `int` | 业务码 |
| `message` | `str` | 消息 |
| `data` | `FileListData` | 分页数据 |

**类方法：** `FileListResponse.from_dict(json) → FileListResponse`

---

## 3. HTTP 会话层（session.py）

`NetSession` 是所有 HTTP 请求的底层实现，封装了设备伪装头、鉴权、传输管理等。

### 3.1 初始化

```python
session = NetSession()
```

初始化时自动设置默认请求头：
- `platform: android`
- `devicename: Xiaomi`
- `app-version: 61`
- `x-app-version: 2.4.0`

同时创建两个 Session：
- `_http`：携带鉴权头，用于 API 请求
- `_transfer`：不携带鉴权头，用于下载/上传 CDN 和 S3 传输

### 3.2 属性

| 属性 | 类型 | 说明 |
|---|---|---|
| `http` | `requests.Session` | 公开的 HTTP 会话，可发起任意请求 |
| `transfer` | `requests.Session` | 传输专用会话（下载/上传），不携带鉴权头 |
| `user_info` | `Optional[UserInfoModel]` | 当前用户信息 |
| `authorization` | `str` | Bearer token |
| `headers` | `dict` | 只读的完整请求头副本 |

### 3.3 配置方法

#### set_user_info(user_info)
```python
session.set_user_info(user_info: UserInfoModel)
```
设置用户信息并自动刷新请求头（Authorization、User-Agent 等）。

#### set_multi_thread(enabled, num_threads=4)
```python
session.set_multi_thread(True, num_threads=8)  # 启用 8 线程下载
```
配置多线程下载开关及线程数（1-16）。

#### set_speed_limiter(limiter, is_upload=False)
```python
from app.common.speed_limiter import SpeedLimiter
session.set_speed_limiter(SpeedLimiter(1024), is_upload=False)  # 限速 1MB/s
```
设置速度限制器实例。

#### set_progress_callback(callback)
```python
def on_progress(downloaded: int, total: int):
    print(f"{downloaded}/{total}")
session.set_progress_callback(on_progress)
```

#### set_proxy(proxy_url)
```python
session.set_proxy("http://127.0.0.1:8080")
session.set_proxy("")  # 清除代理
```

#### set_proxy_auth(proxy_type, host, port, username="", password="")
```python
session.set_proxy_auth("socks5", "127.0.0.1", 1080, "user", "pass")
```
支持 `http` 和 `socks5` 类型。

### 3.4 API 方法

所有 API 方法都返回 `ApiReturnModel`。

#### 3.4.1 登录

```python
login(user_name: str, password: str) → ApiReturnModel
```

**端点：** `POST /b/api/user/sign_in`

**请求体：**
```json
{"type": 1, "passport": "手机号", "password": "密码"}
```

**成功响应 data：**
```python
{
    "cookies": {...},
    "token": "...",
    "authorization": "Bearer ..."
}
```

**返回码：** `200`=成功，其他为失败。

#### 3.4.2 获取文件列表

```python
get_file_list(
    file_id=0,          # 文件夹 ID，0 为根目录
    reverse=False,       # 是否反向排序
    trashed=False,       # 是否查询回收站
    page=1,              # 页码
    limit=100,           # 每页限制
    retry_login=True,    # token 过期时是否标记重试
) → ApiReturnModel
```

**端点：** `GET /api/file/list/new`

**成功响应 data：** `FileListResponse` 实例

**返回码：** `0`=成功，`2`=token 过期，`-1`=网络错误。

#### 3.4.3 获取回收站列表

```python
get_trash_list(file_id=0) → ApiReturnModel
```
等同于 `get_file_list(file_id=file_id, trashed=True)`。

#### 3.4.4 创建文件夹

```python
create_dir(dir_name: str, parent_file_id: int) → ApiReturnModel
```

**端点：** `POST /a/api/file/upload_request`

**请求体关键字段：** `{"type": 1, "fileName": "...", "parentFileId": ...}`

**成功 data：** `{"Info": {"FileId": <new_id>}}`

#### 3.4.5 删除/恢复文件

```python
trash_file(file_info: dict | FileItemModel, operation=True) → ApiReturnModel
restore_file(file_info: dict | FileItemModel) → ApiReturnModel  # operation=False
```

**端点：** `POST /a/api/file/trash`

**参数：** `operation=True` 删除，`operation=False` 恢复。

#### 3.4.6 获取下载链接

```python
get_file_link(file_info: dict | FileItemModel) → ApiReturnModel
```

**端点：**
- 文件夹：`POST /a/api/file/batch_download_info`
- 文件：`POST /a/api/file/download_info`

**成功 data：** 经过 URL 重写和解重定向后的真实下载 URL（`str`）。

**关键流程：**
1. 调用官方 API 获取原始下载 URL
2. `_rewrite_download_url(url)` — 模拟 123pan_unlock.js 重写为 web-pro2 代理
3. `_resolve_download_url(url)` — 跟随 302 获取真实下载链接

**下载限制错误码：** `5113`、`5114`（下载流量超限），会尝试自动绕过。

#### 3.4.7 重命名

```python
rename_file(file_id: int, new_name: str) → ApiReturnModel
```

**端点：** `POST /a/api/file/rename`

**请求体：** `{"driveId": 0, "fileId": ..., "fileName": "..."}`

### 3.5 多线程下载

```python
download_file_multithread(
    url: str,
    file_path: Path,
    file_size: int,
    progress_callback=None
) → bool
```

**下载策略：**
1. `file_size == 0` → 直接创建空文件
2. 多线程禁用 或 线程数 ≤1 → 单线程流式下载
3. HEAD 请求检查 Range 支持 → 不支持则回退单线程
4. `file_size < 5MB` → 回退单线程
5. 否则 → `_download_chunked()` 多线程分片下载

**分片下载流程：**
- 每个分片写入独立的 `.partN` 临时文件
- 各线程并发下载，每 0.1s 回调进度
- 完成后按顺序合并分片 → 重命名为目标文件
- 失败自动重试最多 3 次

**临时文件命名：** `文件名.ext.tmp.part0`, `文件名.ext.tmp.part1`, ...

---

## 4. 门面类（api.py: Pan123）

`Pan123` 是向后兼容的门面层。**View 层只能通过 Pan123 访问云盘功能。** 内部将请求转发给各 Service。

### 4.1 初始化

```python
pan = Pan123(
    readfile=True,       # True: 从配置文件读取账号
    user_name="",        # 手动指定用户名
    password="",         # 手动指定密码
    authorization="",    # 手动指定 token
    input_pwd=False,     # 是否交互输入密码
)
```

### 4.2 公开属性

| 属性 | 说明 |
|---|---|
| `pan.list` | 当前目录的文件列表（`list[dict]`） |
| `pan.total` | 当前目录的文件总数 |
| `pan.all_file` | 是否已加载全部文件 |
| `pan.file_page` | 当前分页索引（0 基） |
| `pan.parent_file_id` | 当前目录 ID（0=根目录） |
| `pan.user_name` | 当前用户名 |
| `pan.password` | 当前密码 |
| `pan.authorization` | Bearer token |
| `pan.devicetype` | 设备型号 |
| `pan.osversion` | 系统版本 |
| `pan.loginuuid` | 设备 UUID |

### 4.3 方法

#### 登录与配置

```python
pan.login() → int                          # 登录，返回 200 表示成功
pan.save_file()                            # 保存账号到配置文件
```

#### 文件浏览

```python
pan.get_dir(save=True) → (code, items)
    # 获取当前目录（parent_file_id）的文件列表
    # code=0 成功，code=2 表示 token 过期（内部自动重试登录）
    # items 是新获取的文件条目

pan.get_dir_by_id(file_id, save=True, all=False, limit=100) → (code, items)
    # 同 get_dir，指定文件夹 ID
    # all=True 强制获取全部文件
```

#### 文件操作

```python
pan.mkdir(dirname, remakedir=False) → file_id | None
    # 创建文件夹，返回新文件夹 ID

pan.rename_file(file_id, new_name) → bool
    # 重命名文件/文件夹

pan.delete_file(file, by_num=True, operation=True)
    # 删除文件：by_num=True 按索引，by_num=False 按字典
    # operation=True 删除，operation=False 恢复

pan.share(file_id_list, share_pwd="") → str
    # 创建分享链接，返回分享 URL
```

#### 下载

```python
pan.link_by_fileDetail(file_detail, showlink=True) → str | int
    # 获取文件下载链接，返回 URL 或错误码

pan.download_file(url, file_path, file_size, progress_callback=None) → bool
    # 多线程分片下载文件
```

#### 上传

```python
pan.up_load(file_path) → int | str
    # 上传文件到当前目录（parent_file_id）
    # 返回上传后的文件 ID，或 "已取消"
```

#### Session 配置

```python
pan.set_download_multi_thread(enabled: bool)
pan.set_download_speed_limit(kbps: int)    # 0=不限速
pan.set_upload_speed_limit(kbps: int)
pan.set_download_proxy(proxy_type, host, port, username="", password="")
pan.clear_download_proxy()
```

### 4.4 FileDataManager — 文件数据工具类

```python
FileDataManager.get_file_type_name(file_type)      # 1→"文件夹", 0→"文件"
FileDataManager.format_file_size_value(size)        # 格式化文件大小
FileDataManager.get_file_extension(filename)        # 获取扩展名（含点）
FileDataManager.validate_file_exists(file_path)     # 检查文件是否存在
FileDataManager.is_duplicate_filename(pan, name)    # 检查是否存在同名文件
```

---

## 5. 服务层（Service）

Service 层负责业务逻辑编排，不依赖 Qt。View 层不应直接访问 Service。

### 5.1 AuthService — 认证服务

```python
auth = AuthService(session: NetSession)
```

| 方法 | 说明 |
|---|---|
| `auth.login() → int` | 登录，返回 200 成功；自动提取 token 并保存配置 |
| `auth.save_file()` | 将账号信息（含加密密码）保存到 config.json |
| `auth.read_ini(user_name, password, input_pwd, authorization)` | 从配置文件读取账号，支持参数覆盖 |
| `auth.sync_to_session()` | 将设备/用户信息同步到 NetSession |

**属性：** `devicetype`, `osversion`, `loginuuid`, `user_name`, `password`, `authorization`

### 5.2 FileService — 文件服务

```python
file_svc = FileService(session: NetSession)
```

| 方法 | 返回值 | 说明 |
|---|---|---|
| `get_dir_by_id(file_id, page=0, list_len=0, all=False, limit=100)` | `(code, lists, total, all_file, pages)` | 分页获取文件列表 |
| `show(file_list_len, total, all_file)` | — | 打印文件列表摘要到日志 |
| `mkdir(dirname, file_list, parent_file_id, remakedir=False)` | `(FileId, error_msg)` | 创建文件夹，自动查重 |
| `create_folder(dirname, parent_file_id)` | `(FileId, error_msg)` | 创建文件夹（简化版） |
| `delete_file(file_list, file, by_num=True, operation=True)` | `(success, msg)` | 删除/恢复文件 |
| `rename_file(file_id, new_name)` | `bool` | 重命名文件/文件夹 |
| `delete_file_by_id(file_id, parent_file_id)` | `(success, msg)` | 按 ID 删除 |
| `recycle()` | `list[dict]` | 获取回收站列表 |
| `share(file_id_list, share_pwd="")` | `str` (分享URL) | 创建分享链接 |
| `get_all_things(file_id, dir_ids, file_list, name_dict)` | `(files, dirs, names)` | 递归获取文件夹内所有内容 |
| `download_dir(file_detail, file_list, name_dict, download_path)` | — | 递归下载文件夹 |

**分享创建的 API：** `POST /a/api/share/create`

### 5.3 DownloadService — 下载服务

```python
dl_svc = DownloadService(session: NetSession)
```

| 方法 | 说明 |
|---|---|
| `link_by_fileDetail(file_detail, showlink=True) → str \| int` | 获取下载链接 |
| `download_from_url(url, file_name, download_path="download")` | 单线程下载文件 |
| `set_multi_thread(enabled: bool)` | 开关多线程 |
| `set_download_speed_limit(kbps: int)` | 限速（KB/s） |
| `set_proxy(proxy_type, host, port, username, password)` | 设置代理 |
| `clear_proxy()` | 清除代理 |
| `download_file(url, file_path, file_size, progress_callback) → bool` | 多线程分片下载 |

### 5.4 UploadService — 上传服务

```python
up_svc = UploadService(session: NetSession)
```

| 方法 | 说明 |
|---|---|
| `compute_file_md5(file_path) → str` | 静态方法：计算文件 MD5 |
| `set_upload_speed_limit(kbps: int)` | 限速（KB/s） |
| `up_load(file_path, parent_file_id, dup_choice=0, signals=None, task=None)` | 核心上传方法 |

**上传流程：**
1. 计算文件 MD5
2. `POST /b/api/file/upload_request` — 请求上传，返回 S3 凭证
3. 如文件已存在（code=5060），按 `dup_choice` 策略处理：
   - `0`：提示
   - `1`：覆盖
   - `2`：跳过
4. `POST /b/api/file/s3_list_upload_parts` — 初始化分片
5. 循环：`POST /b/api/file/s3_repare_upload_parts_batch` 获取预签名 URL → `PUT` 上传分片（5MB/片）
6. `POST /b/api/file/s3_complete_multipart_upload` — 完成分片合并
7. `POST /b/api/file/upload_complete` — 确认上传完成

---

## 6. 配置管理（config.py）

### 配置文件路径

| 平台 | 路径 |
|---|---|
| Linux/macOS | `~/.config/123pan/config.json` |
| Windows | `%APPDATA%/123pan/config.json` |

### 配置结构

```json
{
  "currentAccount": "手机号",
  "accounts": {
    "手机号": {
      "userName": "手机号",
      "passWord": "enc:<base64密文>",
      "authorization": "Bearer ...",
      "deviceType": "MI-ONE PLUS",
      "osVersion": "Android 14",
      "loginuuid": "hex..."
    }
  },
  "settings": {
    "defaultDownloadPath": "/home/user/Downloads",
    "askDownloadLocation": true,
    "multiThreadDownload": true,
    "downloadSpeedLimit": 0,
    "uploadSpeedLimit": 0,
    "proxyEnabled": false,
    "proxyType": "http",
    "proxyHost": "",
    "proxyPort": 0,
    "proxyUsername": "",
    "proxyPassword": "",
    "logLevel": "DEBUG"
  }
}
```

### ConfigManager API

```python
ConfigManager.load_config() → dict
    # 加载配置，自动迁移旧版本格式并补全缺失字段

ConfigManager.save_config(config_dict) → bool

ConfigManager.get_current_account_name() → str
    # 返回当前账号名，无则返回 ""

ConfigManager.get_account(user_name=None) → dict
    # 获取指定账号信息，None 则返回当前账号
    # 自动解密密码

ConfigManager.get_account_names() → list[str]
    # 获取所有已保存账号名

ConfigManager.save_account(user_name, account_info, set_current=True) → bool
    # 保存账号，自动加密密码

ConfigManager.set_current_account(user_name) → bool
    # 切换当前账号

ConfigManager.get_setting(key, default=None) → Any
ConfigManager.set_setting(key, value) → bool
```

---

## 7. 凭据加密（credential.py）

使用 AES-256-GCM 加密存储密码，密钥通过 PBKDF2-HMAC-SHA256 从机器标识派生。

### API

```python
encrypt_credential(plaintext: str) → str
    # 加密，返回 "enc:<base64>" 格式

decrypt_credential(ciphertext: str) → str
    # 解密，非加密格式原样返回

encrypt_account_passwords(account_info: dict) → dict
    # 加密账户信息中的密码字段

decrypt_account_passwords(account_info: dict) → dict
    # 解密账户信息中的密码字段
```

### 安全设计

- 密钥文件：`~/.config/123pan/.keyfile`（权限 0600）
- 机器标识由 `platform.node()` + `platform.machine()` + `platform.processor()` + `Path.home()` 组合
- PBKDF2 迭代次数：600,000
- 密钥损坏时自动重新生成

---

## 8. 速度限制器（speed_limiter.py）

基于令牌桶算法的线程安全速度限制器。

```python
limiter = SpeedLimiter(limit_kbps=1024)  # 限速 1MB/s
limiter = SpeedLimiter(0)                # 不限速
```

### API

```python
limiter.consume(bytes_count: int) → float
    # 消费指定字节，返回需等待的秒数
    # 返回 0.0 表示无需等待

limiter.set_limit(limit_kbps: int)
    # 动态调整限速

limiter.limit_kbps → int
    # 只读属性：当前限速值
```

**内部参数：** 令牌桶容量为 2 秒的量，即 `max_tokens = limit_kbps * 2`。

---

## 9. 任务与信号系统（tasks/）

### 9.1 信号定义（signals.py）

```python
class _LoadListSignals(QObject):
    finished = pyqtSignal(list, str)  # (items, error_msg)

class _OpFinishedSignals(QObject):
    finished = pyqtSignal(bool, str, str, str, list, list)
    # (success, name_or_old_name, new_name_or_empty, error_msg, items, folder_items)

class _StorageSignals(QObject):
    finished = pyqtSignal(str)  # (total_size_str)
```

### 9.2 任务类（file_tasks.py）

所有任务继承 `QRunnable`，在后台线程执行。

#### LoadListTask
```python
task = LoadListTask(fetch_method, dir_id, signals)
# 执行 fetch_method(dir_id)，结果通过 signals.finished 发回
```

#### CreateFolderTask
```python
task = CreateFolderTask(pan, folder_name, current_dir_id, signals, file_interface)
# 创建文件夹后自动刷新目录数据
```

#### DeleteFileTask
```python
task = DeleteFileTask(pan, file_id, file_name, current_dir_id, signals, file_interface)
# 删除失败时自动尝试刷新目录后再删除
```

#### RenameFileTask
```python
task = RenameFileTask(pan, file_id, old_name, new_name, current_dir_id, signals, file_interface)
```

#### StorageTask
```python
task = StorageTask(file_interface, signals)
# 统计存储用量
```

---

## 10. 常量与设备伪装

### 常量（const.py）

```python
YEAR = 2026
VERSION = "3.1.3"
ABOUT_URL = "https://github.com/123panNextGen/123pan"
LOG_RETENTION_DAYS = 7
MAX_STORAGE_CAPACITY = 2 * 1024 * 1024 * 1024 * 1024  # 2TB
```

### 设备伪装（data/devices.py）

- `all_device_type`：小米设备型号列表（约 200+ 条）
- `all_os_versions`：Android 系统版本列表

每次初始化时随机选取一个设备型号和系统版本，模拟安卓客户端。

---

## 11. 工具函数

### format_file_size(size: int) → str
```python
from app.common.api import format_file_size
format_file_size(1048576)  # "1.0 MB"
```
支持 B → KB → MB → GB → TB 自动进位。

### check_version() → bool
```python
from app.common.api import check_version
check_version()  # 检查当前版本是否为 GitHub 最新 release
```

---

## 12. 测试

### 运行测试

```shell
uv run pytest                    # 全部测试
uv run pytest -v                 # 详细输出
uv run pytest --cov              # 覆盖率
uv run pytest tests/unit/        # 单元测试
uv run pytest tests/integration/ # 集成测试
uv run pytest -k "test_login"    # 按名称筛选
```

### 测试策略

| 类型 | 目录 | 说明 |
|---|---|---|
| Unit | `tests/unit/` | 纯函数测试，mock 时间/文件系统 |
| Integration | `tests/integration/` | `responses` 库 mock HTTP，不发起真实请求 |

### 现有测试文件

| 文件 | 测试内容 |
|---|---|
| `test_model.py` | FileItemModel / FileListData / FileListResponse 的 from_dict 序列化 |
| `test_config.py` | ConfigManager 读写与迁移 |
| `test_credential.py` | AES-256-GCM 加解密 |
| `test_speed_limiter.py` | 令牌桶限速 |
| `test_session.py` | NetSession HTTP 请求（集成测试） |
| `test_api_utils.py` | format_file_size 等工具函数 |

### Fixture

- `tmp_path`：隔离文件操作
- 模块级变量需在测试中手动覆盖

---

## 附录 A：HTTP API 端点速查

| 方法 | 端点 | 用途 |
|---|---|---|
| POST | `/b/api/user/sign_in` | 登录 |
| GET | `/api/file/list/new` | 文件列表（含回收站） |
| POST | `/a/api/file/upload_request` | 创建文件夹 / 上传请求 |
| POST | `/a/api/file/trash` | 删除/恢复文件 |
| POST | `/a/api/file/rename` | 重命名 |
| POST | `/a/api/file/download_info` | 获取文件下载链接 |
| POST | `/a/api/file/batch_download_info` | 获取文件夹下载链接 |
| POST | `/a/api/share/create` | 创建分享 |
| POST | `/b/api/file/s3_list_upload_parts` | 初始化/列出上传分片 |
| POST | `/b/api/file/s3_repare_upload_parts_batch` | 获取上传预签名 URL |
| POST | `/b/api/file/s3_complete_multipart_upload` | 完成分片上传合并 |
| POST | `/b/api/file/upload_complete` | 确认上传完成 |

## 附录 B：错误码速查

| code | 含义 |
|---|---|
| `0` / `200` | 成功 |
| `2` | Token 过期，需重新登录 |
| `-1` | 网络请求异常 |
| `5060` | 上传文件已存在（触发重复策略） |
| `5113` / `5114` | 下载流量已超出限制（自动绕过） |

## 附录 C：项目结构

```
src/app/
  api/
    model.py           # 数据模型
    session.py         # NetSession HTTP 层
  common/
    api.py             # Pan123 门面 + FileDataManager + 工具函数
    config.py          # ConfigManager
    credential.py      # AES-256-GCM 加密
    speed_limiter.py   # 令牌桶限速器
    const.py           # 常量
    log.py             # 日志
    resource.py        # Qt 资源
    style_sheet.py     # 样式表
  service/
    auth_service.py    # 认证服务
    file_service.py    # 文件服务
    download_service.py # 下载服务
    upload_service.py   # 上传服务
  tasks/
    file_tasks.py      # QRunnable 后台任务
    signals.py          # Qt 信号
  data/
    devices.py         # 设备伪装数据
  view/                 # PyQt6 界面层
```
