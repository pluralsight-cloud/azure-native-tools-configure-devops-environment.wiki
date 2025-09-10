# Monitoring and Logs – Further Learning Resources  

## Monitoring Azure DevOps Workflows  
- [Overview of monitoring in Azure](https://learn.microsoft.com/en-us/azure/azure-monitor/overview)  
- [Azure Monitor logs, metrics, and traces](https://learn.microsoft.com/en-us/azure/azure-monitor/data-platform)  
- [What is Azure Log Analytics?](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/log-analytics-overview)  
- [Monitoring your Azure DevOps pipelines](https://learn.microsoft.com/en-us/devops/operate/what-is-monitoring)  

---

## Configure Alerts and Dashboards  
- [Azure Monitor metrics overview](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/data-platform-metrics)  
- [Create and share dashboards in the Azure portal](https://learn.microsoft.com/en-us/azure/azure-portal/azure-portal-dashboards)  
- [Create, view, and manage metric alerts](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-metric-overview)  
- [Azure Monitor action groups](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/action-groups)  

---

## Query Data in Log Analytics  
- [Route resource diagnostic settings to Log Analytics](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/diagnostic-settings)  
- [Log Analytics query overview](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/log-analytics-tutorial)  
- [Kusto Query Language (KQL) overview](https://learn.microsoft.com/en-us/azure/data-explorer/kusto/query/)  
- [Get started with log queries in Azure Monitor Logs](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/get-started-queries?tabs=kql)  

### Demo Commands  

```kusto
// Explore the InsightsMetrics table to see structure and all columns
InsightsMetrics

// Search vs. filter for a specific VM
// 'search' scans all columns and can be slow
search in (InsightsMetrics) "<VM_NAME>"

// 'where' targets the Computer column, more efficient
InsightsMetrics
| where Computer == "<VM_NAME>"

// Limit and sort results
// take returns the first N records, regardless of order
InsightsMetrics
| where Computer == "<VM_NAME>"
| take 5

// top returns N records ordered by a column, here the most recent by timestamp
InsightsMetrics
| where Computer == "<VM_NAME>"
| top 5 by TimeGenerated

// sort orders the entire result set by the column specified
InsightsMetrics
| where Computer == "<VM_NAME>"
| sort by TimeGenerated desc

// Project selected columns to simplify output
// This reduces clutter and makes results easier to read and share
InsightsMetrics
| top 10 by TimeGenerated
| project TimeGenerated, Computer, Name, Val

// Count VM heartbeats in the last hour
// Heartbeat table records VM availability signals
Heartbeat
| where TimeGenerated > ago(1h)
| summarize count() by Computer

// Average CPU utilization by hour over the last 90 days
// Filter for CPU metric, then use summarize + bin() to group values by hour
InsightsMetrics
| where TimeGenerated > ago(90d)
| where Computer == "<VM_NAME>"
| where Namespace == "Processor" and Name == "UtilizationPercentage"
| summarize avg(Val) by bin(TimeGenerated, 1h)
```
