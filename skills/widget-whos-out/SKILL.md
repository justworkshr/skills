---
name: widget-whos-out
description: Build a "Who's Out" phone Home Screen widget from Justworks time-off data, showing who is out today and tomorrow and how many time-off requests are waiting for approval. Use when a Justworks admin asks for a widget, Home Screen view or glanceable card about time off, absences, PTO approvals or who is out.
metadata:
  category: widget
  size: medium
  data: time-off requests, time-off policies, members
  status: beta
---

# Who's Out widget

## What the admin gets
A medium Home Screen widget that answers, at a glance: who is out today, who is out tomorrow, and how many requests are waiting on me. Managers stop leaving requests unapproved and stop asking in Slack who is around.

## Data
1. Use today's date in the admin's time zone.
2. With the Justworks MCP, list time-off requests from today through 7 days ahead (pAPI: List time-off requests, scope `time_off:read`).
3. List members to turn each `member_id` into a preferred first name (pAPI: List members, `member.basic:read`).
4. List time-off policies to turn each `policy_id` into a type (vacation, sick, other).
5. Sort the requests into three groups:
   - **Out today:** `status` is `approved` and today falls between `start_date` and `end_date`.
   - **Tomorrow:** approved, covers tomorrow and does not cover today.
   - **Pending:** `status` is `requested`, any date. Count only.
   Ignore `denied` and cancelled requests.

## Layout (medium)
- Top row: "Out today" with the count on the left, and a "N pending" capsule in the accent color on the right. Hide the capsule when N is 0.
- Up to 3 rows: circular avatar with initials, first name in semibold, policy type in secondary text with an SF Symbol (`airplane` vacation, `cross.case` sick, `star` other). Show "+N more" instead of a 4th row.
- Footer in the secondary label color: "Tomorrow: Rachel".
- When nobody is out: "Everyone's in today" with the `checkmark.circle` symbol.

## Design rules (Apple Human Interface Guidelines for widgets)
- Glanceable first: one clear headline, everything else secondary.
- Rounded SF Pro, tabular figures for numbers, nothing smaller than 11pt.
- Standard 16pt margins, even spacing, corners concentric with the widget's.
- System colors only, with full light and dark mode support. One accent color.
- Never use color as the only signal: pair it with a symbol or a label.
- No logos, borders or decorative chrome.

## Privacy
Show first names and the policy type only. Never show notes, balances or the reason for sick leave.

## Refresh
Refresh a few times a day (morning, midday, end of day). Time off rarely changes faster than that, and every refresh counts toward the admin's plan limits.

## If live data isn't available
If the widget can't use the Justworks connector directly, build it from a snapshot of the data fetched in chat, and tell the admin it won't update on its own until they ask again.

## Testing
[references/sample-data.json](references/sample-data.json) is a fictional company as of 2026-12-17. Expected: out today are Priya (vacation), Diego (sick) and Ben (vacation). Tomorrow adds Rachel. 3 pending.
