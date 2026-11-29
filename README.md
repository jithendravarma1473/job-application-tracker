# Job Application Tracker – Salesforce App

A Salesforce app I built to manage my own job search: it tracks the companies I'm targeting and every application I send, and it automates follow-ups once an offer comes in.

It was built declaratively (clicks, not code) in a Salesforce Developer Edition org as hands-on Salesforce Administrator practice. The metadata was retrieved with the Salesforce CLI and is version-controlled here.

---

## Data model

```
Company__c  (parent)
   │  1
   │
   │  master-detail
   │
   ▼  many
Job_Application__c  (child)
```

Each **Job Application** belongs to one **Company**. Because the relationship is **master-detail**, the Company record can show **roll-up summary** counts of its applications.

### Company (`Company__c`)

| Field | Type | Purpose |
|---|---|---|
| Industry | Picklist | IT, Finance, Healthcare, Retail, Other |
| Company Size | Picklist | 1-50, 51-200, 201-1000, 1000+ |
| Location | Text | City or office location |
| Website | URL | Company website |
| Careers Page | URL | Link to the company's job listings |
| Hiring Status | Picklist | Actively Hiring, Not Hiring, Unknown |
| Total Applications | Roll-up summary (COUNT) | All job applications for the company |
| Shortlisted Count | Roll-up summary (COUNT, filtered) | Applications with Status = Interview |
| Hired Count | Roll-up summary (COUNT, filtered) | Applications with Status = Offer |

### Job Application (`Job_Application__c`)

| Field | Type | Purpose |
|---|---|---|
| Company | Master-detail → Company | The company applied to |
| Applied Date | Date | When the application was sent |
| Status | Picklist | Applied, Interview, Offer, Rejected |
| Expected Salary | Currency | Salary expectation for the role |

---

## Business logic

### Validation rules

| Object | Rule | Logic |
|---|---|---|
| Company | `Careers_Page_Required_When_Hiring` | If **Hiring Status = Actively Hiring**, then **Careers Page** must be filled in. |
| Job Application | `Applied_Date_Not_In_Future` | **Applied Date** can't be later than today. |

### Automation – record-triggered flow

**Job Application – Offer Follow-up Task** (`Job_Application_Offer_Follow_up_Task`)

- **Trigger:** a Job Application is updated, after save
- **Entry condition:** Status **changes to** `Offer` (it only runs when the status actually changes)
- **Action:** creates a **Task** linked to the application:
  - Subject: *Follow up on job offer*
  - Priority: High
  - Status: Not Started
  - Due date: today + 2 days (formula resource)
  - Assigned to: the running user

---

## User interface

- **Lightning app and custom tabs** for Company and Job Application
- **List views**

| Object | List view | Shows |
|---|---|---|
| Company | Actively Hiring | Companies currently hiring |
| Job Application | Applied This Month | Applications with Applied Date in the current month |
| Job Application | Interviews | Applications at interview stage |
| Job Application | Offers | Applications that reached offer stage |

---

## Salesforce skills shown

- Custom objects and fields (picklist, text, URL, currency, date)
- Master-detail relationships
- Roll-up summary fields, with and without filter criteria
- Validation rules using `ISPICKVAL`, `ISBLANK`, `AND` and `TODAY()`
- Record-triggered flow with entry conditions, a formula resource and record creation
- Field descriptions and inline help text
- Custom tabs, a Lightning app and filtered list views
- Salesforce CLI (`sf`) and Git/GitHub for source control

---

## Project structure

```
force-app/main/default/
├── objects/
│   ├── Company__c/           # fields, validation rules, list views
│   └── Job_Application__c/   # fields, validation rules, list views
├── flows/                    # Job_Application_Offer_Follow_up_Task
├── tabs/
└── applications/
manifest/package.xml          # metadata retrieved from the org
```

---

## Deploy to your own org

You need the [Salesforce CLI](https://developer.salesforce.com/tools/salesforcecli) and a Developer Edition org.

```bash
git clone https://github.com/jithendravarma1473/job-application-tracker.git
cd job-application-tracker
sf org login web --alias myorg
sf project deploy start --source-dir force-app/main/default/objects/Company__c force-app/main/default/objects/Job_Application__c force-app/main/default/flows/Job_Application_Offer_Follow_up_Task.flow-meta.xml force-app/main/default/tabs --target-org myorg
```

---

## Planned improvements

- Interview Date field and a reminder flow before each interview
- Reports and a dashboard (applications by status, response rate by industry)
- Apex trigger and test class for duplicate-application checks
- Lightning Web Component showing an application pipeline

---

## Author

**Jithendra Varma Gadhiraju**, Salesforce Certified Administrator and Platform Developer I, based in Dublin, Ireland.
