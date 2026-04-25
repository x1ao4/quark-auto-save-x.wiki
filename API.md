## 如何获取 TMDB API 密钥
TMDB API 密钥用于获取电视节目的元数据信息，包括节目海报、剧/季/集的基本信息等。

1. 打开 [TMDB 官网](https://www.themoviedb.org/) 并登录账号（没有账号请先注册）。
2. 点击右上角头像 → **账户设置**。
3. 进入 [API 页面](https://www.themoviedb.org/settings/api)。
4. 点击 **请求 API 密钥** 下方的 **click here**，确认为个人用途。
5. 填写 **Developer Plan** 的申请信息，按实际情况填写信息，填写完毕后点击 **Subscribe** 按钮，即可申请成功。
6. 返回 API 设置页面，在 **API 密钥** 下方复制自己的 API 密钥。
7. 将密钥粘贴到夸克自动转存 → 系统配置 → API → **TMDB API 密钥**输入框并保存。

配置后可自动匹配电视节目、获取海报和基本信息，并在追剧日历中显示节目信息。配置 TMDB API 密钥可大幅提升 QASX 的用户体验，很多自动追剧相关功能都依赖 TMDB 数据，强烈建议配置。

### 注意事项
- API 密钥是免费的，但请合理使用，避免频繁请求。
- 请妥善保管你的 API 密钥，不要泄露给他人。
- 如果密钥丢失，可以在 TMDB 设置页面重新查看。
- 如果申请被拒绝，可以尝试重新申请或联系 TMDB 支持团队。

## 如何获取 Trakt Client ID
Trakt Client ID 用于获取电视节目的准确播出时间信息，可提高自动追剧的效率和精确度。

1. 打开 [Trakt 官网](https://trakt.tv) 并登录账号（没有账号请先注册）。
2. 将鼠标移至左下角头像处呼出 **Settings** 按钮，点击 → **Settings** → **Advanced** → **Your API Apps**。
3. 点击 **New Application**。
4. 在 **Name** 处填写 QASX，在 **Redirect uri** 处填写 `urn:ietf:wg:oauth:2.0:oob`，点击 **SAVE APP**。
5. 保存成功后，页面会显示你刚创建的应用详情，复制 **Client ID**。
6. 将 Client ID 粘贴到夸克自动转存 → 系统配置 → API → **Trakt Client ID** 输入框并保存。

配置后可获取电视节目的准确播出时间，转换为本地时区显示，并在追剧日历中显示播出时间表。配置 Trakt Client ID 可有效提升任务执行时间的准确度，更及时的反应节目和任务的实时状态，强烈建议配置。

### 注意事项
- Trakt API 是免费的，但请遵守使用条款。
- 请妥善保管你的 Client ID，不要泄露给他人。
- 如果 Client ID 丢失，可以在 Trakt 设置页面的 Your API Apps 页面重新查看。
- 本应用只需要 Client ID，不需要 Client Secret。
- Trakt 的播出时间数据大部分是正确的（海外节目一般是正确的），但也存在一些节目的播出时间是错误的，或者没有播出时间数据的情况（部分国内节目或者节目刚开播），对于这些节目，你可以通过「编辑元数据」纠正播出时间，或者添加自定义播出时间，你可以到节目的原始播出平台或者官方账号（如微博）上查找节目的准确播出时间。

## QASX API

### 项目概述
夸克自动转存（Quark Auto Save X，简称 QASX）是一个基于 Flask 的 Web 应用，用于自动化管理夸克网盘文件的转存、重命名、整理等功能。项目支持多种命名模式、过滤规则、插件扩展等高级功能。（API 文档是使用 AI 生成的，但接口应该都是正确的，我测试了一些 GET 接口，基本没问题，也许部分参数会有细微差异，仅供参考）

### 技术栈
- **后端框架**：Flask
- **数据库**：SQLite
- **任务调度**：APScheduler
- **前端**：Vue.js 2 + Bootstrap
- **部署方式**：Docker

### 版本信息
- **项目版本**：基于 Cp0204/quark-auto-save:0.5.3.1 修改
- **Python 版本**：3.7+
- **默认端口**：5005
- **默认管理地址**：http://yourhost:5005

## 接口说明

**认证说明**：除登录接口外，所有 API 接口都需要进行身份认证。QASX 使用基于 Token 的认证机制，Token 由用户名和密码通过加密生成，具有以下特点：
- **固定性**：Token 由用户名密码生成，未修改用户名密码的前提下永不过期
- **唯一性**：每个用户名密码组合对应唯一的 Token
- **安全性**：Token 不可直接修改，只能通过修改用户名密码来更新

支持以下三种认证方式：
1. **URL 参数**：`?token=your_token`（推荐用于 API 调用）
2. **Session Cookie**：通过登录后的 session cookie
3. **请求头**：`Authorization: Bearer your_token`

以下接口示例中统一使用 URL 参数方式，这是三方开发接入的推荐方式。

### 认证相关接口

#### 登录接口
```http
POST /login
Content-Type: application/x-www-form-urlencoded

username=admin&password=admin
```

#### 登出接口
```http
GET /logout
```

#### 获取 API Token
用户登录夸克自动转存的 WebUI 后，可在「系统配置」的 QASX API 部分查看并复制自己的 Token。Token 用于身份鉴权，请妥善保管。泄漏 Token 可能导致夸克 Cookie 暴露，从而泄漏网盘隐私文件。（下文示例中将使用 a1b2c3d4e5f6g7h8 作为 Token）

### 任务管理接口

#### 获取任务列表
```http
GET /data?token=a1b2c3d4e5f6g7h8
```

#### 添加任务
```http
POST /api/add_task?token=a1b2c3d4e5f6g7h8
Content-Type: application/json

{
  "taskname": "新任务",
  "shareurl": "https://pan.quark.cn/s/xxx",
  "savepath": "目标路径",
  "pattern": "匹配表达式",
  "replace": "替换表达式",
  "filterwords": "过滤词",
  "addition": {
    "emby": {"try_match": true},
    "aria2": {"auto_download": true}
  }
}
```

#### 获取相关资源
```http
GET /task_suggestions?token=a1b2c3d4e5f6g7h8&q=搜索关键词
```

**参数说明**
- `q`：搜索关键词
  - 系统会优先使用本地配置的搜索源（CloudSaver、PanSou 等），当本地搜索源不可用时，会自动回退到网络公开搜索

#### 获取任务最新信息
```http
GET /task_latest_info?token=a1b2c3d4e5f6g7h8
```

#### 更新配置
```http
POST /update?token=a1b2c3d4e5f6g7h8
Content-Type: application/json

{
  "tasklist": [...],
  "config": {...}
}
```

#### 立即执行任务
```http
POST /run_script_now?token=a1b2c3d4e5f6g7h8
Content-Type: application/json

{
  "tasklist": ["任务名称1", "任务名称2"]
}
```

### 文件管理接口

#### 获取文件列表
```http
GET /file_list?token=a1b2c3d4e5f6g7h8&folder_id=root&sort_by=file_name&sort_order=asc&page=1&page_size=50&account_index=0&force_refresh=false
```

**参数说明**
- `token`：API 认证令牌
- `folder_id`：文件夹 ID（默认为 `root`）
- `sort_by`：排序字段（file_name、file_size、modify_date）
- `sort_order`：排序顺序（asc、desc）
- `page`：页码
- `page_size`：每页数量
- `account_index`：账号索引（默认为 0，支持多账号）
- `force_refresh`：是否强制刷新缓存（默认为 false）

#### 删除文件
```http
POST /delete_file?token=a1b2c3d4e5f6g7h8
Content-Type: application/json

{
  "fid": "文件ID",
  "file_name": "文件名",
  "account_index": 0,
  "delete_records": false,
  "save_path": "保存路径"
}
```

**参数说明**
- `fid`：文件 ID（必填）
- `file_name`：文件名（可选）
- `account_index`：账号索引（默认为 0）
- `delete_records`：是否同时删除转存记录（可选，默认为 false）
- `save_path`：保存路径（删除记录时需要）

#### 移动文件
```http
POST /move_file?token=a1b2c3d4e5f6g7h8
Content-Type: application/json

{
  "file_ids": ["文件ID1", "文件ID2"],
  "target_folder_id": "目标文件夹ID",
  "account_index": 0
}
```

**参数说明**
- `file_ids`：文件 ID 数组（必填）
- `target_folder_id`：目标文件夹 ID（必填）
- `account_index`：账号索引（默认为 0）

#### 创建文件夹
```http
POST /create_folder?token=a1b2c3d4e5f6g7h8
Content-Type: application/json

{
  "parent_folder_id": "父文件夹ID",
  "folder_name": "文件夹名",
  "account_index": 0
}
```

**参数说明**
- `parent_folder_id`：父文件夹 ID（必填）
- `folder_name`：文件夹名（可选，默认为 `新建文件夹`）
- `account_index`：账号索引（默认为 0）

#### 批量重命名
```http
POST /batch_rename?token=a1b2c3d4e5f6g7h8
Content-Type: application/json

{
  "files": [
    {
      "file_id": "文件ID",
      "file_name": "原文件名",
      "new_name": "新文件名"
    }
  ],
  "pattern": "匹配表达式",
  "replace": "替换表达式",
  "filterwords": "过滤词",
  "account_index": 0,
  "save_path": "保存路径"
}
```

**参数说明**
- `files`：文件列表（必填）
  - `file_id`：文件 ID
  - `file_name`：原文件名
  - `new_name`：新文件名
- `pattern`：匹配表达式（可选）
- `replace`：替换表达式（可选）
- `filterwords`：过滤词（可选）
- `account_index`：账号索引（默认为 0）
- `save_path`：保存路径（可选）

#### 撤销重命名
```http
POST /undo_rename?token=a1b2c3d4e5f6g7h8
Content-Type: application/json

{
  "save_path": "保存路径",
  "account_index": 0
}
```

**参数说明**
- `save_path`：保存路径（必填）
- `account_index`：账号索引（默认为 0）

#### 重置文件夹
```http
POST /reset_folder?token=a1b2c3d4e5f6g7h8
Content-Type: application/json

{
  "save_path": "保存路径",
  "account_index": 0
}
```

**参数说明**
- `save_path`：保存路径（必填）
- `account_index`：账号索引（默认为 0）

### 转存记录接口

#### 获取转存记录
```http
GET /history_records?token=a1b2c3d4e5f6g7h8&page=1&page_size=20&task_name=任务名&start_date=2025-01-01&end_date=2025-01-31
```

#### 删除转存记录
```http
POST /delete_history_records?token=a1b2c3d4e5f6g7h8
Content-Type: application/json

{
  "record_ids": [1, 2, 3]
}
```

#### 删除单条记录
```http
POST /delete_history_record?token=a1b2c3d4e5f6g7h8
Content-Type: application/json

{
  "id": 1
}
```

### 追剧日历接口

#### 获取日历任务
```http
GET /api/calendar/tasks?token=a1b2c3d4e5f6g7h8
```

#### 获取剧集信息
```http
GET /api/calendar/episodes?token=a1b2c3d4e5f6g7h8&start_date=2025-01-01&end_date=2025-01-31
```

#### 获取今日更新
```http
GET /api/calendar/today_updates_local?token=a1b2c3d4e5f6g7h8
```

#### 刷新剧集信息
```http
POST /api/calendar/refresh_episode?token=a1b2c3d4e5f6g7h8
Content-Type: application/json

{
  "tmdb_id": 110492,
  "season_number": 2,
  "episode_number": 1
}
```

#### 刷新节目信息
```http
POST /api/calendar/refresh_show?token=a1b2c3d4e5f6g7h8
Content-Type: application/json

{
  "tmdb_id": 110492
}
```

#### 编辑元数据
```http
POST /api/calendar/edit_metadata?token=a1b2c3d4e5f6g7h8
Content-Type: application/json

{
  "tmdb_id": 110492,
  "field": "status",
  "value": "播出中"
}
```

#### 日历流式更新
```http
GET /api/calendar/stream?token=a1b2c3d4e5f6g7h8
```

**说明**：提供 Server-Sent Events 流式更新，用于实时推送日历变化通知。

#### 同步任务配置
```http
POST /api/calendar/sync_task_config?token=a1b2c3d4e5f6g7h8
Content-Type: application/json
```

**说明**：手动触发任务配置与数据库绑定关系的同步。

#### 同步内容类型
```http
POST /api/calendar/sync_content_type?token=a1b2c3d4e5f6g7h8
Content-Type: application/json
```

**说明**：手动触发内容类型数据同步。

#### 初始化日历数据
```http
POST /api/calendar/bootstrap?token=a1b2c3d4e5f6g7h8
Content-Type: application/json

{
  "tmdb_id": 110492
}
```

**说明**：初始化指定节目的日历数据。

#### 刷新最新季
```http
POST /api/calendar/refresh_latest_season?token=a1b2c3d4e5f6g7h8
Content-Type: application/json

{
  "tmdb_id": 110492
}
```

#### 刷新季信息
```http
POST /api/calendar/refresh_season?token=a1b2c3d4e5f6g7h8
Content-Type: application/json

{
  "tmdb_id": 110492,
  "season_number": 2
}
```

#### 获取节目信息
```http
GET /api/calendar/show_info?token=a1b2c3d4e5f6g7h8&tmdb_id=110492
```

#### 获取本地剧集信息
```http
GET /api/calendar/episodes_local?token=a1b2c3d4e5f6g7h8&tmdb_id=110492&season_number=2
```

#### 清理 TMDB 数据
```http
POST /api/calendar/purge_tmdb?token=a1b2c3d4e5f6g7h8
Content-Type: application/json

{
  "tmdb_id": 110492
}
```

#### 按任务清理
```http
POST /api/calendar/purge_by_task?token=a1b2c3d4e5f6g7h8
Content-Type: application/json

{
  "task_name": "任务名称"
}
```

#### 更新内容类型
```http
POST /api/calendar/update_content_type?token=a1b2c3d4e5f6g7h8
Content-Type: application/json

{
  "tmdb_id": 110492,
  "content_type": "tv"
}
```

#### 获取内容类型
```http
GET /api/calendar/content_types?token=a1b2c3d4e5f6g7h8
```

### 豆瓣接口

#### 获取热门电影
```http
GET /api/douban/movie/recent_hot?token=a1b2c3d4e5f6g7h8
```

#### 获取电影榜单
```http
GET /api/douban/movie/{movie_type}/{sub_category}?token=a1b2c3d4e5f6g7h8
```

**参数说明**
- `movie_type`：电影类型（热门电影、最新电影、豆瓣高分、经典电影）
- `sub_category`：子分类（全部、华语、欧美、韩国、日本）

#### 获取热门电视节目
```http
GET /api/douban/tv/recent_hot?token=a1b2c3d4e5f6g7h8
```

#### 获取电视节目榜单
```http
GET /api/douban/tv/{tv_type}/{sub_category}?token=a1b2c3d4e5f6g7h8
```

**参数说明**
- `tv_type`：电视节目类型
  - `最近热门剧集`：最近热门的电视剧和动画
  - `最近热门综艺`：最近热门的综艺节目
- `sub_category`：子分类
  - `最近热门剧集`：综合、国产剧、欧美剧、日剧、韩剧、动画、纪录片
  - `最近热门综艺`：综合、国内、国外

### 媒体库接口

#### 刷新 Plex 媒体库
```http
POST /refresh_plex_library?token=a1b2c3d4e5f6g7h8
Content-Type: application/json

{
  "task_index": 0
}
```

#### 刷新 Alist 目录
```http
POST /refresh_alist_directory?token=a1b2c3d4e5f6g7h8
Content-Type: application/json

{
  "task_index": 0
}
```

#### 文件管理器刷新 Plex 媒体库
```http
POST /refresh_filemanager_plex_library?token=a1b2c3d4e5f6g7h8
Content-Type: application/json

{
  "folder_path": "/path/to/folder",
  "account_index": 0
}
```

#### 文件管理器刷新 Alist 目录
```http
POST /refresh_filemanager_alist_directory?token=a1b2c3d4e5f6g7h8
Content-Type: application/json

{
  "folder_path": "/path/to/folder",
  "account_index": 0
}
```

### 用户信息接口

#### 获取用户信息
```http
GET /get_user_info?token=a1b2c3d4e5f6g7h8
```

#### 获取账号详情
```http
GET /get_accounts_detail?token=a1b2c3d4e5f6g7h8
```

### 工具接口

#### 获取分享详情
```http
GET /get_share_detail?token=a1b2c3d4e5f6g7h8&shareurl=分享链接
```

#### 获取保存路径详情
```http
GET /get_savepath_detail?token=a1b2c3d4e5f6g7h8&path=路径&account_index=0
```

#### 预览重命名
```http
GET /preview_rename?token=a1b2c3d4e5f6g7h8&folder_id=root&pattern=匹配表达式&replace=替换表达式&naming_mode=regex&include_folders=false&filterwords=&account_index=0
```

**参数说明**
- `folder_id`：文件夹 ID（默认为 root）
- `pattern`：匹配表达式（可选，默认为 .*）
- `replace`：替换表达式（可选）
- `naming_mode`：命名模式（regex/sequence/episode，默认为 regex）
- `include_folders`：是否包含文件夹（默认为 false）
- `filterwords`：过滤词（可选）
- `account_index`：账号索引（默认为 0）

#### 检查重命名记录
```http
GET /api/has_rename_record?token=a1b2c3d4e5f6g7h8&save_path=路径
```

## 错误码说明

### HTTP 状态码
- `200`：请求成功
- `400`：请求参数错误
- `401`：未授权访问
- `403`：禁止访问
- `404`：资源不存在
- `500`：服务器内部错误

### 业务错误码

**标准错误响应格式**
```json
{
  "success": false,
  "message": "错误描述"
}
```

**带错误码的响应格式**（部分接口使用）
```json
{
  "success": false,
  "code": 1,
  "message": "错误描述"
}
```

**常见错误信息**
- `未登录`：需要登录认证
- `缺少必要字段: xxx`：缺少必需参数
- `账号索引无效`：账号索引超出范围
- `任务没有保存路径`：任务配置不完整
- `插件未正确配置`：插件配置错误
- `TMDB API 未配置`：TMDB API 密钥未设置
- `参数无效`：请求参数格式错误
- `文件不存在`：指定文件不存在
- `权限不足`：没有操作权限
- `夸克 API 错误`：夸克网盘 API 调用失败
- `插件执行错误`：插件执行过程中出错

## 使用限制

### 频率限制
- **定时任务**：建议设置间隔不少于 1 小时，避免账号风控
- **API 调用**：无特殊限制，但建议合理控制请求频率
- **文件操作**：批量操作建议分批进行

### 账号限制
- **多账号支持**：支持多个夸克账号，但仅首账号用于转存
- **Cookie 有效期**：需要定期更新 Cookie 以保持登录状态
- **存储空间**：受夸克网盘存储空间限制

### 文件限制
- **文件大小**：受夸克网盘单文件大小限制
- **文件类型**：支持所有夸克网盘支持的文件类型
- **路径长度**：建议路径长度不超过 255 字符

### 插件限制
- **插件数量**：无限制，但过多插件可能影响性能
- **插件配置**：每个插件需要正确配置才能正常工作
- **插件兼容性**：插件需要与当前版本兼容

## 插件系统

### 插件开发
每个插件需要实现以下接口：

```python
class PluginName:
    default_config = {
        "param1": "default_value",
        "param2": ""
    }
    is_active = False
    
    def __init__(self, **kwargs):
        # 初始化插件
        pass
    
    def run(self, task, **kwargs):
        # 执行插件逻辑
        return task  # 可选：返回修改后的任务
```

### 插件配置
插件配置支持两种模式：
- **独立配置**：每个任务单独配置插件参数
- **全局配置**：所有任务使用相同的插件配置

## 配置说明

### 主要配置文件
- `config/quark_config.json`：主配置文件
- `config/data.db`：SQLite 数据库文件
- `config/cache/`：缓存目录（主要缓存任务匹配的电视节目海报）

### 配置结构
```json
{
  "cookie": ["夸克网盘Cookie"],
  "push_config": {
    "QUARK_SIGN_NOTIFY": true
  },
  "tasklist": [
    {
      "taskname": "任务名称",
      "shareurl": "分享链接",
      "savepath": "保存路径",
      "pattern": "匹配表达式",
      "replace": "替换表达式",
      "filterwords": "过滤词",
      "addition": {
        "plugin_name": {
          "param": "value"
        }
      }
    }
  ],
  "plugins": {
    "plugin_name": {
      "param": "value"
    }
  },
  "webui": {
    "username": "admin",
    "password": "admin"
  },
  "crontab": "0 8,18,20 * * *",
  "tmdb_api_key": "TMDB_API密钥"
}
```

### 环境变量
- `WEBUI_USERNAME`：WebUI 用户名
- `WEBUI_PASSWORD`：WebUI 密码
- `PLUGIN_FLAGS`：插件标志，如使用 `-emby,-aria2` 来禁用某些插件
- `PORT`：服务端口，Host 模式可使用此变量更换端口
- `DEBUG`：调试模式开关，可使用 `true` 或 `false` 来开启或关闭，调试模式将输出更详细的日志信息