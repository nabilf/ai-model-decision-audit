# AI Model Decision Audit Desktop

A local Windows beta for comparing AI models on a user-supplied CSV workload. It measures accepted-result rate, latency, API cost, and a user-defined business cost of errors, then exports a deployment recommendation.

## Release
Download `AI_Model_Decision_Audit_Desktop_Beta_1.zip` from Releases, extract it, and double-click `START_APP.bat`.

## Input CSV
Required columns: `id,input,expected,segment`.

## Outputs
`checkpoint.jsonl`, `executive_report.html`, `executive_report.json`, `per_instance_results.csv`, and `recommended_policy.json`.

## Privacy
Evaluated prompts are sent to the configured API endpoint and selected model providers. Remove unnecessary sensitive data. Reports remain in the user-selected output folder.
