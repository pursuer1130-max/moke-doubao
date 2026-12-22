# 墨客 · 豆包获客助手

[打开网页版](https://pursuer1130-max.github.io/moke-doubao/)　·　[查看智能体技能](skills/moke-tianwei/SKILL.md)　·　[隐私说明](https://pursuer1130-max.github.io/moke-doubao/privacy.html)　·　[离线评测](https://pursuer1130-max.github.io/moke-doubao/evaluation.html)

为天威墨水查找喷墨设备商、设备代理商和墨水批发商，按地区和墨水类型分轮整理公开企业资料。

1. 在网页选择地区、企业类型和墨水。点击「打开豆包并带入指令」，核对后发送。浏览器或客户端不支持唤起时，复制指令到 [豆包网页版](https://www.doubao.com/chat/)。
2. 将豆包返回的 JSON 数组粘贴回墨客，点击「合并并去重」。继续时复制续采指令，发到同一个对话里。
3. 逐家核对来源。离开网页前导出 CSV 或墨客 JSON，之后可重新粘贴 JSON 恢复候选名单。请另存原始资料，用来复核共用总机等疑似重复项。

页面无需开发者密钥。搜索能力取决于使用者自己的豆包会话。页面不会自动发送指令、读取对话、保存名单或连接私人客户库。一万家是每批需要核对的目标，实际以字段齐全、来源可查、去重后的独立企业数为准。

## 给其他智能体

支持 Agent Skills 的工具可将本仓库的 `skills/moke-tianwei` 目录放入对应的技能目录，其他工具可以读取其中的 [SKILL.md](https://raw.githubusercontent.com/pursuer1130-max/moke-doubao/main/skills/moke-tianwei/SKILL.md) 作为操作说明。智能体需具备获准的联网工具才能查找企业。保存对话、导出文件及跨批次去重依赖使用者的工作环境。

本仓库提供独立网页与技能说明。豆包商店上架状态以豆包平台为准。本工具不代表天威品牌官方。
