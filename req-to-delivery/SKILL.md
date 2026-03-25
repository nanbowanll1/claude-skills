---
name: req-to-delivery
description: Full-cycle development workflow skill: accepts a requirement (text or URL), drives superpowers analysis + planning + implementation (no auto-commit), then runs webapp-testing for test case generation and execution, then test-fixing for regression, and finally produces a test report and product usage document. Use this skill when the user submits a feature requirement, bug fix request, or provides a design/requirement link and wants end-to-end delivery with testing and documentation.
---

# Requirement to Delivery

Orchestrates the full development lifecycle from requirement intake to tested delivery with documentation.

**Announce at start:** "Using req-to-delivery skill to drive the full development pipeline."

---

## Pre-flight: Dependency Check

**Run this check first, before doing anything else.**

Check whether each dependency below appears in the current session's available skill list. A skill is available if it is listed in the context (e.g., the system skills list visible to Claude). If any **required** skill is missing, STOP and display the installation guide — do not proceed until the user confirms installation.

### Dependency Table

| Skill | Type | Required / Optional |
|-------|------|---------------------|
| `superpowers:brainstorming` | superpowers plugin | Required |
| `superpowers:writing-plans` | superpowers plugin | Required |
| `superpowers:executing-plans` | superpowers plugin | Required |
| `webapp-testing` | local skill | Required |
| `test-fixing` | built-in skill | Required |
| `playwright-mcp` | local skill + MCP | Optional (only needed for URL-based requirements) |

### If a Required Skill Is Missing

Display this message (substituting the actual missing skill names), then STOP:

---

**缺少必要的 Skill，无法继续执行 req-to-delivery 流程。**

请按照以下步骤安装缺失的依赖：

**缺失：`{skill-name}`**

| Skill | 安装方式 |
|-------|---------|
| `superpowers:brainstorming` / `superpowers:writing-plans` / `superpowers:executing-plans` | 在终端运行：`/plugins install superpowers`，或在 Claude Code 插件市场搜索 `superpowers` 安装 |
| `webapp-testing` | 将 `webapp-testing/` 文件夹放入 `~/.claude/skills/` 目录，重启 Claude Code 生效 |
| `test-fixing` | 该 skill 应内置于 Claude Code。请尝试重启 Claude Code，或更新到最新版本 |

安装完成后，重新启动对话并再次运行 `/req-to-delivery`。

---

### If `playwright-mcp` Is Missing (Optional)

If the user provides a URL as part of their requirement, display this warning and ask how to proceed:

---

**提示：`playwright-mcp` skill 未安装，无法自动爬取需求链接。**

请选择：
1. 将链接内容手动粘贴到对话中，我将直接解析文字需求
2. 安装 `playwright-mcp` 后再继续：
   - 将 `playwright-mcp/` 文件夹放入 `~/.claude/skills/`
   - 在 `~/.claude/settings.json` 的 `mcpServers` 中配置 playwright MCP server
   - 重启 Claude Code

---

Once all required skills are confirmed available (or user has chosen option 1 for playwright-mcp), proceed to Phase 0.

---

## Phase 0: Requirement Intake

### 0.1 Determine Input Type

When the user provides input:

- **Plain text requirement** → proceed directly to Phase 1
- **URL (design mockup / requirement page / Jira / etc.)** → invoke `playwright-mcp` skill to scrape the page content and screenshots before proceeding
  - Use `mcp__playwright__browser_navigate` + `mcp__playwright__browser_snapshot` + `mcp__playwright__browser_take_screenshot` to capture the requirement
  - Extract: feature description, UI layout, field names, validation rules, interaction states
- **Mixed (text + URL)** → scrape URL first, then merge with text

### 0.2 Requirement Summary

After intake, output a structured summary in Chinese:

```
## 需求摘要
- 功能名称：
- 核心目标：
- 主要操作：
- 字段/数据：
- 边界条件：
- 相关截图：（如有）
```

Ask the user: "以上需求理解是否正确？如有偏差请指出，确认后进入开发阶段。"

