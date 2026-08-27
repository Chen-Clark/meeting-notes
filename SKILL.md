---
name: meeting-notes
version: 1.0.0
agent_created: true
slug: meeting-notes
displayName: 会议纪要官 · Meeting Notes
summary: 从转录或要点生成结构化会议纪要
description: Use this skill to turn a meeting transcript, loose bullet points, or a recording text into a clean structured meeting note with attendees, decisions, action items, and owners. Trigger when the user shares meeting text or asks to write minutes, summarize the meeting, or capture decisions.
tags: [meeting, notes, productivity, writing]
license: MIT
homepage: https://github.com/Chen-Clark/meeting-notes
---

## 一句话上手
把会议转录/散点要点整理成「 attendance + 结论 + 待办 + 风险」的标准纪要，事实与待办严格分离，owner 与期限明确。

## 触发场景
- 用户贴来会议录音文字稿、聊天记录或零散笔记，要「整理成纪要」
- 用户说「写个会议纪要 / 总结一下会 / 把决策记下来」
- 关键词：meeting notes、会议纪要、整理会议、决策记录

## 适用 / 不适用
- 适用：周会、评审会、复盘会、客户沟通会
- 不适用：需要逐字稿（那是转录，不是纪要）

## 标准输出结构
```markdown
# 会议纪要 · <主题>
时间：<若提及>  地点/渠道：<若提及>

## 参会人
- 明确提到的人（匿名以角色代替，如「产品负责人」）

## 核心结论（Decisions）
- 达成了什么决定，依据是什么

## 讨论要点（按需）
- 关键分歧、未决项

## 行动项（Action Items）
| 任务 | 负责人 | 期限 | 产出/验收 |
|------|--------|------|-----------|
| ...  | ...    | ...  | ...      |

## 风险 / 待跟进
- 需持续关注的事项
```

## 工作流
1. 抽取参会人（未点名者用角色占位，不杜撰姓名）
2. 区分「已决定 / 在讨论 / 待确认」
3. 把每条待办落成「动词 + 负责人 + 期限 + 验收」
4. 缺失 owner 或期限时显式标「待分配」，不替用户编

## 注意事项
- 事实与待办分离：结论写「结论」，动作写「行动项」
- 不美化、不粉饰冲突；分歧如实记录
- 保密：涉及人事/薪酬/未公开信息的纪要不外流

## 排错
- 转录错漏：关键结论让用户确认后再定稿
- 无参会人信息：用角色占位并提示补充
