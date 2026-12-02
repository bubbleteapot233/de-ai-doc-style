# de-ai-doc-style

去AI味文档输出规范（Qoder Skill，全局生效）。撰写、生成、润色任何文档材料（Markdown / Word / PPT / Excel / 飞书文档与表格）时自动应用：

- 拒绝黑话套话、AI 过渡腔与翻译腔，直入主题
- 完整主谓宾：谁 + 做了什么/处于什么阶段 + 具体结果
- 数据口径明确：百分比写基准、推算给公式与披露依据、关键节点附英文原文动词
- 表格防吞换行：多条信息统一 `1. 2. 3.` 编号，句号/分号断句，Excel 开 `wrap_text=True`

## 安装

克隆到 Qoder 用户级 skills 目录（全局所有会话可用）：

```bash
git clone https://github.com/bubbleteapot233/de-ai-doc-style ~/.qoder/skills/de-ai-doc-style
```

Windows（Git Bash）路径为 `C:/Users/<用户名>/.qoder/skills/de-ai-doc-style`。安装后重启会话或运行 `/skills reload`，可用 `/skills list` 确认。

## 结构

- `SKILL.md`：触发条件、执行流程、各格式（md/word/ppt/excel）适配规则、持续更新机制
- `references/writing-standard.md`：规范正本（唯一权威版本，含正反改写样例与更新记录）

## 持续更新

对文风提出新要求时，将新规则合并进 `references/writing-standard.md` 并在文末"更新记录"追加日期与变更摘要；每次输出文档前以正本当前内容为准。