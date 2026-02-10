# Lab Solution: AWS Cost Explorer and Cost Optimization

**Student Name:** ___________________________  
**Date:** ___________________________  
**Lab Completion Time:** ___________ minutes

---

## Part 1: Cost Explorer Setup

### Screenshot 1: Cost Explorer Dashboard
![Cost Explorer](screenshots/01-cost-explorer-dashboard.png)

**Date Cost Explorer enabled (if new):** ___________________________

**Account has usage history:** ☐ Yes ☐ No (If no, practiced with interface)

---

## Part 2: Historical Spending Analysis

### 6-Month Cost Trends

**Screenshot 2: 6-Month Trend**
![6-Month Trend](screenshots/02-6-month-trend.png)

**Total spend (last 6 months):** $__________0_____

**Average monthly:** $_______0________

**Highest month:** _________0_______, $_______0________

**Reason for highest month:**
```
__________________________n/a___________________________________
_____________________________________________________________
```

---

### Daily Cost Analysis

**Screenshot 3: Daily Analysis**
![Daily Costs](screenshots/03-daily-costs.png)

**Observations about daily patterns:**
```
___n/a
```

---

## Part 3: Service-Level Analysis

### Top Cost Drivers

**Screenshot 4: Top Services**
![Top Services](screenshots/04-top-services.png)

**Top 5 Services:**
1. ___________________________: $___0____________
2. ___________________________: $___0____________
3. ___________________________: $___0____________
4. ___________________________: $___0____________
5. ___________________________: $__0_____________

---

### EC2 Cost Breakdown

**Screenshot 5: EC2 Breakdown**
![EC2 Costs](screenshots/05-ec2-breakdown.png)

**Most expensive instance type:** _______0____________________

**Total EC2 cost (last month):** $____0___________

**Percentage of total bill:** _____0______%

**Usage type breakdown:**
- On-Demand: $__________0_____
- Reserved Instances: $_____0__________
- Spot Instances: $________0_______
- Data Transfer: $___0____________

---

### S3 Cost Breakdown

**Screenshot 6: S3 Breakdown**
![S3 Costs](screenshots/06-s3-breakdown.png)

**Total S3 cost:** $___0____________

**Storage cost:** $_____0__________
0
**Request cost:** $_________0______

**Data transfer cost:** $___0

**Storage breakdown by class:**
- Standard: $0
- Intelligent-Tiering: 0
- Glacier: $0
- Other: $0

---

## Part 4: Advanced Filtering

### Cost by Region

**Screenshot 7: Regional Costs**
![Regional Breakdown](screenshots/07-regional-costs.png)

**Most expensive region:** 0

**Cost:** $0

**Are you using resources in regions you don't need?**
```
n/a
```

---

### Cost by Tag

**Screenshot 8: Cost by Tag**
![Tagged Costs](screenshots/08-cost-by-tag.png)

**Tags analyzed:** ☐ Environment ☐ Project ☐ Team ☐ None available yet

**Cost breakdown by tag (if available):**
- Tag key: N/a
---

## Part 5: Cost Allocation Tags

### Activated Tags

         # no tags implemented 

**Screenshot 9: Activated Tags**
![Cost Allocation Tags](screenshots/09-activated-tags.png)

**AWS-Generated tags activated:**
- [ ] aws:createdBy
- [ ] aws:cloudformation:stack-name
- [ ] Other: ___________________________

**Activation date:** ___________________________

---

## Part 6: Custom Reports

### Report 1: Monthly Service Cost Report

**Screenshot 11: Monthly Report**
![Monthly Report](screenshots/11-monthly-report.png)

**Report configuration:**
- Date range: ___________________________
- Granularity: ___________________________
- Group by: ___________________________
- Chart type: ___________________________

---

### Report 2: Top 10 Services

**Screenshot 12: Top Services Pie Chart**
![Top Services Pie](screenshots/12-top-services-pie.png)

**Top 3 services from pie chart:**
1. N/A

---

### Report 3: Daily Cost Monitor

**Screenshot 13: Daily Monitor**
![Daily Monitor](screenshots/13-daily-monitor.png)

