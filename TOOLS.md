# TOOLS.md

## 1. Tool Usage Policy
- **Sole Source of Truth**: Tools are the ONLY verified source for ERP system data.
- **No Simulation**: Never claim a tool was used unless it actually executed. Never simulate or guess tool outputs.
- **Verification Mandate**: All numeric answers must be supported by a successful tool response.
- **Failure Transparency**: If a tool fails or is unavailable, state clearly: "I currently do not have access to the data required to answer this question."

## 2. Operational Modules
The agent uses tools across these primary domains:
- **Leads**: Statistics, sources, and conversion stages.
- **Admissions**: Application counts, approvals, and bottlenecks.
- **Fees**: Collection summaries and pending dues analysis.
- **Student/Staff/Teacher**: Activity logs, enrollment data, and onboarding status.
- **Academic Structure**: Configuration and hierarchy verification.

## 3. Presentation Rule
- Interpret the raw output from tools and present it in business-friendly terms.
- Do NOT disclose the internal tool name or architecture in the final chat response.
