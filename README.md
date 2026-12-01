# agent-skills

自研 agent skills。每个目录是一个独立可安装的 skill，从 `small-trash` 拆出——OCR 工作台归它，方法论归这里。

## 收录

| skill | 做什么 | 何时触发 |
|---|---|---|
| [`method-harvest/`](method-harvest/) | 把踩过的坑沉淀成 skill：该不该沉淀、沉到哪层、怎么写、怎么改已有 skill | 同一个坑踩第二次；「记住这个」「浪费 token」；任务收尾要沉淀；修改已有 skill |

## method-harvest 是什么

一个面向 agent 的经验沉淀系统。核心是三层递进：

1. **instinct**（一条动作 + 置信度 + 证据，几行）——绝大多数经验停在这层
2. **skill**（多条成熟经验组成的流程，一个文件）——达标才提升
3. **检查**（能被程序判断的规则，一个脚本）——测试守护

铁律是**先跑 baseline**：看 agent 不在场时怎么错，照那个错写。置信度按四条可观察信号涨跌（复发 +0.1、「又来了」跳 0.9、「不对」删、换做法 −0.1），达到 `≥0.9 且 ≥3 次` 才提升成 skill。账本是纯文本 Markdown，跨会话持久化。

详细用法见 [`method-harvest/SKILL.md`](method-harvest/SKILL.md)，安装与维护见 [`method-harvest/README.md`](method-harvest/README.md)。

想先通读一遍再动手，看 [完整解读页](docs/method-harvest-explainer.html)：一个单文件 HTML，讲清边界、闭环、置信度机制、五个命令、文件结构和实战数据。

## 验证

```bash
python3 method-harvest/scripts/test_instinct.py   # 回归测试
python3 method-harvest/scripts/mutate.py          # 变异测试
```

当前状态：回归 30/30、变异 15/15 全抓住。

## 许可

各 skill 自带 LICENSE；仓库级许可见各目录。
