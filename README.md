# make-knowledge-cards

## 项目解决什么问题

`make-knowledge-cards` 是一个 Codex Skill，用来把文章里的关键信息整理成便于逐条复习的知识卡片，省去手动筛选要点、合并重复内容和编写自测题的步骤。

## 主要功能

- 接收用户粘贴的正文，或读取用户指定的本地 Markdown（`.md`）和纯文本（`.txt`）文件。
- 提取重要知识点，合并重复表述，保留影响结论的适用条件和数字。通常输出 5～8 张，原文不足以支持 5 张时按实际要点数量输出。
- 在对话中返回 Markdown 卡片。每张卡包含标题、核心知识和简明解释，最后附原文中的例子或一道可根据原文回答的自测题。

网页抓取、PDF、Anki 和图形界面暂未支持。

## 安装方法

将项目保存在本地，确保可以使用 Codex。在项目根目录打开 PowerShell，把完整的 Skill 目录复制到项目级的 `.agents/skills/` 下。运行此 Skill 只需 Codex。

```powershell
New-Item -ItemType Directory -Force -Path '.agents/skills' | Out-Null
Copy-Item -LiteralPath 'skills/make-knowledge-cards' -Destination '.agents/skills' -Recurse
```

安装后的入口是 `.agents/skills/make-knowledge-cards/SKILL.md`，界面配置随目录一起复制。如果 Codex 尚未显示该 Skill，重启 Codex 后从项目根目录打开。 [官方 Skill 安装与查找说明](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

## 使用方法

在项目中打开 Codex，从 Skill 选择器选中「知识卡片」，或使用 `$make-knowledge-cards` 调用。

- **粘贴正文** 输入「`$make-knowledge-cards` 请把下面的文章整理成知识卡片」，然后粘贴正文。
- **读取本地文件** 输入「`$make-knowledge-cards` 请把 `notes/自习室.txt` 整理成知识卡片」，并将路径替换成实际可读取的文件路径。

也可以直接让 Codex 按本项目的 Skill 文件处理正文或本地文件路径。 [查看 SKILL.md](skills/make-knowledge-cards/SKILL.md)

## 输入输出示例

**输入**

> 自习室每周三闭馆。借出的钥匙须在当日 20:00 前归还，归还地点为一楼值班台。请注意，周三不开放。

**输出**

这段原文有两个独立知识点，因此输出两张卡片。

### 自习室每周三闭馆

- **核心知识** 自习室每周三闭馆。
- **简明解释** 这项闭馆安排每周重复。
- **自测问题** 自习室每周哪一天闭馆？

### 钥匙须当日归还

- **核心知识** 借出的钥匙须在当日 20:00 前归还到一楼值班台。
- **简明解释** 归还钥匙有两个条件，分别是当日的截止时间和指定的归还地点。
- **自测问题** 钥匙须在当天几点前归还？归还到哪里？
