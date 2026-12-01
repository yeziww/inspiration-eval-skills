# 灵感广场做同款评分 Skills

三个独立评分 Skill，对比模板原文件、用户需求及材料、最终产出文件。

| 组件 | Skill | 评分维度 |
|---|---|---|
| 文字 | [inspiration-word-eval](skills/inspiration-word-eval/SKILL.md) | 样式、内容、耗时 |
| 演示 | [inspiration-slide-eval](skills/inspiration-slide-eval/SKILL.md) | 样式、版式、内容、耗时 |
| 表格 | [inspiration-sheet-eval](skills/inspiration-sheet-eval/SKILL.md) | 样式、内容、耗时 |

## 拉取

```bash
git clone https://github.com/yeziww/inspiration-eval-skills.git
```

## 安装

每个 Skill 使用标准 `skills/技能名/SKILL.md` 结构。克隆只下载文件；安装时将所需技能目录复制到 `~/.codex/skills/`，然后开启新会话。也可以向 Codex 发送：

```text
$skill-installer 从 yeziww/inspiration-eval-skills 的 main 分支安装：
skills/inspiration-word-eval
skills/inspiration-slide-eval
skills/inspiration-sheet-eval
```

## 使用与版本

提供模板原文件、用户需求及材料、最终产出文件；耗时评分可使用日志或人工提供的实际耗时，并注明来源；跑批应预先冻结时间基准，案例复盘可按用户明确补充的目标时间试算。可用性作为交付门槛，不额外加权。

当前版本为 0.2-draft，权重和耗时分档尚未经过真实跑批校准。演示版参考原 PPT 评测包的判断思想，重新组织流程，并调整了权重与维度边界；并非原包的逐项复刻。

默认依据文件内容、公式、独立复算和可见效果评分。WPS 原生编辑、保存重开及动态联动实测不作为出分或通过的必需条件；仅按需另做专项验收。
