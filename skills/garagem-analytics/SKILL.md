---
name: garagem-analytics
description: Analyze Garagem operational performance, pipeline cohorts, leads and acquisition, marketing campaigns, CAC/CPL, website traffic, listing interest and team login activity using the connected account's reports. Use for summaries, comparisons, rankings and charts, including reports expressed in Portuguese.
---

# Garagem analytics

Read the connected workspace's reports using live MCP tools. Do not use CRM list pages as complete metric totals, infer hidden data, or write marketing investment rows to answer an analytical question. Observe the access, evidence and workspace rules in ../garagem/SKILL.md.

## Select the right report

| Question                                                                    | Logical tool ID                                                                                             |
| --------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Period KPIs: leads, gains, losses, conversion, inventory and attention      | dashboard.get_performance_report                                                                            |
| Current operational situation and partial health slices                     | dashboard.get_operational_briefing                                                                          |
| Where the deal/listing cohort that STARTED in a period is now               | analytics.get_entity_metrics                                                                                |
| Acquisition costs, CAC and CPL totals or comparison                         | analytics.get_cac_cpl                                                                                       |
| CAC/CPL by channel, with snapshot versus cohort views                       | analytics.get_cac_cpl_matrix                                                                                |
| Spend, acquisition and CAC/CPL over time                                    | analytics.get_cac_cpl_trends                                                                                |
| Campaign totals or campaign ranking                                         | analytics.get_campaign_performance_summary / analytics.list_campaign_performance                            |
| Campaign metric time series                                                 | analytics.get_campaign_performance_trends                                                                   |
| Channel/source/medium/campaign attribution and costs                        | analytics.get_marketing_channel_breakdown                                                                   |
| First-touch channel metrics or comparison                                   | analytics.get_marketing_channel_metrics                                                                     |
| Acquisition evolution by source, medium, campaign, customer type or channel | analytics.get_marketing_channel_trends                                                                      |
| Customers: total, won, active, lost, demand/supply and orphaned records     | analytics.get_marketing_customer_metrics                                                                    |
| Read existing marketing investment totals or rows                           | analytics.get_marketing_investment_summary / analytics.list_marketing_investment_inventory                  |
| Monthly leads by channel over the tool's fixed last-12-month window         | analytics.get_monthly_leads_by_channel                                                                      |
| Active-listing geographic health and property lead interest                 | analytics.get_listing_lead_stats                                                                            |
| Website totals, monthly traffic or daily traffic                            | analytics.get_website_metrics / analytics.get_website_monthly_traffic / analytics.get_website_traffic_trend |
| Resolve a website before filtering                                          | analytics.list_sites                                                                                        |
| Who logged in or is currently active                                        | analytics.get_team_login_activity                                                                           |

Use the schema snapshot in ../garagem/references/tool-contracts.json to understand shapes, then follow the live discovered schema. Do not invoke tools merely named in another tool's description if they are not actually available.

## Periods and scope

- State the exact period and scope used. Use the caller's stated/account timezone. Only use America/Sao_Paulo when that is the account's timezone, the person selects it, or the report explicitly defines it as its default.
- "Last month" means the previous complete calendar month. For dashboard.get_performance_report set period=previous_calendar_month. Use month_to_date for this month and last_n_days plus windowDays for a rolling window within the tool's 1–90-day range.
- Tools with dateRange take {from,to}; website tools use top-level from and to. Use ISO boundaries with offsets or converted UTC, matching each live schema and the report's interval semantics. Do not mix date-only, UTC and local periods across a comparison.
- Do not supply scope IDs, site IDs, campaign IDs, team IDs or user IDs from memory. Resolve them using live tools or omit optional filters. Keep the caller's default authorized scope when not otherwise requested.
- Apply consistent filters and complete intervals when comparing periods. If a comparison is month-to-date versus a completed month, explicitly label the unequal exposure.
- Some marketing reports require marketing_analytics. An entitlement or permission denial is not zero performance. Explain partial availability and do not try another identity or raw invocation to evade it.

## Preserve metric definitions

- Operational period KPIs come from dashboard.get_performance_report. Use metrics[].say and preserve plots[].points exactly for charts. If deterministicOnly=true, return body verbatim.
- analytics.get_entity_metrics is the current state of a start-date COHORT, not period event totals. Never divide its cohort counts by unrelated won/lost events to invent a conversion rate.
- Report loss share and conversion using the supplied definitions and populations. A null conversion due to unresolved status mapping remains unavailable, not zero. Do not invent status IDs to force it.
- Keep spend, revenue, CAC, CPL and ROAS separate. Preserve currency, attribution gaps and snapshot/cohort labels. A missing denominator or untracked spend means unavailable unless the report explicitly returns a valid value.
- When reports disagree, identify each source, its period, filters and metric definition. Flag unresolved differences; do not silently pick a total, average conflicting values, or present the comparison as settled.
- Distinguish CRM leads from website leads, unique visitors from page views, and active customer stock from new customers in a period. Do not add overlapping populations.
- Login activity is an access report, not a production ranking. For "corretores", filter eCorretor=true and loginsNoPeriodo>0 and use resumo.corretoresComLoginNoPeriodo. Do not classify every member as a broker.

## Present the result

Lead with the finding, then a compact table showing period, measure, current value and comparison where supported. Use only returned numbers and clearly labeled calculations. Retain missing data as unavailable, distinguish it from a successful zero and disclose partial slices.

For charts, preserve report data and labels; do not smooth or invent missing points. Identify which report supports the conclusion. Use source links only when returned or otherwise verified. Frame possible explanations as hypotheses rather than causal findings.

This analytics workflow reads reports only. It does not create marketing investments, buy ads, change budgets, send campaigns, purchase services or process payments. A request for a follow-up task can use the explicitly authorized CRM workflow separately.

## Geographic report coverage

On Claude web, the listing-interest report returns at most the first 50 city/neighborhood groups in report order. When coverage.geoBreakdown.truncated is true, disclose returnedGroups and totalGroups and do not present those rows as the complete geographic distribution. Portfolio totals and monthly trends remain the authoritative full report values; do not recalculate them from the displayed subset.
