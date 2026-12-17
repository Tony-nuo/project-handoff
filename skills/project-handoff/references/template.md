# A single project snapshot

Use the block below for a new note. Replace the guidance with project facts. Translate headings and content to the user's language, keeping the two HTML comments unchanged and on their own lines. Keep each section short. Use “Unknown”, “Not run”, or “None observed” when appropriate. A fact should have one home.

```markdown
<!-- project-handoff:begin -->
# Project handoff

Baseline — project, branch and short commit if available, relevant local changes or a file-level checkpoint.

## 1. Goal and requirements
What must work, for whom, and how will the user recognize success?

## 2. Completed work
What changed and what is the observable result? Distinguish partial work.

## 3. Key files
Which relative paths and symbols should the next person inspect, and why?

## 4. Decisions and reasons
Which choices matter for continuing? Include their reasons when known.

## 5. Verification
Which checks passed or failed, on what evidence, and what is still untested?

## 6. Problems and attempts
How can the problem be reproduced? Which approaches were tried, and what happened?

## 7. Constraints
What must stay intact? What boundaries or pending decisions affect this work?

## 8. Next actions
1. Give the first safe check, the relevant file or behavior, and its expected result.
2. Include a follow-up only when it depends on that result or has a clear priority.
<!-- project-handoff:end -->
```

For Chinese notes use **项目交接** and **当前基线**. The eight headings are **目标与要求**、**已完成的工作**、**关键文件**、**决策与原因**、**验证情况**、**问题与尝试**、**约束条件**、**下一步行动**.

In verification, separate **Passed / 通过**, **Failed / 失败**, and **Unverified / 未验证** as relevant. Name the check and observed result. When only a past report is available, identify it as historical. Code inspection alone cannot establish a passing runtime test.

Text above and below the markers belongs to the user. Keep it outside the snapshot. If a hand-edited note inside the block matters, keep its wording and distinguish it from the assistant's verified claims. Do not add a new snapshot for every session.
