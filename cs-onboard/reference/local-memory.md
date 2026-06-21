# 本机私有记忆层

本文是 `cs-onboard` 复制到项目 `.codestable/reference/local-memory.md` 的源模板。它定义 `.codestable/local-memory/` 的用途和边界。

## 1. 定位

- `attention.md`：CodeStable 启动必读的共享硬规则。
- `local-memory/`：当前机器私有事实，只解决这台机器才用得到的信息。
- `reference/`、`requirements/`、`architecture/`、`compound/`：可提交、可共享的长期知识。
- `features/`、`issues/`、`roadmap/`、`refactors/`：工作流过程产物，不是记忆层。

一句话区分：

- `attention.md`：每次进入 CodeStable 都要知道。
- `local-memory/`：这台机器才用得到。
- `reference/` / `compound/`：整理后可共享。
- workflow docs：本次具体事情的过程记录。

## 2. 目录结构

```text
.codestable/local-memory/
  LOCAL_MEMORY.md
  notes/
```

- `LOCAL_MEMORY.md`：索引，只记“有什么”和“何时读”。
- `notes/`：具体 note，一题一文件。

## 3. 何时读

- 任务依赖当前机器路径、本机工具安装目录、私有服务目录、secret 文件位置。
- 用户明确说“本机记一下”“本地记住”。
- 你判断某事实不适合进 Git，但以后在这台机器上还会再用。
- 你需要核对本机环境是否和旧 note 一致。

默认不读：

- 单文件小改、纯代码问题、一次性命令。
- 用户明确要求只看当前文件或不要历史上下文。
- 任务关注共享规则，不关注本机事实。

## 4. 读法

1. 先读 `attention.md`。
2. 如果任务依赖私有事实，再读 `LOCAL_MEMORY.md`。
3. 从索引里挑 0 到 3 条相关 note。
4. 把 note 当作当前机器快照，涉及路径、命令、配置时仍回到真实环境确认。

## 5. 何时写

- 用户明确要求记到本机。
- 信息只适用于当前机器或当前操作者。
- 未来在这台机器上大概率还会用到。
- 已经有 note，但需要更新而不是新建。

不写：

- 密码、token、cookie、私钥、账号明文。
- 一次性临时 ID、噪音错误、短寿命日志。
- 已经属于共享长期知识或项目硬规则的内容。

## 6. note 结构

推荐字段：

- `summary`
- `when_to_load`
- `updated`
- `verify`
- `source`

建议格式：

```md
# {title}

summary: ...
when_to_load:
- ...
updated: YYYY-MM-DD
verify:
- ...
source:
- ...
```

## 7. 维护规则

- 索引优先，先更新 `LOCAL_MEMORY.md` 再补 note。
- 同一主题优先更新已有 note，不要反复新建。
- 只存机器私有事实，不把 shared knowledge 复制一份。
- 事实一旦失效，更新或删除对应 note。
- 单个 note 控制在 300 行以内。

## 8. 相关

- `.codestable/reference/shared-conventions.md`
- `.codestable/reference/system-overview.md`
- `cs-local-memory`
- `cs-note`
