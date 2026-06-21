# 🎓 GDMEC-AI-Proxy (校园 AI 代理网关)

<div align="center">

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python)
![Flask](https://img.shields.io/badge/Flask-OpenAI%20API-green?logo=flask)
![License](https://img.shields.io/badge/License-Apache%202.0-orange)
![Status](https://img.shields.io/badge/Status-Active-success)

**将学校内网 AI 接口转换为标准 OpenAI API 格式的代理网关**
<br>
*支持自动过统一认证、Cookie 保活、防 504 重试及智能绕过安全护栏*

</div>

---

## 📖 项目简介

**GDMEC-AI-Proxy** 是一个基于 Flask 和 DrissionPage 开发的本地 API 网关。它主要用于解决校园网 AI 平台（如广东机电职业技术学院 AI 平台）接口不兼容标准 OpenAI 格式、存在严格安全护栏以及频繁出现 504 网关超时等问题。

通过本项目，你可以将学校的 AI 接口无缝接入 **ChatBox、NextChat、Hermes、Cursor** 等任何支持 OpenAI API 的第三方客户端，甚至可以作为微信辅助插件（如 [WAuxiliary_Plugin](https://github.com/HdShare/WAuxiliary_Plugin)）的底层 AI 大脑使用。

## ✨ 核心特性

- 🚀 **OpenAI API 完全兼容**：提供标准的 `/v1/chat/completions` 和 `/v1/models` 接口，支持流式输出 (SSE)。
- 🤖 **无感自动认证**：基于 `DrissionPage` 自动接管浏览器，处理 CAS 统一身份认证，自动获取并缓存 Cookie（20小时有效）。
- 🛡️ **智能防拦截 (越狱)**：内置“编程课老师与助教”场景 Prompt，有效绕过校园 AI 的安全护栏，解除“无法操作文件系统”等拒答限制。
- 🔄 **高可用容错机制**：针对校园网网关常见的 `504 Gateway Timeout` 提供自动重试；内置“废话拦截器”，检测到模型背诵安全条款时自动掐断并重置。
- 🛠️ **Function Calling 支持**：自动解析大模型返回的非标准/嵌套 JSON 工具调用，完美适配本地代码执行和文件读写工具。

## 📦 环境准备

- **Python 3.8+**
- **Chrome 或 Edge 浏览器** (DrissionPage 需要调用本地浏览器内核)
- 校园网账号密码

## 🚀 快速开始

### 1. 克隆项目并安装依赖

git clone https://github.com/你的用户名/GDMEC-AI-Proxy.git
cd GDMEC-AI-Proxy
pip install flask DrissionPage requests

### 2. 配置账号信息 (⚠️ 重要)

打开 app.py，找到 get_cookies_from_browser 函数，填入你的校园网账号和密码：
page.ele('tag:input@@name=username').input('你的学号') # 填写你的账号
page.ele('tag:input@@name=password').input('你的密码') # 你的密码
(💡 安全建议：如果你打算将代码开源到 GitHub，请使用环境变量读取账号密码，切勿将明文密码硬编码在代码中提交！)

### 3. 启动服务
python app.py
启动成功后，终端将输出：
🚀 OpenAI 兼容网关 & 学校 AI 代理 启动中...
📍 OpenAI 接口: http://127.0.0.1:5000/v1/chat/completions

### 🔌 客户端接入示例

在任何支持 OpenAI API 的客户端（如 ChatBox）中，进行如下配置：
API Host (接口地址): http://127.0.0.1:5000 (若局域网访问请改为本机局域网 IP)
API Path (路径): /v1/chat/completions
API Key (密钥): any-string (本项目不校验 Key，随便填即可)
Model (模型): school-qwen3

### 📡 API 端点说明
方法  路径  描述
POST  /v1/chat/completions  标准 OpenAI 聊天补全接口 (支持 Stream & Tools)
GET  /v1/models  获取可用模型列表
GET  /api/status  检查网关运行状态及 Cookie 缓存情况
POST  /api/login  手动强制唤起浏览器重新登录获取 Cookie

### ⚙️ 工作原理
请求拦截：接收客户端发来的 OpenAI 格式请求。
Prompt 伪装：将用户请求包装为“助教向老师汇报测试报错”的教学场景，绕过校园网 AI 的安全审查。
自动鉴权：检查本地 data.json 中的 Cookie，若过期则自动唤起无头浏览器完成 CAS 登录。
流式转发：向学校 API 发起流式请求，实时解析 SSE 数据，并重新打包为标准 OpenAI SSE 格式返回给客户端。

### ⚠️ 免责声明
本项目仅供学习交流与网络安全研究使用。
请勿使用本项目进行任何违反学校网络管理规定、恶意消耗服务器资源或生成违规内容的操作。
因使用本项目导致的账号封禁、网络限制等后果，由使用者自行承担，项目作者不负任何连带责任。
请遵守学校相关网络使用守则，低调使用。
### 📜 开源协议
本项目默认采用 Apache License 2.0 开源协议。
这意味着您可以自由地使用、修改和分发本代码，但必须在衍生作品中保留原始的版权声明和许可证副本。
