# 🎮 Game Design — 游戏策划文档库

> 本项目专注于游戏**叙事设计**：世界观构建、角色设定、背景设定、剧情编写。
> 不涉及代码实现、美术资产制作、关卡数值设计。

## 📁 目录结构

```
game-design/
├── README.md              ← 你在这里
├── CONCEPT.md             ← 游戏概念总纲（一句话说清这是什么游戏）
├── worldbuilding/         ← 世界观
│   ├── OVERVIEW.md        ← 世界观总览
│   ├── HISTORY.md         ← 世界历史与纪元
│   ├── MAGIC-SYSTEM.md    ← 力量/魔法/科技体系
│   └── RULES.md           ← 世界运行规则
├── locations/             ← 地点与场景
│   └── TEMPLATE.md        ← 地点描述模板
├── factions/              ← 阵营与势力
│   └── TEMPLATE.md        ← 阵营描述模板
├── characters/            ← 角色设定
│   ├── TEMPLATE.md        ← 角色卡模板
│   └── NPC-TEMPLATE.md    ← NPC 模板
├── story/                 ← 剧情
│   ├── OUTLINE.md         ← 主线剧情大纲
│   ├── ACT-TEMPLATE.md    ← 章节模板
│   └── SIDE-QUESTS.md     ← 支线任务
└── assets/
    └── references/        ← 参考图、mood board
```

## 🚀 使用方法

1. 先填写 `CONCEPT.md` — 确定游戏核心概念
2. 然后搭建 `worldbuilding/` — 世界观是一切的基础
3. 在世界观基础上创建 `factions/` 和 `locations/`
4. 设计 `characters/` — 角色要根植于世界
5. 最后编写 `story/` — 剧情是世界+角色的产物

## 📝 约定

- 每个角色/地点/阵营一个独立 `.md` 文件
- 文件名用英文（方便索引），内容用中文
- 涉及剧透的内容用 `> ⚠️ SPOILER` 标注
- 设定变更时在文件末尾追加变更记录