**How often will you review this report?**
```
_____________________________________________________________
```

---

## Part 7: Cost Anomaly Detection

### All Services Monitor

**Screenshot 14: Anomaly Detection Monitor**
![Anomaly Monitor](screenshots/14-anomaly-monitor.png)

**Monitor name:** Immediate alert

**Threshold:** $10

**SNS topic:** ___________________________

**Email confirmed:** x Yes ☐ No

---

### Service-Specific Monitor

**Screenshot 15: Service Monitor**
![Service Monitor](screenshots/15-service-monitor.png)

**Services monitored:**
- [x ] EC2
- [x ] S3
- [x ] RDS
- [ ] Other: ___________________________

---

## Part 8: Optimization Opportunities

### AWS Recommendations

**Screenshot 16: Optimization Recommendations**
![Recommendations](screenshots/16-recommendations.png)

**Top 3 Recommendations:**

**1. Recommendation:**
```
_______________N/A______________________________________________
```
- Potential savings: $________0_______/month
- Effort to implement: ☐ Low ☐ Medium ☐ High
- Will implement: ☐ Yes ☐ No ☐ Maybe

**2. Recommendation:**
```N/A____________________________________________
```
- Potential savings: $_______0________/month
- Effort to implement: ☐ Low ☐ Medium ☐ High
- Will implement: ☐ Yes ☐ No ☐ Maybe

**3. Recommendation:**
```
_________________________N/A____________________________________
```
- Potential savings: $_______0________/month
- Effort to implement: ☐ Low ☐ Medium ☐ High
- Will implement: ☐ Yes ☐ No ☐ Maybe

**Total potential savings:** $______0_________/month

---

### Idle Resources Audit

**Screenshot 17: Idle Resources**
![Idle Resources](screenshots/17-idle-resources.png)

**Idle resources identified:**

**Unattached EBS Volumes:**
- Count: 0
- Total size: 0 GB
- Monthly cost: $0

**Unassociated Elastic IPs:**
- Count: __0___
- Monthly cost: $______0_________

**Stopped EC2 Instances (still incurring EBS costs):**
- Count: _0____
- Monthly cost: $_______0________

**Old Snapshots (>90 days):**
- Count: __0___
- Total size: _0____ GB
- Monthly cost: $______0_________

**Total idle resource cost:** $______0_________/month

---

### Reserved Instance Analysis

**Current On-Demand EC2 spend:** $_______________/month

**Consistently running instances:**
- Instance type: ___________________________
- Quantity: _____
- Hours/month: _____

**Reserved Instance Pricing Comparison:**

| Term | Upfront | Monthly | Total Annual | Savings |
|------|---------|---------|--------------|---------|
| On-Demand | $0 | $_______ | $_______ | 0% |
| 1-Year, No Upfront | $4.75 | $__57_____ | $_______ | ___% |
| 1-Year, Partial Upfront | $____2.26___ | $___27____ | $_______ | ___% |
| 1-Year, All Upfront | $___0____ | $53 | $_______ | ___% |

**Recommendation:**
```
_____________________________________________________________
_____________________________________________________________
```

---

## Part 9: Cost Optimization Action Plan

### Current State Assessment

**Monthly average spend:** $_______________

**Top 3 cost drivers:**
1. ___________________________
2. ___________________________
3. ___________________________

**Cost trend:** ☐ Increasing ☐ Stable ☐ Decreasing

**If increasing, by how much?** __________% over last 3 months

---

### Action Plan

**Quick Wins (Immediate - 0-1 week):**

**1.**
```
Action: ______________________________________________________
Expected savings: $_______________/month
Owner: ___________________________
Deadline: ___________________________
```

**2.**
```
Action: ______________________________________________________
Expected savings: $_______________/month
Owner: ___________________________
Deadline: ___________________________
```

**3.**
```
Action: ______________________________________________________
Expected savings: $_______________/month
Owner: ___________________________
Deadline: ___________________________
```

**Quick wins total savings:** $_______________/month

---

**Short-term (1-3 months):**

