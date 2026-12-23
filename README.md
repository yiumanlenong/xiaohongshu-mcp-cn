# xiaohongshu-mcp-cn

小红书 MCP 工具，基于 Playwright 浏览器自动化，支持 MCP 协议与 AI 助手集成。扫码登录后可以搜索、读笔记、看首页推荐，也可以发布图文/视频/文字卡片笔记，点赞、收藏、评论。

## 来源

本仓库由 [luweizheng/xhs-kit](https://github.com/luweizheng/xhs-kit)（MIT 协议）派生。上游自 2026 年 3 月起无新推送，维护者提交的两个修复 PR（登录误判与首页/搜索等待、发布按钮 closed Shadow DOM 点击）长期未处理，因此转到本仓库继续维护。原作者的版权与 MIT 协议保留不变，见 [LICENSE](LICENSE)。

## 相对上游 0.1.3 的修复

- 登录误判：扫码后只看 URL 离开 `/login` 会假成功，保存的 cookies 打开首页仍跳登录墙。现在要求页面不在 `/login` 且 `__INITIAL_STATE__.user.userInfo` 里有真实昵称（Vue ref 需解包 `_value`）才算登录成功，`check_login_status` 与各登录等待循环共用同一判断。
- 首页/搜索返回 0 条：原来只等 2 秒就读数据，慢网络下 `feed.feeds` / `search.feeds` 的 `_value` 约 16 秒才非空。现在等待解包后的数组非空，超时 60 秒不抛错，真正为空时返回 0 条。
- 发布按钮点不到：发布按钮移进了自定义元素 `xhs-publish-btn` 的 closed Shadow DOM，普通选择器够不着，按钮还经常没有布局盒。现在用 CDP 穿透 Shadow DOM 直接调用按钮的 `.click()`，坐标模拟为兜底；点完等发笔记接口回包确认，不凭没抛错判成功。侧栏的“发布笔记”是导航按钮，绝不能当提交按钮。
- 依赖锁定 `mcp>=1.0.0,<2`：本项目使用 `mcp.server.fastmcp`，mcp 2.x 已移除该模块。

以上修复均在真实账号上验证过：登录后首页推荐与搜索能读到内容，图文笔记真实发布成功并出现在创作服务平台笔记管理中。

## ⚠️ 账号风险（务必先读）

小红书没有官方开放接口，本工具是浏览器自动化，属于平台规则所说的“三方工具或脚本（如 AI）自动浏览、查看或发布内容来运营账号”。

维护者实测：多次用 AI 托管发文后，账号被处置，2026-12-19 16:03 至 2026-12-26 16:03 禁止发布笔记、私信互动、发布评论、群聊互动、发布弹幕，流量曝光和商业权益同时受限；平台说明多次违规或情节严重会导致账号封禁。限制期内即使发布接口返回成功，笔记也不会进入笔记管理。

使用建议：

- 只读查询（搜索、读笔记、看推荐）风险相对低，但仍是自动化访问，控制频率。
- 发布、点赞、评论等写操作有明确的账号限制乃至封号风险，频率越像真人越好，不要批量、不要定时连发。
- 重要账号不要用本工具发文；要发就自己手动发，工具只做草稿和查询。

用不用、怎么用，风险自担。

## 安装

```bash
git clone https://github.com/yiumanlenong/xiaohongshu-mcp-cn
cd xiaohongshu-mcp-cn
pip install .
playwright install chromium
```

包名与命令仍为 `xhs-kit`（与上游一致，方便已有配置迁移）。

## 快速开始

1. 首次使用先登录：`xhs-kit login-browser` 弹出浏览器登录，或 `xhs-kit login-qrcode --terminal` 在终端显示二维码扫码登录。
2. 检查登录状态：`xhs-kit status`。
3. 登录成功后即可使用。Cookies 有效期约 7–30 天，过期重新登录。Cookies 文件含登录凭证，不要提交到任何仓库、不要外传。

## MCP 客户端配置

```json
{
  "mcpServers": {
    "xiaohongshu": {
      "command": "xhs-kit",
      "args": ["serve"]
    }
  }
}
```

工具列表（16 个）：`check_login_status`、`login_with_browser`、`get_login_qrcode`、`delete_cookies`、`publish_content`、`publish_text_card`、`publish_with_video`、`debug_publish_content`、`list_feeds`、`search_feeds`、`get_feed_detail`、`get_user_profile`、`like_feed`、`favorite_feed`、`post_comment`、`reply_comment`。

写操作（发布、点赞、收藏、评论）建议逐项人工确认后再执行，理由见上面的账号风险。

## 测试

```bash
pip install -e ".[dev]"
pytest
```

需要浏览器的用例加 `--with-browser`。

## 协议

MIT，见 [LICENSE](LICENSE)。原项目作者 luweizheng。
