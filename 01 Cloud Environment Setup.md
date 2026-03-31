# GOOGLE CLOUD – CLOUD ENVIRONMENT SETUP NOTES
## Cymbal Superstore Scenario

These notes explain how an organization sets up its cloud environment in **Google Cloud Platform (GCP)** before migrating applications.

---

# 1. Introduction

Cymbal Superstore is beginning its migration to Google Cloud.

As an **Associate Cloud Engineer**, your responsibilities include:

```
• Setting up the cloud environment
• Organizing the resource hierarchy
• Managing users and permissions
• Enabling APIs and services
• Monitoring resources
• Managing billing and budgets
```

---

# 2. Applications Migrating to Google Cloud

Cymbal Superstore plans to migrate three applications.

```
1. Supply Chain Application
   - Runs on Virtual Machines (VMs)
   - Managed by Operations Department

2. E-commerce Application
   - Containerized application
   - Runs on Google Kubernetes Engine (GKE)
   - Managed by Sales & Marketing Department

3. Transportation Management Application
   - Tracks truck locations
   - Runs on Cloud Run
   - Managed by Logistics Department
```

---

# 3. Google Cloud Resource Hierarchy

Google Cloud resources follow a hierarchical structure.

```
Organization
   ↓
Folders (optional)
   ↓
Projects
   ↓
Resources
```

<img width="1707" height="865" alt="image" src="https://github.com/user-attachments/assets/42451a5c-69eb-407a-8761-77d6fba1095b" />


### Example Structure

```
Cymbal Superstore (Organization)

   Operations
      Supply Chain Application
         - Development Project
         - Staging Project
         - Production Project

   Logistics
      Transportation Application

   Sales & Marketing
      Ecommerce Application
```

### Explanation

```
Organization → Represents the entire company
Folders → Used to group departments or teams
Projects → Contain actual cloud services
Resources → VMs, storage, databases, containers, etc.
```

---

# 4. Organizational Policies

Organizational policies define **rules and access control** across projects.

### Example Scenario

Marketing department needs access to supply chain inventory data.

### Solution

```
Grant "Viewer" permissions to Marketing
on the Supply Chain Production project.
```

### Result

```
Marketing team can:
• View inventory data
• Cannot modify system resources
```
<img width="1779" height="695" alt="image" src="https://github.com/user-attachments/assets/6f064585-b39f-49e3-97a7-27853c64dd33" />

---

# 5. Enabling APIs

Many Google Cloud services require APIs to be enabled before use.

### Example

The **Ecommerce application** requires:

```
Google Kubernetes Engine (GKE)
Cloud SQL (database backend)
```

### Action

```
Enable required APIs inside the project
before deploying the application.
```

---

# 6. IAM (Identity and Access Management)

IAM controls **who can access what resources**.

### Best Practice

```
Assign roles to groups instead of individual users.
```

### Example

Marketing Data Analysts need access to sales data stored in BigQuery.

(BigQuery is a fully managed, serverless enterprise data warehouse from Google Cloud. It helps organizations store, manage, and analyze large datasets. Users can run high-speed queries on datasets using standard SQL. These datasets can range from terabytes to petabytes. In short: It's a tool that lets you search through mountain-sized datasets as easily as you'd search through a single spreadsheet.)

### Steps

```
1. Create a group:
   data_analyst

2. Assign roles to the group:
   bigquery.dataViewer
   bigquery.user
```

### Result

```
Data analysts can:
• View datasets
• Run queries in BigQuery
```

---

# 7. Managing Users and Groups

Users and groups can be managed using:

```
Cloud Identity
```

### Cloud Identity allows administrators to manage:

```
• Users
• Groups
• Authentication
• Access permissions
```

This is useful if the organization is **not using Google Workspace**.

---

# 8. Monitoring and Observability

Google Cloud monitoring tools are provided through:

```
Google Cloud Observability
(Previously called Stackdriver)
```

### Features

```
• Metrics monitoring
• Logging
• Error tracking
• Performance monitoring
```

### Example

Operations team wants to monitor multiple projects.

### Solution

```
Create a "Scoping Project"
and add other projects as monitored projects.
```

---
<img width="1849" height="889" alt="image" src="https://github.com/user-attachments/assets/85769153-5553-429e-9443-df7f6b0234b3" />


# 9. Billing Management

Different departments are responsible for their own cloud expenses.

### Example Billing Setup

```
Operations → Supply Chain Infrastructure
Logistics → Transportation System
Sales & Marketing → Ecommerce Application
```

### Solution

```
Create separate billing accounts
and link projects to the correct billing account.
```
<img width="1784" height="864" alt="image" src="https://github.com/user-attachments/assets/19b218ae-38d3-46af-bf0a-bb9a815bbe3b" />

---

# 10. Budget Alerts and Cost Monitoring

Sales & Marketing department is concerned about **BigQuery costs**.

### Actions

```
• Create billing budgets
• Set spending thresholds
• Configure alerts when limits are exceeded
• Export billing data for analysis
```

This helps prevent **unexpected cloud costs**.

---

# Summary

Key cloud setup tasks include:

```
1. Creating resource hierarchy
2. Organizing departments and applications
3. Assigning IAM roles and permissions
4. Enabling required APIs
5. Managing users and groups
6. Monitoring cloud resources
7. Setting up billing and budget alerts
```

---