Wait for user confirmation before proceeding to Phase 1.

---

## Phase 1: Development (Superpowers Chain)

Execute the three superpowers skills in sequence. **No auto-commit at any point.**

### 1.1 Brainstorming
- Invoke `superpowers:brainstorming` skill
- Explore implementation approach, edge cases, technical constraints, UI decisions
- Do NOT start writing code yet

### 1.2 Writing Plans
- Invoke `superpowers:writing-plans` skill
- Produce a detailed implementation plan with numbered tasks
- Plan must include: files to modify, logic changes, UI changes, validation rules
- Save plan to a file (e.g., `plan.md` in the project root or a `/tmp/` path)

### 1.3 Executing Plans
- Invoke `superpowers:executing-plans` skill
- **CRITICAL**: When the executing-plans skill asks about auto-commit, answer **NO** — this skill never auto-commits
- Execute all plan tasks, mark each as completed
- Do NOT invoke `superpowers:finishing-a-development-branch` — stop after all tasks are complete
- Announce: "Phase 1 complete. Implementation done, no commits created."

---

## Phase 2: Testing

### 2.1 Test Case Design
- Invoke `webapp-testing` skill
- Design test cases covering:
  - Happy path (normal successful operations)
  - Validation errors (empty fields, invalid input, boundary values)
  - UI state verification (loading states, success/error messages)
  - Edge cases identified during brainstorming
- Write test cases as Python Playwright scripts

### 2.2 Test Execution
- Run all test scripts
- Capture screenshots for each test case (pass and fail)
- Record: test case ID, name, status (PASS/FAIL), actual result, screenshot path
- If the server is not running, follow webapp-testing's decision tree to start it

### 2.3 Test Results Summary

After all tests run, output a table:

```
| TC-ID | Name | Status | Notes |
|-------|------|--------|-------|
| TC-01 | ...  | PASS   | ...   |
| TC-02 | ...  | FAIL   | ...   |
```

If all tests PASS → skip to Phase 4.
If any tests FAIL → proceed to Phase 3.

---

## Phase 3: Fix and Regression

### 3.1 Fix Failures
- Invoke `test-fixing` skill
- Fix all failing test cases systematically
- After each fix, re-run the specific failing test to verify resolution
- Do NOT commit any changes

### 3.2 Full Regression
- After all fixes are applied, re-run the FULL test suite (all test cases)
- All tests must PASS before proceeding
- If new failures appear, return to 3.1 for those failures

---

## Phase 4: Final Deliverables

### 4.1 Test Report
- Load `references/test_report_template.md`
- Populate with actual test results, defect list, fix summaries, screenshots
- Save as `test_report_{feature_name}_{date}.md` in the project directory or a clearly communicated path
- Present the report to the user

### 4.2 Product Usage Documentation
- Load `references/usage_doc_template.md`
- Write in Chinese
- Cover: feature overview, entry point, step-by-step operations, field descriptions, business rules, FAQs
- Save as `usage_doc_{feature_name}_{date}.md` in the project directory or a clearly communicated path
- Present the document to the user

### 4.3 Delivery Summary

Output a final summary to the user:

```
## 交付完成

### 实现
- 修改文件：{list}
- 未提交（等待您手动 commit）

### 测试
- 测试用例总数：{N}
- 通过：{N} | 失败并修复：{N}
- 通过率：{%}

### 文档
- 测试报告：{path}
- 使用文档：{path}

### 下一步
如需提交代码，请手动执行 git commit。
```

---

## Key Rules

- **Never auto-commit** — the user handles all git commits manually
- **Always wait for requirement confirmation** (Phase 0.2) before starting development
- **Never skip Phase 3** if any test fails — all tests must pass before generating deliverables
- **Write documentation in Chinese** unless the user requests otherwise
- **Use playwright-mcp for URL inputs** — don't ask the user to paste content manually if a URL is provided
- **Save intermediate artifacts** (plan.md, test scripts, screenshots) to accessible paths and tell the user where they are
