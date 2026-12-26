# LeakProof Ledger analysis report

Date: 26 Dec 2026, Africa/Lagos. Entrant: Joshua Eze, University of Ilorin, solo.

## Question
What was knowable at decision time, and which columns leak the answer?

## Verified and unverified
Verified: X post by Shelley lists $1,700 Winter Data Science Hackathon by Gradient Learnings, Colab notebook, analysis report, 3 minute video, solo or one teammate, deadline Jan 3 2027. Official Unstop event ID 1839499 exists and registration route exists. Signed in to Unstop as stillj046@gmail.com, registration not submitted because mobile, city, gender not supplied.
Unverified: Nigeria eligibility, payout route, exact rubric, AI/IP rules, past winners, organizer dataset fields. Secondary listing says dataset shared Jan 2, treat as unconfirmed until official brief confirms. No fake data claims are made.

## Method
1. Load CSV, select target.
2. Flag near perfect correlation, ID-like columns, post outcome names, duplicate rows, missingness by target, pure categories, date columns needing time split.
3. Verdict per column: QUARANTINE, INVESTIGATE, or KEEP, with evidence text.
4. In Colab, compare leaky model vs clean model with time split, PR AUC, calibration, and decision cost.

## Synthetic demo finding
Demo data is synthetic and labelled demo only. In the demo, refund_issued and days_late_after_default are post outcome fields and must be quarantined. customer_id is ID-like. signup_date needs a time split. This proves the tool logic, not a real world result.

## Recommendations
Quarantine post outcome fields before modelling. Use time based split for dated data. Report clean model performance only. When organizer dataset arrives Jan 2, rerun notebook top to bottom, replace demo section with real findings, export charts for final report.

## Limits
Name flags need timestamp confirmation from data dictionary. Correlation misses nonlinear leakage. Small samples make pure categories noisy. Eligibility and payout must be confirmed before submission.

## Model runs used
Duck.ai GPT-6 Luna reasoning, Duck.ai Claude Haiku 5.5, Arena gemini-4-hydrogen-high. Exact names recorded 26 Dec 2026.
