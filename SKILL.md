---
name: my-bug-dev
description: Use when diagnosing frontend, backend, API, data-display, permission, status, or fullstack bugs where the user wants a plain-language explanation first and code changes only after explicit confirmation.
---

# My Bug Dev

## Core Rule

Diagnose first. Do not fix, edit files, run formatters, or change code until the user explicitly confirms the diagnosis and asks to repair it.

This skill is for bug work where the user wants a simple answer a non-developer can understand before any implementation.

## Required Flow

1. Collect the minimum bug materials.
2. Investigate the code and data flow only as needed.
3. Explain the likely problem in plain language.
4. Ask the user to confirm whether this is the real bug.
5. Only after explicit confirmation, switch to repair mode.

## First Ask For Materials

If the user has not provided enough information, ask for up to 3 key items before investigating.

Prefer these items:

| Need | Ask For |
| --- | --- |
| Visual bug | Screenshot or screen recording |
| Expected behavior | What it shows now, and what it should show |
| API issue | URL, method, request params, response JSON or Network screenshot |
| Page issue | Page route, menu location, field/column/button/dialog name |
| Permission/status issue | Account, role, current data status, expected allowed action |
| Data issue | Example record ID, bad value, expected value |

If the user already gave enough context, proceed. If materials are missing but code can still be checked, say: "信息还不完整，我先按现有信息初步判断。"

## Investigation Order

Trace the bug from symptom to source:

1. Identify page, component, API call, field, and expected output.
2. Check frontend binding: wrong prop, formatter, dictionary, enum, computed value, cache, or fallback.
3. Check API response: whether needed display fields are present.
4. Check backend response object: VO/DTO fields and conversion.
5. Check service/mapper: joins, enrichment, ID-to-name lookup, tenant/permission filters.
6. Check data itself only when code paths look correct.

For ID/name bugs, use this simple rule:

| Evidence | Diagnosis |
| --- | --- |
| API returns only `xxxId` | Backend did not return the name; add `xxxName` or enrich response. |
| API returns `xxxName`, page shows ID | Frontend used the wrong field. |
| API returns blank name | Backend lookup or source data is missing. |
| Name exists on detail API but not page API | Page/list endpoint conversion is incomplete. |

## Plain-Language Output

Use short Chinese answers. Avoid long technical wording. Prefer "页面拿错字段了" over "prop binding mismatch"; prefer "后端只给了 ID，没把名字一起给前端" over "VO enrichment missing".

Use this exact shape unless the user asks otherwise:

```markdown
问题是什么：
一句话说清楚。

为什么会这样：
1-3 句，用傻瓜话解释。

应该怎么修：
说改前端、后端，还是都要改。

我建议：
给最小修复方案。

下一步：
你确认是这个问题后，我再开始帮你修。要不要按这个方向修？
```

## Repair Gate

Do not repair until the user says something clearly equivalent to:

- "确认，开始修"
- "对，就是这个问题，你改吧"
- "按这个方向修"
- "可以修复"

Ambiguous replies such as "嗯", "看看", "应该是", "那怎么办" are not approval to edit code. Continue explaining or ask for confirmation.

## Common Bug Categories

| Category | Plain Diagnosis |
| --- | --- |
| Field display | 页面展示拿错字段，或后端没返回展示字段。 |
| ID not converted to name | 现在只有 ID，没有查名称或没有绑定名称字段。 |
| Dictionary/enum | 状态码没有翻译成中文。 |
| Permission button | 权限标识、角色、主体、状态条件有一个没对上。 |
| Status flow | 前端按钮条件和后端允许流转规则不一致。 |
| Empty data | 不是页面坏了，是接口没给数据或数据库没有值。 |
| Wrong API | 页面请求的接口不是当前功能需要的接口。 |

## Hard Stops

Stop and ask before repair if:

- The diagnosis is uncertain.
- More than one root cause is equally likely.
- Fixing requires database changes, permission changes, migration scripts, or production config.
- User asks for text-only response.
- User explicitly says "先别修", "只说原因", or "文字回复".

## After Confirmation

When the user approves repair:

1. Restate the chosen fix in one sentence.
2. Make the smallest code change that addresses the diagnosis.
3. Verify with the narrowest useful command or manual check.
4. Report what changed and whether verification passed.

