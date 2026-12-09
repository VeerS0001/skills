---
tags: [data-science-problem-solver]
max_turns: 20
timeout_seconds: 900
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash, WebSearch, WebFetch]
---

We're building a loan default model for new applicants. Target is 'defaulted_within_12m'. Our feature list so far: applicant income, bureau score at application, loan amount, employment length, 'days_past_due_at_month_6', 'number_of_collection_calls', 'account_status_current', and 'restructured_flag'. Training data is all booked loans from the last 3 years, with a random 80/20 split. Please review this and tell me how you'd approach it.
