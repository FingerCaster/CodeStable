---
name: cs-local-memory
description: 管理 `.codestable/local-memory/` 的本机私有记忆索引和 note。适用于当前机器路径、私有工具入口、secret 文件位置、只适合这台机器的约定。触发：用户说"本机记一下"、"本地记住"、"当前机器路径"、"私有工具位置"，或你判断事实不适合进 Git 但以后在这台机器上还会复用。
---

# cs-local-memory

## 启动必读

开始任何判断或动作前，先读 `.codestable/attention.md`。如果 `.codestable/` 不存在，先提示运行 `cs-onboard`。如果 `.codestable/local-memory/LOCAL_MEMORY.md` 存在，再按需读它和相关 note。不要把本机私有事实写进 `attention.md`、`compound/`、`requirements/` 或 `architecture/`。

本技能只管当前机器私有事实，不管团队共享规则。共享长期知识仍走 `cs-note` / `cs-learn` / `cs-trick` / `cs-decide` / `cs-explore`。

---

## 何时用

- 当前机器路径、私有目录、私有工具安装位置、服务缓存目录
- secret 文件路径或操作人专属位置，只记路径，不记值
- 只适用于当前机器或当前操作者的习惯
- 用户明确说“本机记一下”“本地记住”
- 你判断信息不适合进 Git，但以后在这台机器上还会再用

不进本技能的情况：

- 应该进入 `attention.md` 的共享启动硬规则
- 需要长期共享、需要 review、或需要团队都知道的约定
- 3 行以上才能讲清的背景说明
- 密码、Token、Cookie、私钥、账号明文

---

## 流程

### 1. 先看索引

- 读 `.codestable/local-memory/LOCAL_MEMORY.md`
- 按主题找 0 到 3 条最相关的 note
- 如果索引不存在或为空，先创建最小骨架，再写 note

### 2. 先判定归属

如果这条信息其实应该进入共享知识层，改走：

- 一两行启动必读硬规则 → `cs-note`
- 踩坑回顾 → `cs-learn`
- 可复用处方 → `cs-trick`
- 长期规约 / 选型 → `cs-decide`

如果是当前机器私有事实，继续留在本技能。

### 3. 写 note

- 优先更新已有 note，不重复建同主题文件
- 一题一文件，文件名用连字符 slug
- note 里保留 `summary`、`when_to_load`、`updated`、`verify`、`source`
- 路径、配置、命令先按真实环境验证，再写入

### 4. 更新索引

- `LOCAL_MEMORY.md` 只做目录和简短说明
- 新增 note 时，把一句话索引补进去
- 旧 note 失效时，先更新索引再改内容

---

## 写作规则

- 只存机器私有事实，不存共享知识的影子摘要
- 不写 secrets 本体，只写路径或位置约定
- 不写短寿命噪音和一次性日志
- note 保持短，单个文件控制在 300 行以内

推荐 note 头部：

```md
# {title}

summary: 当前机器私有事实的一句话摘要
when_to_load:
- 什么场景要读
updated: YYYY-MM-DD
verify:
- 如何确认仍然有效
source:
- 来源
```

---

## 不做的事

- 不把 local-memory 当共享知识库
- 不把 shared knowledge 复制成双份影子
- 不记录密码、Token、Cookie、私钥、账号明文
- 不在没有验证的情况下把路径当成永远有效

---

## 相关

- `.codestable/reference/local-memory.md`
- `.codestable/reference/system-overview.md`
- `cs-note`
- `cs-onboard`
