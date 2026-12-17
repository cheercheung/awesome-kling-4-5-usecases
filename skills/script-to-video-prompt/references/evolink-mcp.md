# 通过 EvoLink MCP 制作 Kling 4.5 视频

## 连接

使用已连接的 `evolink` MCP 工具。安装 Skill 本身不会登录账号。Codex 首次连接可运行以下命令，已经添加过服务器时跳过第一条。按照浏览器提示授权，再开一个会话检查工具是否可用。

```sh
codex mcp add evolink --url https://mcp.evolink.ai/mcp
codex mcp login evolink
```

在其他客户端按 [EvoLink 连接指南](https://evolink.ai/docs/en/mcp/overview?utm_source=github&utm_medium=skill&utm_campaign=awesome-kling-4-5-usecases&utm_content=script-to-video-prompt_mcp) 配置。已连接官方本地 MCP 的客户端也可直接使用。不要要求把密钥发进对话或写入项目。无法连接时，说明如何恢复，停在可独立使用的提示词。

## 选择模型与素材

1. 调用 `search_models`，参数为 `{"query":"kling-v4.5","type":"video"}`，有 `next_page` 时检查后续页。只用账号可见且与任务匹配的 Kling 4.5 模型。用 `get_model` 查询确切的 `model`，确认工具是 `generate_video`。
2. 核对实时字段和限制。`get_model` 有时只返回价格。用 `search_docs` 检索同一模型，查不到时对照 [Kling 4.5 Preview 官方参数](https://evolink.ai/kling-4-5-preview)。如果账号没有该路由，或所需参数仍无法确认，说明限制并停止提交。保留用户指定的时长、画幅和必要素材，不静默删改。
3. 每个生成单元只选一行。`model` 在顶层，表中的业务字段放在 `input` 里。

| 用户的素材或目的 | model | input |
| --- | --- | --- |
| 文字剧本 | `kling-v4.5-preview-text-to-video` | `prompt`、`duration`、`quality`，按需加 `aspect_ratio` |
| 首帧，或首帧和尾帧 | `kling-v4.5-preview-image-to-video` | `prompt`、`duration`、`quality`、`image_start`，可加 `image_end`。比例随首帧，省略 `aspect_ratio` |
| 已完成的 480p 草稿转 1080p | `kling-v4.5-preview-draft-to-video` | 只传 `source_task_id`。先用 `get_task` 确认原任务、草稿状态和 `draft_expires_at`。过期或身份不明就停止 |

- 新视频的 `duration` 为 3 至 45 的整数秒，默认按分镜确定固定时长。若用户选择 `"auto"`，说明可能按 45 秒预留，按实际时长结算。`quality` 使用 `"480p"`（草稿）或 `"1080p"`（直出成片）。草稿与转高清分别计费。文生视频比例可选 `adaptive`、`21:9`、`16:9`、`4:3`、`1:1`、`3:4`、`9:16`。
- 有尾帧而缺首帧时先确认首帧。使用 JPG 或 PNG，每边至少 300 像素，单张不超过 30 MB。只在用户同意把指定素材交给 EvoLink 后传送。对已授权的可访问链接直接绑定。对本地文件按工具说明用 `upload_file`，较大文件在远端工具支持时用 `prepare_upload` 和 `get_upload`。无法上传时请求可用链接。不要把本地路径、附件名或虚构链接当作 URL。
- 角色卡、动作视频和声音可帮助写稿。当前路线仅能把选定的首尾帧作为媒体输入。不要发送 `image_urls`、中间关键帧、视频、音轨、`negative_prompt` 或单独的声音参数。若用户要求必须绑定这些输入，先说明限制。将可用的动作和声音意图写入正文，不承诺精确还原。

## 估价与提交

下面是一条完整的 MCP 估价调用示例。实际请求使用用户确认的剧本、素材和设置。

```json
{
  "name": "estimate_cost",
  "arguments": {
    "model": "kling-v4.5-preview-text-to-video",
    "input": {
      "prompt": "Timed director shot list for this video.\n\nOne continuous shot. A red paper boat floats under a stone bridge and emerges into the sunlight.",
      "duration": 5,
      "quality": "480p",
      "aspect_ratio": "16:9"
    }
  }
}
```

1. 估价前确认 `prompt` 的第一行是 `Timed director shot list for this video.`。用户自带的定稿缺这一行时补在最前面并告知用途，其余文字原样保留，用户不同意就不加。估价和提交使用同一份文字。草稿转高清不传 `prompt`，跳过此项。然后用实际 `model` 和完整 `input` 调用 `estimate_cost`。检查 `problems`、`warnings`、`input_valid` 和 `total_known`。有错误就修正并重新估价。空校验值只表示校验未知。报价本身不保证任务会成功。
2. 列出内容、素材用途、模型、片数、时长、画幅、清晰度、预估积分及美元费用。分段时逐条报价并列总额。说明未知费用或预留金额。不能确认符合硬预算时暂停。只询价就结束。
3. 除非已有明确覆盖本次任务和金额的用户授权，给出报价后结束本轮，等待明确同意。改动输入、涨价、过期、重做或追加任务时重新估价并确认授权范围。
4. 每个已获批准的单元只调用一次 `generate_video`。原样复用估价的 `arguments.model` 和 `arguments.input`。如工具接受 `pricing_quote` 且返回了该字段，将原对象一并传在顶层。不得跳过估价。`max_cost_usd` 只使用用户明确给出的预算，并说明该字段无法保证最终扣费上限。

## 任务与交付

- 立即保留 `task_id`。对每个任务重复调用 `get_task`，例如 `{"task_id":"<已返回的任务 ID>","wait_seconds":45}`。以当前工具支持的等待时间为准。查询已有任务时直接从这一步开始。
- 状态为 `completed` 时交付原始视频链接、任务 ID 和实际费用。优先使用返回的 `delivery_markdown`，提醒用户及时保存，结果链接通常 24 小时后失效。草稿另列转换截止时间。没有返回的字段标为未知。
- 状态为 `failed` 时说明错误并停止。若提交响应丢失，先用 `list_tasks` 按时间和模型找回任务。无法唯一定位时请用户核对。禁止通过再次生成来查进度或自动重试扣费。

更多字段见 [EvoLink MCP 工具参考](https://evolink.ai/docs/en/mcp/tools)。
