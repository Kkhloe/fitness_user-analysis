# Fitly Data Cleaning and Validation Report

## Report Summary
This report conducts a comprehensive data cleaning and validation on Fitly's three core datasets (Account Info Table, Customer Support Table, User Activity Table), identifies data quality issues, and provides solutions.

## 1. Basic Dataset Information
| Data Table | Original Record Count | Cleaned Record Count | Key Fields | Data Quality Level |
|------------|-----------------------|----------------------|------------|--------------------|
| Account Info Table | 400 | 400 | customer_id, email, state, plan, plan_list_price, churn_status | ✅ Excellent |
| Customer Support Table | 918 | 918 | ticket_time, user_id, channel, topic, resolution_time_hours, state, comments | ⚠️ Good (GDPR compliance needs attention) |
| User Activity Table | 445 | 445 | event_time, user_id, event_type | ✅ Excellent |

## 2. Identification and Solutions of Data Quality Issues

### 2.1 Account Info Table (No Issues)
- ✅ No missing values (missing churn_status is normal business logic, representing non-churned)
- ✅ No duplicate records
- ✅ All field formats are correct (customer_id and email format validation passed)
- ✅ Plan types are as expected (Free, Basic, Pro, Enterprise)
- ✅ Plan prices are reasonable with no negative values

### 2.2 Customer Support Table (2 Major Issues)
#### Issue 1: Invalid Channel Value '-'
- **Issue Description**: Found 39 records with '-' in the channel field, which are invalid values
- **Solution**: Replace invalid channels with the most common valid channel (email)
- **Processing Result**: All channel values are valid channels (chat, phone, email, etc.)

#### Issue 2: Unmarked Topics for GDPR-related Requests
- **Issue Description**: Found 23 GDPR-related requests (data deletion, right to be forgotten, etc.), but not marked in the topic field
- **Solution**: Add new topic type 'gdpr_data_request' to specifically mark such requests
- **Compliance Recommendation**: 69.6% of GDPR requests are unresolved and need priority handling

#### Other Findings
- ✅ No missing values (comments field allows missing values)
- ✅ No duplicate tickets
- ✅ Resolution times are reasonable (all ≤72 hours)
- ✅ Ticket state (0/1) format is correct

### 2.3 User Activity Table (No Issues)
- ✅ No missing values
- ✅ No duplicate records
- ✅ Activity time format is correct
- ✅ Activity types are reasonable
- ✅ User activity distribution is normal

## 3. Cross-table Consistency Verification

### 3.1 User ID System
- Account Info Table: Extract numeric user_id from customer_id (Cxxxx → xxxx)
- User ID coverage across three tables:
  - Total unique users: 400
  - Users present in all three tables: 221
  - Users only in Account Table: 8 (new registered without activity/ticket)
  - No users only in Support / Activity table, good consistency

### 3.2 Time Range Consistency
- Customer Support Time: 2025-06-05 ~ 2025-12-01
- User Activity Time: 2025-06-05 ~ 2025-12-01
- Time Overlap: 179 days, consistent data time window

## 4. Data Usage Recommendations
### 4.1 Table Association Method
- Link account table with support/activity via new numeric `user_id`
- Combine support ticket + user activity data to analyze behavior before/after customer service

### 4.2 GDPR Compliance Suggestions
1. Regular filter tickets with topic='gdpr_data_request' to ensure full resolution
2. Build dedicated processing workflow for data deletion requests
3. Set high priority for GDPR tickets

### 4.3 Long-term Data Quality Monitoring
1. Monitor channel field to avoid invalid '-' values
2. Periodically verify plan & list_price matching logic
3. Track abnormal high-frequency active users

## 5. Output Deliverables
1. Data Quality Chart: fitly_data_quality_analysis.png
2. Clean Datasets:
   - da_fitly_account_info_clean.csv
   - da_fitly_customer_support_clean.csv
   - da_fitly_user_activity_clean.csv
3. This Full Cleaning & Validation Report
