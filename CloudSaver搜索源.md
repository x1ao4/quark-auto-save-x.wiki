[CloudSaver](https://github.com/jiangrui1994/CloudSaver) 是一个非常好用的资源搜索服务，支持 Docker 部署，

本项目集成了 CloudSaver 搜索功能，在添加任务时可以智能提示和搜索相关资源，帮助您快速找到想要的资源分享链接。

CloudSaver 和本项目无需部署在同一服务器，**最佳实践为 CloudSaver 部署在能访问国际互联网的服务器上**，或自行设置代理。

## 功能特点

- 智能搜索：输入任务名称时自动搜索相关资源
- 一键导入：点击搜索结果可自动填充分享链接
- 自动过滤：支持自动过滤失效链接，仅显示有效结果

#### 预览：

<img width="800" alt="image" src="https://github.com/user-attachments/assets/c2ee556f-1fd7-4faa-bf7d-6acf41e65390" />

## 配置说明

在系统配置页面的 CloudSaver 区域，需要填写以下信息:

1. **服务器地址**：示例 `http://example.com:8008`
2. **用户名**：CloudSaver 登录用户名
3. **密码**：CloudSaver 登录密码

> 注意: 配置中的 CloudSaver Token 由系统自动获取和更新，无需手动填写。

## 注意事项

1. 搜索结果来自网络公开资源，请自行判断资源的可用性和安全性。
2. 如发现侵权内容，请联系资源发布方。
3. 确保网络能够正常访问配置的 CloudSaver 服务器地址，确保 CloudSaver 能访问国际互联网。
4. 如遇到连接问题，请检查：

   - 服务器地址是否正确
   - 账号密码是否正确
   - 网络连接是否正常

5. 应只使用关键词搜索，避免括号、字符等，均会影响搜索结果的准确性。