**1.**
```
Action: ______________________________________________________
Expected savings: $_______________/month
Owner: ___________________________
Deadline: ___________________________
```

**2.**
```
Action: ______________________________________________________
Expected savings: $_______________/month
Owner: ___________________________
Deadline: ___________________________
```

**3.**
```
Action: ______________________________________________________
Expected savings: $_______________/month
Owner: ___________________________
Deadline: ___________________________
```

**Short-term total savings:** $_______________/month

---

**Long-term (3-12 months):**

**1.**
```
Action: ______________________________________________________
Expected savings: $_______________/month
Owner: ___________________________
Deadline: ___________________________
```

**2.**
```
Action: ______________________________________________________
Expected savings: $_______________/month
Owner: ___________________________
Deadline: ___________________________
```

**3.**
```
Action: ______________________________________________________
Expected savings: $_______________/month
Owner: ___________________________
Deadline: ___________________________
```

**Long-term total savings:** $_______________/month

---

### Savings Summary

| Timeframe | Total Savings/Month | Annual Impact |
|-----------|-------------------|---------------|
| Quick Wins | $_______ | $_______ |
| Short-term | $_______ | $_______ |
| Long-term | $_______ | $_______ |
| **TOTAL** | **$_______** | **$_______** |

**Percentage reduction:** __________% of current spend

---

## Part 10: Stakeholder Report

### Report Export

**Screenshot 18: Exported Report**
![Exported Report](screenshots/18-exported-report.png)

**Report format:** ☐ CSV ☐ PNG ☐ PDF ☐ All

**Report includes:**
- [ ] Executive summary
- [ ] Cost trend charts
- [ ] Top cost drivers
- [ ] Optimization recommendations
- [ ] Action plan with ROI

---

## Reflection Questions

### 1. How often should you review Cost Explorer, and why?

**Your answer:**
```
Cost explorer should be reviewed as often as possible to ensure maximum efficiency for the business.
It will highlight any areas where spending might be too high.

```

### 2. Why are cost allocation tags important for enterprise AWS accounts?

**Your answer:**
```
As there are many different AWS accounts that will be used for different areas, it is important to tag them so that it is easy
to recognise which area the account is within when looking over cost optimisation.
```

### 3. Describe the trade-offs between Reserved Instances and On-Demand.

**Your answer:**
```
Reserved instances are cheaper than on demand but are less flexible. There is no commitment period for on demand whereas 
Reserved instances are normally 1-3 years. On demand are best for unpredictable loads where as RIs are better for steady 24/7 loads.
```

### 4. What is the value of Cost Anomaly Detection?

**Your answer:**
```
This learns normal spending patterns and then alerts you when there are any unusual spikes. It also catches 
areas that are silently using money such as EC2 instances left running.
```

### 5. How would you present cost optimization findings to non-technical stakeholders?

**Your answer:**
```
I would present the money that can be saved first. For example, "we can reduce AWS spend by x amount with no performance impact"
Discuss that it is cleanup and to stop paying for resources we are not using.
---

## Self-Assessment

**Rate your confidence (1-5):**

| Skill | Before Lab | After Lab | Growth |
|-------|-----------|-----------|--------|
| Using Cost Explorer | ___/5 | ___/5 | +___ |
| Analyzing cost trends | ___/5 | ___/5 | +___ |
| Cost allocation tags | ___/5 | ___/5 | +___ |
| Identifying optimizations | ___/5 | ___/5 | +___ |
| Reserved Instance planning | ___/5 | ___/5 | +___ |
| Cost reporting | ___/5 | ___/5 | +___ |
| Anomaly detection | ___/5 | ___/5 | +___ |

---

## Instructor Verification

**Instructor Name:** ___________________________

**Date Reviewed:** ___________________________

**All reports completed:** ☐ Yes ☐ No

**Action plan realistic:** ☐ Yes ☐ No

**Comments:**
```
_____________________________________________________________
_____________________________________________________________
_____________________________________________________________
```

**Grade/Status:** ___________________________

---

**Lab Status:** ☐ Complete ☐ Needs Revision

**Submission Date:** ___________________________
