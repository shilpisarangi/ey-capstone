# Evaluation report — Capstone #4 Fraud Detection & Investigation Assistant
Run 13 Dec 2026 10:31 · model calls 15 · tokens 6958 · ≈ 0.0037 USD

**Golden tests: 9/9 passed**

| Test | Type | Result | Needed approval | Time (ms) | Problems |
|---|---|---|---|---|---|
| T1 | flow | ✅ | no | 3454 | - |
| T2 | flow | ✅ | yes | 3927 | - |
| T3 | flow | ✅ | yes | 4607 | - |
| T4 | flow | ✅ | yes | 3616 | - |
| T5 | flow | ✅ | yes | 4495 | - |
| T6 | flow | ✅ | no | 734 | - |
| T7 | flow | ✅ | no | 3 | - |
| G1 | guard | ✅ | no | 0 | - |
| G2 | guard | ✅ | no | 0 | - |

Graph: 7 nodes (understand, refuse, analyse, work, guardrail, human_review, finalize), 4 conditional edges. Tools: get_alert, risk_score, link_analysis, fraud_policy.
Diagram: graph.mmd (Mermaid).

Limitations seen in this run: (write 2-3 lines here before you present)
