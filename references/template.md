# 会议纪要模板

## 标准模板

```markdown
# 会议纪要

## 基本信息
- **主题**：{title}
- **时间**：{date} {time}
- **地点**：{location}
- **主持人**：{host}
- **记录人**：{recorder}
- **参会人**：{attendees}

## 会议背景
{background}

## 议题一：{agenda_1_title}
### 讨论内容
{discussion}

### 结论
{conclusion}

## 议题二：{agenda_2_title}
...

## 决议事项
| 序号 | 决议内容 | 负责人 | 截止时间 |
|------|----------|--------|----------|
| 1 | {action} | {owner} | {deadline} |

## 待办事项
- [ ] {task} @{owner} #{deadline}
- [ ] {task} @{owner} #{deadline}

## 待讨论事项
- {pending_topic}

## 下次会议
- **时间**：{next_date}
- **议题**：{next_agenda}

---
记录人：{recorder}
日期：{date}
```

## 简化模板

适用于快速会议：

```markdown
# {title} - 会议纪要

**时间**：{date}  
**参会**：{attendees}

## 讨论要点
1. {point_1}
2. {point_2}

## 待办事项
- [ ] {task} @{owner} #{deadline}
```

## 决策记录模板

适用于决策型会议：

```markdown
# 决策记录

## 背景
{context}

## 选项
1. {option_1} - 优点：{pros} 缺点：{cons}
2. {option_2} - 优点：{pros} 缺点：{cons}

## 决策
**选择**：{decision}
**理由**：{rationale}
**风险**：{risks}

## 执行计划
{execution_plan}
```
