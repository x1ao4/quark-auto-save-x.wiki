## 基础信息

### 项目概述
夸克自动转存（Quark Auto Save X，简称 QASX）是一个基于 Flask 的 Web 应用，用于自动化管理夸克网盘文件的转存、重命名、整理等功能。项目支持多种命名模式、过滤规则、插件扩展等高级功能。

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

**响应示例**
```json
{
  "success": true,
  "message": "登录成功"
}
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

**响应示例**
```json
{
  "success": true,
  "data": {
    "tasklist": [
      {
        "taskname": "和平使者",
        "shareurl": "https://pan.quark.cn/s/xxx",
        "savepath": "影视/电视剧/和平使者 (2022)/和平使者 - S02",
        "pattern": "和平使者 - S02E[]",
        "replace": "",
        "enddate": "",
        "addition": {
          "alist_strm_gen": {"auto_gen": true},
          "aria2": {"auto_download": true, "pause": false},
          "emby": {"try_match": true, "media_id": ""}
        },
        "ignore_extension": false,
        "filterwords": "",
        "runweek": [],
        "sequence_naming": "",
        "use_sequence_naming": false,
        "episode_naming": "和平使者 - S02E[]",
        "use_episode_naming": true,
        "calendar_info": {
          "extracted": {
            "show_name": "和平使者",
            "year": "2022",
            "content_type": "tv"
          },
          "match": {
            "matched_show_name": "和平使者",
            "matched_year": "2022",
            "tmdb_id": 110492,
            "latest_season_number": 2
          }
        },
        "content_type": "tv"
      }
    ],
    "config": {
      "cookie": ["_qk_bx_ck_v1=xxx"],
      "push_config": {"QUARK_SIGN_NOTIFY": true},
      "plugins": {
        "emby": {"url": "", "token": ""},
        "aria2": {"host_port": "172.17.0.1:6800", "secret": ""}
      }
    }
  }
}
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
GET /file_list?token=a1b2c3d4e5f6g7h8&folder_id=root&sort_by=file_name&sort_order=asc&page=1&page_size=50
```

**参数说明**
- `token`：API 认证令牌
- `folder_id`：文件夹 ID（默认为 `root`）
- `sort_by`：排序字段（file_name、file_size、modify_date）
- `sort_order`：排序顺序（asc、desc）
- `page`：页码
- `page_size`：每页数量

#### 删除文件
```http
POST /delete_file?token=a1b2c3d4e5f6g7h8
Content-Type: application/json

{
  "file_id": "文件ID",
  "file_name": "文件名",
  "account_index": 0
}
```

#### 移动文件
```http
POST /move_file?token=a1b2c3d4e5f6g7h8
Content-Type: application/json

{
  "file_id": "文件ID",
  "target_folder_id": "目标文件夹ID",
  "account_index": 0
}
```

#### 创建文件夹
```http
POST /create_folder?token=a1b2c3d4e5f6g7h8
Content-Type: application/json

{
  "parent_folder_id": "父文件夹ID",
  "folder_name": "文件夹名"
}
```

#### 批量重命名
```http
POST /batch_rename?token=a1b2c3d4e5f6g7h8
Content-Type: application/json

{
  "files": [
    {
      "file_id": "文件ID",
      "file_name": "原文件名"
    }
  ],
  "pattern": "匹配表达式",
  "replace": "替换表达式",
  "filterwords": "过滤词"
}
```

#### 撤销重命名
```http
POST /undo_rename?token=a1b2c3d4e5f6g7h8
Content-Type: application/json

{
  "save_path": "保存路径",
  "account_index": 0
}
```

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
GET /preview_rename?token=a1b2c3d4e5f6g7h8&folder_id=root&pattern=匹配表达式&replace=替换表达式
```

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
```json
{
  "success": false,
  "message": "错误描述",
  "error_code": "ERROR_CODE"
}
```

**常见错误码**
- `LOGIN_REQUIRED`：需要登录
- `INVALID_PARAMS`：参数无效
- `TASK_NOT_FOUND`：任务不存在
- `FILE_NOT_FOUND`：文件不存在
- `PERMISSION_DENIED`：权限不足
- `QUARK_API_ERROR`：夸克 API 错误
- `PLUGIN_ERROR`：插件执行错误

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
- `PORT`：服务端口

