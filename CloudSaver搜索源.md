QASX 集成了资源搜索功能，当你在任务配置中输入任务名称，或者在影视发现页面一键创建任务时，都将自动使用已配置的搜索来源进行资源智能搜索，你也可以随时通过任务配置中的资源搜索按钮手动搜索资源，目前支持的搜索来源有：[CloudSaver](https://github.com/jiangrui1994/CloudSaver)、[PanSou](https://github.com/fish2018/pansou)（推荐自行部署）和网络公开搜索（QAS 原作者提供的备用搜索服务）。

## 功能特点

- 智能搜索：输入任务名称时自动搜索相关资源（支持自动去除任务名称中包含的季数信息再进行搜索，推荐仅使用剧名进行搜索，以获取更完整的搜索结果）
- 一键导入：点击搜索结果可自动填充分享链接
- 一键跳转：点击搜索结果中的分享 ID 可跳转资源的夸克分享页面
- 自动过滤：支持自动过滤失效、重复链接，仅显示有效结果

### 预览

<img width="800" alt="image" src="https://github.com/user-attachments/assets/3d07bec1-80d2-46ee-bf8e-5ebe006df0b3" />

## 搜索来源设置

- 位置：系统配置 → 搜索来源
- 可按需开启并填写，留空则不启用该来源

### CloudSaver
- 服务器：CloudSaver 服务器地址，如 `http://192.168.1.100:8008`
- 用户名：CloudSaver 登录用户名
- 密码：CloudSaver 登录密码

CloudSaver 需要自行配置搜索频道，除了自带的频道，还可以在 CloudSaver 的官方文档或者加入 QASX 的交流群来获得更多夸克资源频道。

Docker Compose
```
services:
  cloudsaver:
    image: jiangrui1994/cloudsaver:latest
    container_name: cloudsaver
    volumes:
      - /自定义用户数据的存储目录/cloudsaver/data:/app/data
      - /自定义配置文件的存储目录/cloudsaver/config:/app/config
    ports:
      - 8008:8008
    restart: unless-stopped
```

### PanSou
- 服务器：PanSou 服务器地址，如 `http://192.168.1.100:80`

默认将使用 `https://so.252035.xyz` 作为 PanSou 的服务器地址，这是 PanSou 的官方服务地址（API 调用可能不稳定），为了有更稳定的体验，建议自部署并填写你的服务器地址。PanSou 自带搜索源，无需用户配置搜索源，安装即用。

Docker Compose
```
services:
  pansou:
    image: ghcr.io/fish2018/pansou-web:latest
    container_name: pansou
    ports:
      - 80:80
    restart: unless-stopped
```

## 注意事项

- 搜索结果来自网络公开资源，请自行判断资源的可用性和安全性。
- 如发现侵权内容，请联系资源发布方。
- 请确保网络能够正常访问配置的 CloudSaver 及 PanSou 服务器地址，确保 CloudSaver 能访问国际互联网。
- 如遇连接问题，请检查服务器地址是否正确、账号密码是否正确、网络连接是否正常。
- 应只使用关键词搜索，避免括号、字符等，多余字符会影响搜索结果的准确性。
