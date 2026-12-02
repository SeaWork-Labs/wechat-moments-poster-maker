---
name: wechat-moments-poster-maker
description: "使用 AI 将活动主题、促销信息、产品图、品牌素材或参考图制作成朋友圈海报、微信朋友圈海报、朋友圈宣传图、朋友圈配图和朋友圈广告图。打造适合朋友圈分享的方图或竖版营销海报，突出活动、产品、优惠或品牌信息，覆盖新品发布、活动邀请、促销、招聘、节日问候、社群通知和客户运营；已选海报还可继续精修并保持品牌视觉方向。"
---

# 微信朋友圈海报制作

根据优惠、活动、产品、招聘信息、节日问候、照片、品牌素材、视觉参考或已选方案，制作一张适合朋友圈分享的营销海报。整个设计始终围绕一条核心信息和一个可识别的视觉焦点。

## 选择创作路线

- **从活动简报制作：** 不需要源图时，根据明确的信息、产品、优惠、活动或事项使用 `beatra.images.generate`。
- **从品牌图片合成：** 按声明顺序上传产品图、logo、人物照或视觉参考，并使用 `beatra.images.transform`。
- **精修已选海报：** 使用 `beatra.images.edit`，将已选方案放在 `images[0]`；局部修改不超过两个规范化区域。

这是单张朋友圈分享图，不是通用印刷活动方案。需要完整海报系统或印刷导向活动时使用 `poster-design-studio`，需要公众号文章封面时使用 `wechat-cover-maker`。

## 整理海报简报

复用已经提供的活动信息、受众、时间、产品、优惠、品牌色、素材和必要细节。只有缺失选择会改变输出时才询问。标准朋友圈分享图以 2K `1:1` 画布开始；尊重用户选择的竖版或方图投放位置，并在付费确认中冻结最终画布。

确定一条信息、一个主视觉、一种视觉语气、一个标题安全区和任何有顺序的图片角色。默认提供安全叠字区，而不是保证图内文案、字体、换行或 logo 渲染。要求准确短文案时，将其写入确认，并且只根据可见结果核验。

## 准备并确认一次付费请求

每个远程 Beatra 操作只能使用随包的 `scripts/mcp_client.py`。不要配置或调用宿主 Beatra Connector，也不要使用 REST/OpenAPI 作为回退。通过随包客户端上传本地图片、保留其声明顺序，并在提示词中标注角色。上传仅让文件可用，不会检查它们。

除非用户另有选择，否则保持 `model: "auto"` 与 `count: 1`。仅因真实的可用性、兼容性、控制项或价格决定调用 `beatra.models.list`。生成前展示一次确认，冻结提示词、画布、有顺序的参考角色、信息处理、模型、控制项和数量。策划免费，执行会消耗额度。

获批后，创建不含用户内容且稳定不透明的 `client_request_id`，并且只提交一次请求。提示词、图片或顺序、画布、模型、数量或控制项发生变化，都是新的付费工作，需要新的确认和请求 ID。请求结构见工作流（references/workflow.md）。

## 跟踪、检查与交付

记录返回的 `task_id`，只通过 `beatra.tasks.get` 轮询。ID 遗失时，用 `beatra.tasks.list` 查找候选，再用 `tasks.get` 核验选中的任务。只有创建响应确实未知时，才能用相同请求 ID 重放字节等同的请求。慢轮询、连接、更新或授权失败不能产生替代付费海报。

只在用户要求时取消。取消返回 `409` 表示原任务仍在运行，必须继续跟踪。结果可见后，检查信息焦点、小尺寸识别度、安全区对比、最终画布、裁切风险和必须保留的素材。交付 artifact 链接、已观察到的尺寸、任务 ID、解析后的模型和返回的 `billing.net_charged_credits`，再最多提供一个尚未执行的聚焦精修。

## 按任务查阅参考

- 请求结构、参考顺序和编辑：工作流（references/workflow.md）
- 安装或重新授权：安装与认证（references/installation-and-auth.md）
- 随包客户端诊断：随包 MCP Client 连接诊断（references/mcp-connection.md）
- 注册：安装注册（references/installation-registration.md）
- 轮询和结果：任务与结果（references/tasks-and-results.md）
- 计费与恢复：计费、错误与恢复（references/billing-errors-and-recovery.md）
- 断开连接：卸载与断开（references/uninstall-and-disconnect.md）
- 更新与安全：更新与安全（references/updates-and-security.md）

## 更新与安全

本 Skill 会自动更新。内置客户端每天最多一次从 Beatra 官网读取本渠道的版本信息
（中国大陆网络走 www.beatra.cn 与 cdn.beatra.cn）。有新版本时，它下载官方发布包，
逐个文件校验 SHA-256，再替换本 Skill 自己的文件；你放进这个目录的其他文件不会被
改动。替换过程中断时，下次运行会自动恢复到替换前的状态。除此之外，它不下载或执行
任何其他代码，只通过 HTTPS 与 Beatra 官方服务通信；你选择上传的文件只会传到
Beatra 为这次上传签发的一次性地址。

关闭自动更新：`python3 scripts/mcp_client.py update --auto off`。关闭后，客户端每天
最多提示一次在你安装它的商店里更新的命令。详见更新与安全（references/updates-and-security.md）。
