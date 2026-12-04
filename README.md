# 微信聊天记录 使用文档

适用于 Windows + 微信 **4.x**（含 4.2.1）。只读内存取密钥、不注入、不修改微信。

## 一、新电脑部署（3 步）

**1. 装 Python 3.8+**（安装时勾选 *Add Python to PATH*；**取密钥**要用**管理员**权限运行）

**2. 装依赖**
```bat
pip install flask flask-cors pycryptodome zstandard pymem psutil
```

**3. 取密钥 → 解密 → 启动**
```bat
python extract_keys_v4.py "D:\Users\<你>\Documents\xwechat_files\<wxid>_xxxx\db_storage"
python decrypt_final_v4.py "D:\Users\<你>\Documents\xwechat_files\<wxid>_xxxx\db_storage"
python api_server.py "D:\Users\<你>\Documents\xwechat_files\<wxid>_xxxx"
```
浏览器打开 **http://127.0.0.1:5050/** 即为可视化界面。

> 服务保持运行时会**每 5 秒自动检测并解密新消息**（微信需保持登录），网页聊天窗口也会自动刷新；也可手动 `POST /api/v1/refresh`。用 `--interval 秒` 改间隔、`--no-watch` 关闭自动刷新。

> **路径直接用引号写全**，不要用 `set DIR=...` + `%DIR%`（那是 cmd 语法，在 Git Bash 里不生效）。
> `extract_keys_v4.py` 必须在微信**已登录**状态下运行。

## 二、可视化界面

- 三栏：**会话 / 联系人 / 群聊**；点开即看聊天（气泡、分页、群成员昵称）
- 日期范围 + 会话内关键词筛选；导出 CSV / TXT
- 顶部搜索框：全库搜消息，关键词高亮
- 深链：`?talker=<ID>` 开会话、`?q=<词>` 搜索、`?tab=chatrooms` 指定页

## 三、API 列表

基址 `http://127.0.0.1:5050`，全部 `GET`，默认返回 JSON（`format=csv|text` 时返回文件/纯文本）。

| 接口 | 说明 | 主要参数 |
|---|---|---|
| `/health` | 健康检查 | — |
| `/api/v1/session` | 会话列表 | `keyword` `limit` `offset` |
| `/api/v1/contact` | 联系人 | `keyword` `limit` `offset` |
| `/api/v1/chatroom` | 群聊列表 | `keyword` `limit` `offset` |
| `/api/v1/chatlog` | **聊天记录** | `talker`(必填,逗号分隔多个) `time`(如 `2026-01-01` 或 `2026-01-01,2026-12-31`) `sender` `keyword` `limit` `offset` `format` |
| `/api/v1/search` | 全库全文搜索 | `keyword`(必填) `limit` `offset` |
| `/api/v1/refresh` | 立即刷新最新消息（POST/GET） | — |

示例：
```bash
curl "http://127.0.0.1:5050/api/v1/session?limit=20"
curl "http://127.0.0.1:5050/api/v1/chatlog?talker=wxid_xxx&limit=50&format=text"
curl "http://127.0.0.1:5050/api/v1/chatlog?talker=12345@chatroom&time=2026-12-01,2026-12-31"
curl "http://127.0.0.1:5050/api/v1/search?keyword=你好&limit=20"
```
> 群聊 ID 形如 `xxx@chatroom`，URL 里 `@` 写 `%40`。

## 四、常见问题

- **`共发现 0 个加密数据库`**：路径没传对（常见于 Git Bash 用了 `%DIR%`）——直接写带引号的完整路径。
- **`已解出 0 个密钥` / `Found 0 unique keys`**：微信没登录，或没用管理员运行。
- **`talker parameter is required`**：`/api/v1/chatlog` 必须带 `?talker=<会话ID>`，可从 `/api/v1/session` 查。

## 五、注意

- 微信**登录状态**下密钥才在内存里；关机/退登后需重跑 `extract_keys_v4.py`。
- `wx4_keys.json` = 全部库原始密钥，**等同隐私**，勿外传（已加入 `.gitignore`）。
- 仅用于**本人账号**的合规备份/分析。
